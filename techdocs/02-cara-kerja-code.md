# Cara Kerja Code Apache APISIX

## Daftar Isi
- [1. Request Lifecycle](#1-request-lifecycle)
- [2. HTTP Request Flow](#2-http-request-flow)
- [3. Stream (L4) Request Flow](#3-stream-l4-request-flow)
- [4. Plugin Execution Flow](#4-plugin-execution-flow)
- [5. Configuration Loading](#5-configuration-loading)
- [6. Load Balancing Flow](#6-load-balancing-flow)
- [7. Service Discovery Integration](#7-service-discovery-integration)
- [8. SSL/TLS Handling](#8-ssltls-handling)
- [9. Admin API Flow](#9-admin-api-flow)
- [10. Error Handling](#10-error-handling)

---

## 1. Request Lifecycle

### Complete Request Lifecycle Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    NGINX/OpenResty Process                       │
└─────────────────────────────────────────────────────────────────┘

[1] INITIALIZATION PHASE (Once per Worker)
    ├─→ http_init()                    (apisix/init.lua:88)
    │   ├─ Resolver init
    │   ├─ Config provider init (etcd/yaml)
    │   └─ xRPC init
    │
    └─→ http_init_worker()             (apisix/init.lua:110)
        ├─ Random seed setup
        ├─ Events system
        ├─ LRU cache
        ├─ Service discovery
        ├─ Balancer init
        ├─ Admin API init
        ├─ Config watch (etcd)
        ├─ Plugin loading
        └─ Router init

[2] SSL/TLS HANDSHAKE PHASE (If HTTPS)
    ├─→ ssl_client_hello_phase()       (apisix/init.lua:191)
    │   ├─ Extract SNI from ClientHello
    │   ├─ Match SSL certificate by SNI
    │   ├─ Set SSL protocols
    │   └─ Store SNI in ngx.ctx.client_hello_sni
    │
    └─→ ssl_phase()                     (apisix/init.lua:180)
        ├─ Verify client certificate (if mTLS)
        └─ Set matched SSL config

[3] HTTP REQUEST PROCESSING PHASES
    │
    ├─→ http_access_phase()            (apisix/init.lua:668)
    │   │
    │   ├─ [3.1] Context Initialization
    │   │   ├─ Fetch api_ctx from tablepool
    │   │   ├─ Set vars_meta
    │   │   ├─ Verify HTTPS client cert (if mTLS)
    │   │   └─ Dynamic debug setup
    │   │
    │   ├─ [3.2] URI Normalization
    │   │   ├─ Delete trailing slash (if configured)
    │   │   ├─ Normalize like servlet (if configured)
    │   │   └─ Set real_request_uri
    │   │
    │   ├─ [3.3] X-Forwarded-* Header Handling
    │   │   ├─ Check if request from trusted address
    │   │   └─ Override headers if untrusted
    │   │
    │   ├─ [3.4] Route Matching
    │   │   ├─ router.router_http.match(api_ctx)
    │   │   ├─ Match by host + URI (radixtree)
    │   │   └─ Store matched_route in api_ctx
    │   │
    │   ├─ [3.5] Plugin Config Merging
    │   │   ├─ Merge plugin_config (if plugin_config_id)
    │   │   └─ Merge service (if service_id)
    │   │
    │   ├─ [3.6] Global Rules Execution
    │   │   └─ plugin.run_global_rules()
    │   │
    │   ├─ [3.7] Plugin Execution
    │   │   ├─ Load route script OR filter plugins
    │   │   ├─ plugin.run_plugin("rewrite")
    │   │   ├─ Consumer merging (if authenticated)
    │   │   └─ plugin.run_plugin("access")
    │   │
    │   ├─ [3.8] Upstream Handling
    │   │   ├─ Parse domain in upstream (if DNS)
    │   │   ├─ Get upstream by ID
    │   │   ├─ Set upstream (apisix/upstream.lua)
    │   │   ├─ Pick server (load balancer)
    │   │   ├─ Set upstream headers
    │   │   └─ Run before_proxy phase
    │   │
    │   └─ [3.9] Protocol-Specific Forwarding
    │       ├─ If gRPC: ngx.exec("@grpc_pass")
    │       ├─ If Dubbo: ngx.exec("@dubbo_pass")
    │       └─ Else: Continue to balancer phase
    │
    ├─→ http_balancer_phase()          (apisix/init.lua:1063)
    │   └─ load_balancer.run()
    │       ├─ Get picked server from api_ctx
    │       ├─ Set balancer address
    │       ├─ Set timeouts
    │       ├─ Enable keepalive
    │       └─ Retry logic (if configured)
    │
    ├─→ http_header_filter_phase()     (apisix/init.lua:880)
    │   ├─ Set Server header
    │   ├─ Set X-APISIX-Upstream-Status (if 5xx)
    │   ├─ Run plugin header_filter phase
    │   └─ Set Apisix-Plugins debug header
    │
    ├─→ http_body_filter_phase()       (apisix/init.lua:906)
    │   ├─ Run plugin body_filter phase
    │   └─ Run plugin delayed_body_filter phase
    │
    └─→ http_log_phase()                (apisix/init.lua:1029)
        ├─ Set upstream_response_time
        ├─ Run plugin log phase
        ├─ Passive healthcheck
        ├─ After balance callback
        ├─ Release vars
        ├─ Release plugins table
        └─ Release api_ctx to pool

[4] RESPONSE TO CLIENT
    └─→ Nginx sends response
        ├─ Status code
        ├─ Headers
        └─ Body
```

---

## 2. HTTP Request Flow

### Detailed HTTP Access Phase Flow

**File**: `/apisix/init.lua:668-827`

```lua
function _M.http_access_phase()
    -- ┌─────────────────────────────────────────┐
    -- │ STEP 1: Context Initialization          │
    -- └─────────────────────────────────────────┘
    local ngx_ctx = ngx.ctx
    local api_ctx = core.tablepool.fetch("api_ctx", 0, 32)
    ngx_ctx.api_ctx = api_ctx
    core.ctx.set_vars_meta(api_ctx)

    -- ┌─────────────────────────────────────────┐
    -- │ STEP 2: mTLS Verification (if HTTPS)    │
    -- └─────────────────────────────────────────┘
    if not verify_https_client(api_ctx) then
        return core.response.exit(400)
    end

    -- ┌─────────────────────────────────────────┐
    -- │ STEP 3: Dynamic Debug                   │
    -- └─────────────────────────────────────────┘
    debug.dynamic_debug(api_ctx)

    -- ┌─────────────────────────────────────────┐
    -- │ STEP 4: URI Normalization               │
    -- └─────────────────────────────────────────┘
    local uri = api_ctx.var.uri

    -- Option 1: Delete trailing slash
    if local_conf.apisix.delete_uri_tail_slash then
        if str_byte(uri, #uri) == str_byte("/") then
            api_ctx.var.uri = str_sub(api_ctx.var.uri, 1, #uri - 1)
        end
    end

    -- Option 2: Normalize like servlet (Java compatibility)
    if local_conf.apisix.normalize_uri_like_servlet then
        local new_uri, err = normalize_uri_like_servlet(uri)
        if not new_uri then
            return core.response.exit(400)
        end
        api_ctx.var.uri = new_uri
        api_ctx.var.upstream_uri = uri  -- Keep original
    end

    -- Set request_uri from normalized URI
    api_ctx.var.real_request_uri = api_ctx.var.request_uri
    api_ctx.var.request_uri = api_ctx.var.uri .. api_ctx.var.is_args ..
                              (api_ctx.var.args or "")

    -- ┌─────────────────────────────────────────┐
    -- │ STEP 5: X-Forwarded-* Header Security   │
    -- └─────────────────────────────────────────┘
    handle_x_forwarded_headers(api_ctx)
    -- Prevents client from spoofing X-Forwarded-Proto, etc.

    -- ┌─────────────────────────────────────────┐
    -- │ STEP 6: Route Matching                  │
    -- └─────────────────────────────────────────┘
    router.router_http.match(api_ctx)

    local route = api_ctx.matched_route
    if not route then
        -- No route matched, run global rules anyway
        local global_rules = apisix_global_rules.global_rules()
        plugin.run_global_rules(api_ctx, global_rules, nil)

        return core.response.exit(404, {error_msg = "404 Route Not Found"})
    end

    -- ┌─────────────────────────────────────────┐
    -- │ STEP 7: Plugin Config Merging           │
    -- └─────────────────────────────────────────┘
    -- Merge plugin_config if referenced
    if route.value.plugin_config_id then
        local conf = plugin_config.get(route.value.plugin_config_id)
        if not conf then
            return core.response.exit(503)
        end
        route = plugin_config.merge(route, conf)
    end

    -- Merge service if referenced
    if route.value.service_id then
        local service = service_fetch(route.value.service_id)
        if not service then
            return core.response.exit(404)
        end
        route = plugin.merge_service_route(service, route)
        api_ctx.matched_route = route
        api_ctx.conf_type = "route&service"
        api_ctx.service_id = service.value.id
    end

    -- ┌─────────────────────────────────────────┐
    -- │ STEP 8: Global Rules Execution          │
    -- └─────────────────────────────────────────┘
    local global_rules = apisix_global_rules.global_rules()
    plugin.run_global_rules(api_ctx, global_rules, nil)

    -- ┌─────────────────────────────────────────┐
    -- │ STEP 9: Plugin Execution                │
    -- └─────────────────────────────────────────┘
    if route.value.script then
        -- Use custom script instead of plugins
        script.load(route, api_ctx)
        script.run("access", api_ctx)
    else
        -- Filter and run plugins
        local plugins = plugin.filter(api_ctx, route)
        api_ctx.plugins = plugins

        -- REWRITE phase
        plugin.run_plugin("rewrite", plugins, api_ctx)

        -- Consumer authentication and merging
        if api_ctx.consumer then
            local group_conf
            if api_ctx.consumer.group_id then
                group_conf = consumer_group.get(api_ctx.consumer.group_id)
            end

            route, changed = plugin.merge_consumer_route(
                route, api_ctx.consumer, group_conf, api_ctx
            )

            if changed then
                -- Re-filter plugins after consumer merge
                api_ctx.plugins = plugin.filter(api_ctx, route,
                                                 api_ctx.plugins, nil,
                                                 "rewrite_in_consumer")
                plugin.run_plugin("rewrite_in_consumer", api_ctx.plugins, api_ctx)
            end
        end

        -- ACCESS phase
        plugin.run_plugin("access", plugins, api_ctx)
    end

    -- ┌─────────────────────────────────────────┐
    -- │ STEP 10: Upstream Handling              │
    -- └─────────────────────────────────────────┘
    _M.handle_upstream(api_ctx, route, enable_websocket)

    -- ┌─────────────────────────────────────────┐
    -- │ STEP 11: Set X-Forwarded Headers        │
    -- └─────────────────────────────────────────┘
    set_upstream_x_forwarded_headers(api_ctx)
end
```

### Route Matching Details

**File**: `/apisix/http/router/radixtree_host_uri.lua`

```
Route Matching Algorithm (Radix Tree):

1. Extract request info:
   - host = api_ctx.var.host
   - uri = api_ctx.var.uri
   - method = api_ctx.var.request_method

2. Build match key:
   - Default: host + uri
   - Example: "example.com/api/users"

3. Radix tree lookup:
   - O(k) where k = key length
   - Much faster than linear search

4. Match parameters:
   - URI parameters: /users/:id → matched with /users/123
   - Query parameters
   - Headers
   - Request method
   - Remote addr
   - Custom vars

5. Priority handling:
   - If multiple routes match, use priority
   - Higher priority = selected first

6. GraphQL support:
   - Can match GraphQL operation
   - Extract and match graphql_operation attribute

7. Store result:
   - api_ctx.matched_route
   - api_ctx.curr_req_matched (cache key)
```

---

## 3. Stream (L4) Request Flow

### TCP/UDP Proxy Flow

**File**: `/apisix/init.lua:1195-1309`

```
┌─────────────────────────────────────────────────────────────────┐
│              Stream (L4) Request Processing                      │
└─────────────────────────────────────────────────────────────────┘

[1] stream_preread_phase()             (apisix/init.lua:1195)
    │
    ├─ [1.1] Context Initialization
    │   ├─ Fetch api_ctx from tablepool
    │   ├─ Verify TLS client (if TLS)
    │   └─ Set vars_meta
    │
    ├─ [1.2] Route Matching (L4)
    │   ├─ router.router_stream.match(api_ctx)
    │   ├─ Match by IP:Port or SNI
    │   └─ Store matched_route
    │
    ├─ [1.3] Upstream Resolution
    │   ├─ Get upstream by ID (if upstream_id)
    │   ├─ Merge service (if service_id)
    │   ├─ Parse domain (if has_domain)
    │   └─ Store matched_upstream
    │
    ├─ [1.4] Plugin Execution
    │   ├─ Filter stream plugins
    │   └─ plugin.run_plugin("preread", plugins, api_ctx)
    │
    ├─ [1.5] xRPC Protocol Handling
    │   └─ If protocol configured: xrpc.run_protocol()
    │       (Custom protocols like Redis, Kafka, etc.)
    │
    ├─ [1.6] Load Balancing
    │   ├─ set_upstream(matched_route, api_ctx)
    │   ├─ load_balancer.pick_server()
    │   └─ Store picked_server
    │
    └─ [1.7] Before Proxy
        └─ common_phase("before_proxy")

[2] stream_balancer_phase()           (apisix/init.lua:1312)
    └─ load_balancer.run()
        ├─ Set balancer address (IP:Port)
        └─ Enable connection pooling

[3] TCP/UDP Proxy
    └─ Nginx proxies connection to upstream

[4] stream_log_phase()                (apisix/init.lua:1324)
    ├─ Run plugin log phase
    ├─ Passive healthcheck
    ├─ Release vars
    ├─ Release plugins table
    └─ Release api_ctx
```

### Stream Router Matching

**File**: `/apisix/stream/router/ip_port.lua`

```lua
-- L4 routing by IP and Port
function match(api_ctx)
    local server_addr = api_ctx.var.server_addr
    local server_port = api_ctx.var.server_port

    -- Build match key: "IP:Port"
    local match_key = server_addr .. ":" .. server_port

    -- Lookup in radix tree
    local matched = radixtree:match(match_key, {
        method = "CONNECT",  -- Pseudo method for stream
        remote_addr = api_ctx.var.remote_addr,
        server_addr = server_addr,
        server_port = server_port,
    })

    if matched then
        api_ctx.matched_route = matched
        return true
    end

    return false, "no route matched"
end
```

---

## 4. Plugin Execution Flow

### Plugin System Architecture

**File**: `/apisix/plugin.lua`

```
┌─────────────────────────────────────────────────────────────────┐
│                   Plugin Execution Flow                          │
└─────────────────────────────────────────────────────────────────┘

[1] PLUGIN LOADING (At Worker Init)
    └─ plugin.init_worker()
        │
        ├─ Load plugin list from config.yaml
        │   plugins:
        │     - real-ip        (priority: 23000)
        │     - jwt-auth       (priority: 2510)
        │     - limit-req      (priority: 1001)
        │     - prometheus     (priority: 500)
        │
        ├─ For each plugin:
        │   ├─ require("apisix.plugins." .. name)
        │   ├─ Validate schema
        │   ├─ Call plugin.init() if exists
        │   └─ Store in local_plugins array
        │
        └─ Sort plugins by priority (high to low)

[2] PLUGIN FILTERING (Per Request)
    └─ plugin.filter(api_ctx, route)
        │
        ├─ Get plugins from route.value.plugins
        │
        ├─ For each plugin config:
        │   ├─ Check if plugin is loaded
        │   ├─ Check if disabled (_meta.disable)
        │   ├─ Merge with consumer plugins
        │   └─ Add to filtered list
        │
        └─ Return filtered plugins (sorted by priority)

[3] PLUGIN EXECUTION (Per Phase)
    └─ plugin.run_plugin(phase, plugins, api_ctx)
        │
        ├─ For each plugin in priority order:
        │   │
        │   ├─ Get plugin handler: plugin[phase]
        │   │   (e.g., plugin.access, plugin.rewrite)
        │   │
        │   ├─ Skip if handler not implemented
        │   │
        │   ├─ Call handler:
        │   │   local code, body = plugin[phase](plugin_conf, api_ctx)
        │   │
        │   ├─ Handle return value:
        │   │   ├─ If code == nil: Continue to next plugin
        │   │   ├─ If code == 200: Return response immediately
        │   │   ├─ If code == 4xx/5xx: Return error
        │   │   └─ If code == core.response.DECLINED: Skip plugin
        │   │
        │   └─ Add to debug_headers (if debug mode)
        │
        └─ Return final result
```

### Plugin Phase Execution Order

```
Request Flow with Plugin Phases:

┌─────────────────┐
│  Client Request │
└────────┬────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ REWRITE PHASE                                          │
│ Purpose: Request modification before routing           │
│ Plugins:                                               │
│   • proxy-rewrite (modify request path, headers)       │
│   • redirect (3xx redirects)                           │
│   • serverless-pre-function (custom Lua code)          │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ ACCESS PHASE                                           │
│ Purpose: Authentication, authorization, rate limiting  │
│ Plugins:                                               │
│   • jwt-auth (verify JWT token)                        │
│   • key-auth (verify API key)                          │
│   • ip-restriction (allow/deny IPs)                    │
│   • limit-req (rate limiting)                          │
│   • limit-conn (connection limiting)                   │
│   • cors (CORS headers)                                │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ BEFORE_PROXY PHASE                                     │
│ Purpose: Last modifications before proxying            │
│ Plugins:                                               │
│   • Set final upstream headers                         │
│   • Prepare for load balancing                         │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ BALANCER PHASE                                         │
│ Purpose: Select upstream server                        │
│ Plugins:                                               │
│   • Load balancer algorithms                           │
│   • Health check integration                           │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
   [Upstream Server]
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ HEADER_FILTER PHASE                                    │
│ Purpose: Modify response headers                       │
│ Plugins:                                               │
│   • response-rewrite (modify headers)                  │
│   • cors (response CORS headers)                       │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ BODY_FILTER PHASE                                      │
│ Purpose: Modify response body                          │
│ Plugins:                                               │
│   • response-rewrite (modify body)                     │
│   • gzip (compress response)                           │
│   • body-transformer (JSON/XML transform)              │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ LOG PHASE                                              │
│ Purpose: Logging and analytics (non-blocking)          │
│ Plugins:                                               │
│   • kafka-logger (log to Kafka)                        │
│   • http-logger (HTTP endpoint)                        │
│   • prometheus (metrics)                               │
│   • file-logger (local file)                           │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌─────────────────┐
│ Response to     │
│ Client          │
└─────────────────┘
```

### Plugin Example: JWT Auth

**File**: `/apisix/plugins/jwt-auth.lua`

```lua
-- Plugin structure
local plugin_name = "jwt-auth"

local schema = {
    type = "object",
    properties = {
        key = {type = "string"},
        secret = {type = "string"},
        algorithm = {type = "string", default = "HS256"},
        exp = {type = "integer", minimum = 1},
    },
    required = {"key", "secret"},
}

local _M = {
    version = 0.1,
    priority = 2510,  -- Execute before most plugins
    name = plugin_name,
    schema = schema,
}

-- Rewrite phase: Extract JWT from header/cookie/query
function _M.rewrite(conf, ctx)
    local jwt_token = extract_jwt_token(ctx)
    if not jwt_token then
        return 401, {message = "Missing JWT token"}
    end

    -- Store for access phase
    ctx.jwt_token = jwt_token
end

-- Access phase: Verify JWT signature and claims
function _M.access(conf, ctx)
    local jwt_token = ctx.jwt_token

    -- Verify signature
    local jwt_obj = jwt:verify(conf.secret, jwt_token)
    if not jwt_obj.verified then
        return 401, {message = "Invalid JWT signature"}
    end

    -- Check expiration
    if jwt_obj.payload.exp and jwt_obj.payload.exp < ngx.time() then
        return 401, {message = "JWT token expired"}
    end

    -- Set consumer
    local consumer = consumer_mod.get(jwt_obj.payload.key)
    if not consumer then
        return 401, {message = "Consumer not found"}
    end

    ctx.consumer = consumer
    ctx.consumer_name = consumer.username
end

return _M
```

---

## 5. Configuration Loading

### etcd-based Configuration (Default)

**File**: `/apisix/core/config_etcd.lua`

```
┌─────────────────────────────────────────────────────────────────┐
│              etcd Configuration Loading Flow                     │
└─────────────────────────────────────────────────────────────────┘

[1] INITIALIZATION (init_worker)
    └─ config_etcd.init_worker()
        │
        ├─ Connect to etcd cluster
        │   ├─ Hosts: ["http://127.0.0.1:2379", ...]
        │   ├─ TLS: Configure if enabled
        │   └─ Auth: Username/password if configured
        │
        └─ Start watchers for each resource type:
            ├─ /apisix/routes
            ├─ /apisix/services
            ├─ /apisix/upstreams
            ├─ /apisix/consumers
            ├─ /apisix/ssl
            ├─ /apisix/global_rules
            ├─ /apisix/plugin_configs
            └─ /apisix/stream_routes

[2] INITIAL SYNC
    └─ For each resource type:
        │
        ├─ GET /apisix/routes?prefix=true
        │   ├─ Fetch all existing routes
        │   └─ Store in local LRU cache
        │
        ├─ Parse and validate each item
        │   ├─ JSON decode
        │   ├─ Schema validation
        │   └─ Build internal structures (radixtree, etc.)
        │
        └─ Mark worker as "ready" (status API)

[3] WATCH LOOP (Continuous)
    └─ For each resource watcher:
        │
        ├─ etcd.watch("/apisix/routes", opts)
        │   ├─ Long-polling (wait_index)
        │   ├─ Timeout: 50s (configurable)
        │   └─ Automatic reconnection on failure
        │
        ├─ On change event:
        │   ├─ Event type: PUT, DELETE
        │   ├─ Parse new value
        │   ├─ Validate schema
        │   └─ Update local cache
        │
        └─ Notify other workers:
            └─ worker_events.post("config", "update", resource_key)
                ├─ All workers receive event
                └─ Each updates its own cache

[4] WORKER EVENT HANDLING
    └─ On worker event received:
        │
        ├─ Get resource from local cache or etcd
        │
        ├─ Rebuild affected components:
        │   ├─ Routes → Rebuild radixtree router
        │   ├─ Upstreams → Rebuild load balancer
        │   ├─ SSL → Reload certificates
        │   └─ Plugins → Reload plugin configs
        │
        └─ Log change:
            core.log.info("config updated: ", resource_key)

[5] ERROR HANDLING
    └─ Connection failures:
        │
        ├─ Retry with exponential backoff
        │   ├─ Initial: resync_delay (5s)
        │   ├─ Add 50% random jitter
        │   └─ Max retries: startup_retry (2)
        │
        ├─ Use cached configuration:
        │   └─ APISIX continues with last known good config
        │
        └─ Health check:
            └─ Periodic check every health_check_timeout (10s)
```

### YAML-based Configuration (Standalone Mode)

**File**: `/apisix/core/config_yaml.lua`

```
┌─────────────────────────────────────────────────────────────────┐
│          YAML Standalone Configuration Loading Flow              │
└─────────────────────────────────────────────────────────────────┘

[1] INITIALIZATION
    └─ config_yaml.init()
        │
        ├─ Check deployment.role_traditional.config_provider == "yaml"
        │
        └─ Load conf/apisix.yaml file

[2] FILE PARSING
    └─ Parse YAML structure:

        routes:
          - id: 1
            uri: /api/*
            upstream:
              nodes:
                - host: 127.0.0.1
                  port: 8080
                  weight: 1
            plugins:
              limit-req:
                rate: 100
                burst: 50

        upstreams:
          - id: 1
            nodes:
              - host: 192.168.1.10
                port: 8080

        consumers:
          - username: john
            plugins:
              key-auth:
                key: secret-key

        ssl:
          - sni: example.com
            cert: |
              -----BEGIN CERTIFICATE-----
              ...
            key: |
              -----BEGIN PRIVATE KEY-----
              ...

[3] VALIDATION & LOADING
    └─ For each resource:
        │
        ├─ Validate schema (same as etcd mode)
        │
        ├─ Build internal structures:
        │   ├─ Routes → radixtree
        │   ├─ SSL → certificate index
        │   └─ Consumers → hash table
        │
        └─ Store in shared memory (lua_shared_dict)

[4] HOT RELOAD (via Admin API)
    └─ Admin API can update standalone config:
        │
        ├─ POST /apisix/admin/routes
        │   └─ Adds route to in-memory config
        │
        ├─ Changes are NOT persisted to file
        │
        └─ Restart loses changes (reloads from file)

[5] FILE WATCHING (Optional)
    └─ Can enable file watching:
        │
        ├─ Monitor conf/apisix.yaml for changes
        │
        ├─ On file modification:
        │   ├─ Reload YAML
        │   ├─ Validate
        │   └─ Hot reload configuration
        │
        └─ Useful for GitOps deployments
```

---

## 6. Load Balancing Flow

### Load Balancer Selection Process

**File**: `/apisix/balancer.lua`, `/apisix/upstream.lua`

```
┌─────────────────────────────────────────────────────────────────┐
│                Load Balancing Decision Flow                      │
└─────────────────────────────────────────────────────────────────┘

[1] UPSTREAM CONFIGURATION
    └─ Route specifies upstream:

        upstream:
          type: roundrobin              # Algorithm type
          hash_on: vars                 # For chash
          key: remote_addr              # Hash key
          nodes:
            - host: 192.168.1.10
              port: 8080
              weight: 100
              priority: 0                # Higher priority tried first
            - host: 192.168.1.11
              port: 8080
              weight: 100
              priority: 1
          checks:
            active:
              http_path: /health
              healthy:
                interval: 2
                successes: 2
            passive:
              unhealthy:
                http_failures: 3

[2] SERVER PICKER CREATION
    └─ create_server_picker(upstream, checker)
        │
        ├─ [2.1] Fetch healthy nodes
        │   └─ fetch_health_nodes(upstream, checker)
        │       │
        │       ├─ If healthcheck enabled:
        │       │   ├─ Query healthcheck module
        │       │   ├─ Filter out unhealthy nodes
        │       │   └─ If ALL unhealthy → use all (failsafe)
        │       │
        │       └─ Transform nodes by priority:
        │           {
        │             _priority_index = [0, 1],
        │             [0] = {"192.168.1.10:8080" = 100},
        │             [1] = {"192.168.1.11:8080" = 100}
        │           }
        │
        ├─ [2.2] Select algorithm
        │   └─ pickers[upstream.type]
        │       ├─ roundrobin
        │       ├─ chash
        │       ├─ ewma
        │       ├─ least_conn
        │       └─ priority (wrapper)
        │
        ├─ [2.3] Create picker instance
        │   └─ If multiple priorities:
        │       ├─ priority_balancer.new(nodes, upstream, picker)
        │       │   └─ Wraps base algorithm with priority logic
        │       │
        │       └─ Else: picker.new(nodes, upstream)
        │
        └─ [2.4] Store domain mapping
            └─ addr_to_domain = {
                  ["192.168.1.10:8080"] = "service-a.internal"
                }

[3] SERVER PICKING (Per Request)
    └─ load_balancer.pick_server(route, api_ctx)
        │
        ├─ [3.1] Get or create server_picker
        │   └─ lrucache_server_picker:get(upstream_key, ...)
        │       ├─ Cache key = upstream config hash
        │       ├─ TTL = 300s
        │       └─ Create if not cached
        │
        ├─ [3.2] Call picker.get()
        │   │
        │   ├─ For roundrobin:
        │   │   └─ wrr:find()
        │   │       ├─ Weighted round-robin algorithm
        │   │       ├─ O(n) where n = number of nodes
        │   │       └─ Returns next server by weight
        │   │
        │   ├─ For chash:
        │   │   └─ chash:find(hash_key)
        │   │       ├─ Calculate hash from key
        │   │       ├─ Consistent hashing (ketama)
        │   │       ├─ O(log n) lookup
        │   │       └─ Returns server for hash value
        │   │
        │   ├─ For ewma:
        │   │   └─ Pick by latency:
        │   │       ├─ Track EWMA latency per server
        │   │       ├─ Lower latency = higher probability
        │   │       └─ Adaptive based on real performance
        │   │
        │   ├─ For least_conn:
        │   │   └─ Pick server with fewest connections
        │   │
        │   └─ For priority:
        │       ├─ Try highest priority first
        │       ├─ If all unhealthy, try next priority
        │       └─ Fallback to lower priorities
        │
        ├─ [3.3] Parse server address
        │   └─ parse_addr(server_addr)
        │       ├─ Split "192.168.1.10:8080"
        │       └─ Return {host, port}
        │
        ├─ [3.4] DNS resolution (if domain)
        │   └─ If addr_to_domain[server_addr]:
        │       ├─ Resolve domain to IP
        │       ├─ Cache DNS result
        │       └─ Replace host with IP
        │
        └─ [3.5] Return picked server
            └─ {
                  host = "192.168.1.10",
                  port = 8080,
                  upstream_host = "service-a.internal"
                }

[4] BALANCER PHASE EXECUTION
    └─ load_balancer.run(route, api_ctx, common_phase)
        │
        ├─ [4.1] Set balancer options
        │   └─ set_balancer_opts(route, api_ctx)
        │       ├─ Timeouts: connect, send, read
        │       ├─ Retries: max_fails, fail_timeout
        │       └─ More tries: set_more_tries(retries)
        │
        ├─ [4.2] Get picked server
        │   └─ server = api_ctx.picked_server
        │       (Already picked in access phase)
        │
        ├─ [4.3] Set balancer address
        │   └─ balancer.set_current_peer(host, port)
        │       └─ Nginx balancer module
        │
        ├─ [4.4] Set timeouts
        │   └─ balancer.set_timeouts(connect, send, read)
        │
        ├─ [4.5] Enable keepalive
        │   └─ If HTTP and keepalive enabled:
        │       └─ balancer.enable_keepalive(
        │             keepalive_timeout,
        │             keepalive_requests
        │          )
        │
        └─ [4.6] TLS to upstream
            └─ If upstream uses HTTPS:
                ├─ Set SSL client certificate
                ├─ Set SNI (server name)
                └─ Verify server certificate

[5] RETRY LOGIC
    └─ If upstream connection fails:
        │
        ├─ balancer.get_last_failure()
        │   └─ Returns: state, status
        │       ├─ "failed" - Connection failed
        │       ├─ "next" - Try next upstream
        │       └─ status code (502, 503, 504)
        │
        ├─ Passive healthcheck:
        │   └─ Mark server as unhealthy
        │
        ├─ Pick next server:
        │   └─ server_picker.get_next()
        │
        └─ balancer.set_current_peer(next_host, next_port)
            └─ Nginx retries automatically (up to retries count)

[6] POST-REQUEST HANDLING
    └─ log_phase():
        │
        ├─ Passive healthcheck:
        │   └─ If response 5xx:
        │       └─ checker:report_http_status(ip, port, status)
        │
        ├─ EWMA latency update:
        │   └─ server_picker.after_balance(api_ctx)
        │       └─ Update EWMA with actual latency
        │
        └─ Connection pooling:
            └─ Return connection to pool (if keepalive)
```

### Round Robin Algorithm Detail

**File**: `/apisix/balancer/roundrobin.lua`

```lua
-- Weighted Round Robin implementation using resty.roundrobin

function _M.new(nodes, upstream)
    -- nodes format: {"192.168.1.10:8080" = 100, "192.168.1.11:8080" = 50}

    local server_list = {}
    for addr, weight in pairs(nodes) do
        table.insert(server_list, {
            host = addr,
            weight = weight,
        })
    end

    -- Create WRR picker
    local picker = roundrobin:new(server_list)

    return {
        get = function(ctx)
            -- Returns next server based on weights
            -- Weight 100 gets picked 2x more than weight 50
            local server = picker:find()
            return server.host
        end
    }
end
```

### Consistent Hashing Algorithm

**File**: `/apisix/balancer/chash.lua`

```lua
function _M.new(nodes, upstream)
    local server_list = {}
    for addr, weight in pairs(nodes) do
        table.insert(server_list, {addr, weight})
    end

    -- Create consistent hash ring
    local picker = chash:new(server_list)

    return {
        get = function(ctx)
            -- Extract hash key based on hash_on config
            local hash_key
            if upstream.hash_on == "vars" then
                hash_key = ctx.var[upstream.key]  -- e.g., remote_addr
            elseif upstream.hash_on == "header" then
                hash_key = ctx.var["http_" .. upstream.key]
            elseif upstream.hash_on == "cookie" then
                hash_key = extract_cookie(ctx, upstream.key)
            elseif upstream.hash_on == "consumer" then
                hash_key = ctx.consumer_name
            end

            -- Find server on hash ring
            local server = picker:find(hash_key)
            return server
        end
    }
end
```

---

## 7. Service Discovery Integration

### Service Discovery Flow

**File**: `/apisix/discovery/*.lua`

```
┌─────────────────────────────────────────────────────────────────┐
│          Service Discovery Integration Flow                      │
└─────────────────────────────────────────────────────────────────┘

[1] CONFIGURATION
    └─ conf/config.yaml:

        discovery:
          consul:
            servers:
              - "http://127.0.0.1:8500"
            fetch_interval: 3         # Poll every 3s
            keepalive: true           # Long polling
            weight: 1                 # Default node weight

          kubernetes:
            service:
              host: ${KUBERNETES_SERVICE_HOST}
              port: ${KUBERNETES_SERVICE_PORT}
            client:
              token_file: /var/run/secrets/kubernetes.io/serviceaccount/token

          nacos:
            host:
              - "http://127.0.0.1:8848"
            prefix: "/nacos/v1/"
            fetch_interval: 30

[2] DISCOVERY INITIALIZATION
    └─ discovery.init_worker()
        │
        ├─ Load configured discovery modules:
        │   ├─ require("apisix.discovery.consul")
        │   ├─ require("apisix.discovery.kubernetes")
        │   └─ require("apisix.discovery.nacos")
        │
        └─ Start background timers:
            └─ For each discovery type:
                └─ timer.every(fetch_interval, sync_nodes)

[3] NODE SYNCHRONIZATION (Continuous)
    └─ sync_nodes() - Runs periodically
        │
        ├─ [Consul Example]
        │   └─ discovery/consul/init.lua
        │       │
        │       ├─ GET /v1/health/service/:service_name
        │       │   ├─ Returns healthy service instances
        │       │   └─ Format:
        │       │       [{
        │       │         "Service": {
        │       │           "ID": "web-01",
        │       │           "Service": "web",
        │       │           "Address": "192.168.1.10",
        │       │           "Port": 8080,
        │       │           "Tags": ["v1", "production"]
        │       │         },
        │       │         "Checks": [{"Status": "passing"}]
        │       │       }]
        │       │
        │       ├─ Parse response
        │       │   └─ Extract nodes:
        │       │       {
        │       │         host = "192.168.1.10",
        │       │         port = 8080,
        │       │         weight = 1,
        │       │         metadata = {tags = ["v1"]}
        │       │       }
        │       │
        │       └─ Store in shared dict:
        │           └─ discovery_dict:set("consul:web", json_nodes)
        │
        ├─ [Kubernetes Example]
        │   └─ discovery/kubernetes/init.lua
        │       │
        │       ├─ GET /api/v1/namespaces/default/endpoints/:service
        │       │   └─ Returns endpoints:
        │       │       {
        │       │         "subsets": [{
        │       │           "addresses": [
        │       │             {"ip": "10.244.0.5"},
        │       │             {"ip": "10.244.0.6"}
        │       │           ],
        │       │           "ports": [{"port": 8080}]
        │       │         }]
        │       │       }
        │       │
        │       ├─ Watch for changes:
        │       │   └─ GET /api/v1/watch/endpoints?watch=true
        │       │       └─ Long-polling, instant updates
        │       │
        │       └─ Store endpoints
        │
        └─ [Nacos Example]
            └─ discovery/nacos/init.lua
                │
                ├─ GET /nacos/v1/ns/instance/list?serviceName=web
                │
                └─ Subscribe to changes:
                    └─ UDP listener for push notifications

[4] UPSTREAM USAGE
    └─ Route configuration:

        routes:
          - uri: /web/*
            upstream:
              service_name: web          # Service name in registry
              discovery_type: consul     # Which discovery to use
              type: roundrobin

        # APISIX will:
        # 1. Lookup "consul:web" in discovery cache
        # 2. Get current healthy nodes
        # 3. Create load balancer with those nodes
        # 4. Auto-update when nodes change

[5] NODE UPDATES
    └─ When service instances change:
        │
        ├─ Discovery module detects change
        │   ├─ New instance registered
        │   ├─ Instance deregistered
        │   └─ Health status changed
        │
        ├─ Update stored nodes
        │
        ├─ Post worker event:
        │   └─ worker_events.post("discovery", "update", service_name)
        │
        └─ All workers refresh:
            ├─ Invalidate load balancer cache
            ├─ Re-create server picker
            └─ New requests use updated nodes

[6] FALLBACK & ERROR HANDLING
    └─ If discovery unavailable:
        │
        ├─ Use cached nodes (from last successful fetch)
        │
        ├─ Log warning:
        │   core.log.warn("failed to query discovery: ", err)
        │
        ├─ Retry with backoff:
        │   └─ Next fetch in fetch_interval * 2
        │
        └─ Can configure default_server:
            discovery:
              consul:
                default_server:
                  host: "127.0.0.1"
                  port: 8080
                  weight: 1
```

---

## 8. SSL/TLS Handling

### SSL/TLS Flow

**File**: `/apisix/init.lua:191-230`, `/apisix/ssl.lua`

```
┌─────────────────────────────────────────────────────────────────┐
│                   SSL/TLS Handshake Flow                         │
└─────────────────────────────────────────────────────────────────┘

[1] CLIENT HELLO PHASE
    └─ ssl_client_hello_phase()
        │
        ├─ Extract SNI from ClientHello:
        │   └─ sni = apisix_ssl.server_name(true)
        │       Example: "api.example.com"
        │
        ├─ Match SSL certificate by SNI:
        │   └─ router.router_ssl.match_and_set(api_ctx, true, sni)
        │       │
        │       ├─ Lookup in SSL radixtree:
        │       │   ├─ Exact match: "api.example.com"
        │       │   ├─ Wildcard: "*.example.com"
        │       │   └─ Priority-based if multiple matches
        │       │
        │       └─ Store in ngx.ctx.matched_ssl
        │
        ├─ Set SSL protocols:
        │   └─ apisix_ssl.set_protocols_by_clienthello(protocols)
        │       Example: "TLSv1.2 TLSv1.3"
        │
        └─ Store SNI for later verification:
            └─ ngx.ctx.client_hello_sni = sni
                (Used in mTLS bypass prevention)

[2] SSL CERTIFICATE PHASE
    └─ ssl_phase()
        │
        ├─ Get matched SSL config:
        │   └─ ngx.ctx.matched_ssl
        │
        ├─ Set certificate and key:
        │   └─ router.router_ssl.set(matched_ssl)
        │       │
        │       ├─ ssl.set_cert(cert_pem)
        │       ├─ ssl.set_priv_key(key_pem)
        │       │
        │       └─ If encrypted key:
        │           └─ Decrypt with keyring from config
        │
        └─ Client certificate verification (if mTLS):
            └─ If matched_ssl.value.client:
                │
                ├─ ssl.verify_client = "on"
                ├─ ssl.client_certificate = ca_cert
                │
                └─ Skip verification for certain URIs:
                    └─ If skip_mtls_uri_regex configured:
                        └─ Match against request URI later

[3] HTTP REQUEST PHASE (If mTLS enabled)
    └─ verify_https_client(api_ctx)
        │
        ├─ Check scheme:
        │   └─ If not HTTPS: return true (skip)
        │
        ├─ Check client certificate verification:
        │   └─ result = api_ctx.var.ssl_client_verify
        │       │
        │       ├─ "SUCCESS" → Certificate valid
        │       ├─ "NONE" → No certificate presented
        │       ├─ "FAILED:..." → Verification failed
        │       └─ Other → Various failure reasons
        │
        ├─ Verify TLS session resumption:
        │   └─ verify_tls_session_resumption()
        │       │
        │       ├─ Get session hostname:
        │       │   └─ session_hostname = apisix_ssl.session_hostname()
        │       │
        │       └─ Compare with ClientHello SNI:
        │           └─ If mismatch:
        │               ├─ Log security violation
        │               └─ Return false (reject)
        │
        └─ Check SNI vs Host header:
            └─ If SNI != Host:
                └─ Reject (prevents SNI/Host mismatch attacks)

[4] SSL CONFIGURATION EXAMPLE
    └─ Admin API: Create SSL certificate

        PUT /apisix/admin/ssl/1
        {
          "sni": "api.example.com",
          "cert": "-----BEGIN CERTIFICATE-----\n...",
          "key": "-----BEGIN PRIVATE KEY-----\n...",
          "client": {
            "ca": "-----BEGIN CERTIFICATE-----\n...",
            "depth": 2,
            "skip_mtls_uri_regex": [
              "/public/.*",
              "/health"
            ]
          },
          "ssl_protocols": "TLSv1.2 TLSv1.3",
          "validity_check": true
        }

        Explanation:
        • sni: Server Name Indication (domain)
        • cert/key: Server certificate and private key
        • client.ca: CA for client certificate verification (mTLS)
        • client.depth: Certificate chain depth
        • skip_mtls_uri_regex: URIs that skip mTLS
        • ssl_protocols: Allowed TLS versions
        • validity_check: Check cert expiration

[5] UPSTREAM TLS (APISIX as TLS Client)
    └─ If upstream uses HTTPS:
        │
        ├─ In balancer phase:
        │   └─ If upstream.scheme == "https":
        │       │
        │       ├─ Set client certificate (if configured):
        │       │   └─ upstream.tls.client_cert_id
        │       │       ├─ Load SSL config
        │       │       ├─ Set proxy_ssl_certificate
        │       │       └─ Set proxy_ssl_certificate_key
        │       │
        │       ├─ Set SNI for upstream:
        │       │   └─ proxy_ssl_server_name = on
        │       │       proxy_ssl_name = upstream_host
        │       │
        │       └─ Verify upstream certificate:
        │           └─ proxy_ssl_verify = on
        │               proxy_ssl_trusted_certificate = /path/to/ca.crt

[6] OCSP STAPLING (Optional)
    └─ If OCSP stapling enabled:
        │
        ├─ Plugin: ocsp-stapling
        │   └─ Priority: -44 (very low, runs late)
        │
        ├─ In ssl_client_hello_phase:
        │   └─ Check if client requests OCSP:
        │       └─ tls_ext_status_req = apisix_ssl.get_status_request_ext()
        │
        └─ Fetch OCSP response:
            ├─ Query OCSP responder
            ├─ Cache response (shared dict: ocsp-stapling)
            └─ Include in TLS handshake
```

---

## 9. Admin API Flow

### Admin API Request Processing

**File**: `/apisix/admin/init.lua`, `/apisix/admin/*.lua`

```
┌─────────────────────────────────────────────────────────────────┐
│                    Admin API Flow                                │
└─────────────────────────────────────────────────────────────────┘

[1] REQUEST ENTRY
    └─ http_admin()  (apisix/init.lua:1106)
        │
        ├─ Set Server header
        ├─ CORS headers (if enable_admin_cors)
        ├─ Content-Type: application/json
        │
        └─ Route to admin router:
            └─ admin_router:dispatch(uri, {method = method})

[2] AUTHENTICATION & AUTHORIZATION
    └─ Admin router checks API key:
        │
        ├─ Extract API key from header:
        │   └─ X-API-KEY: edd1c9f0985e76a2...
        │
        ├─ Compare with configured keys:
        │   deployment:
        │     admin:
        │       admin_key:
        │         - name: admin
        │           key: edd1c9f0985e76a2...
        │           role: admin
        │         - name: viewer
        │           key: 4054f7cf07e34434...
        │           role: viewer
        │
        ├─ Check role permissions:
        │   ├─ admin: Full access (GET, POST, PUT, DELETE, PATCH)
        │   └─ viewer: Read-only (GET only)
        │
        └─ If invalid or missing:
            └─ Return 401 Unauthorized

[3] ROUTE DISPATCHING
    └─ Admin router maps URI to handler:

        Route Pattern              Handler Module
        ─────────────────────────  ────────────────────────
        /apisix/admin/routes       apisix/admin/routes.lua
        /apisix/admin/routes/:id   apisix/admin/routes.lua
        /apisix/admin/services     apisix/admin/services.lua
        /apisix/admin/upstreams    apisix/admin/upstreams.lua
        /apisix/admin/consumers    apisix/admin/consumers.lua
        /apisix/admin/ssl          apisix/admin/ssl.lua
        /apisix/admin/plugins      apisix/admin/plugins.lua
        /apisix/admin/schema/*     apisix/admin/schema.lua

[4] RESOURCE OPERATIONS
    └─ Example: Create Route

        PUT /apisix/admin/routes/1
        {
          "uri": "/api/*",
          "upstream": {
            "type": "roundrobin",
            "nodes": {
              "127.0.0.1:8080": 1
            }
          },
          "plugins": {
            "limit-req": {
              "rate": 100,
              "burst": 50,
              "key": "remote_addr"
            }
          }
        }

        Processing:
        │
        ├─ [4.1] Schema Validation
        │   └─ routes.lua: check_schema(conf)
        │       │
        │       ├─ Validate required fields (uri or uris)
        │       ├─ Validate upstream format
        │       ├─ Validate plugin configurations
        │       ├─ Validate priority, methods, hosts, etc.
        │       └─ If invalid: Return 400 with error details
        │
        ├─ [4.2] ID Generation
        │   └─ If POST without ID:
        │       └─ id = core.utils.new_id()
        │           (Snowflake-like ID generation)
        │
        ├─ [4.3] Persistence to etcd
        │   └─ etcd:set(key, value, ttl)
        │       │
        │       ├─ Key: /apisix/routes/1
        │       ├─ Value: JSON-encoded route config
        │       │
        │       └─ etcd stores with version (modifiedIndex)
        │
        ├─ [4.4] Response
        │   └─ Return 201 Created:
        │       {
        │         "action": "set",
        │         "node": {
        │           "key": "/apisix/routes/1",
        │           "value": {
        │             "uri": "/api/*",
        │             ...
        │           },
        │           "createdIndex": 123,
        │           "modifiedIndex": 123
        │         }
        │       }
        │
        └─ [4.5] Automatic Propagation
            └─ etcd watch in data plane detects change:
                ├─ All APISIX workers notified
                ├─ Route added to radixtree
                └─ Ready to serve requests immediately

[5] SUPPORTED OPERATIONS
    └─ CRUD Operations:

        GET /apisix/admin/routes           # List all routes
        GET /apisix/admin/routes/1         # Get specific route
        PUT /apisix/admin/routes/1         # Create/Update route
        POST /apisix/admin/routes          # Create with auto ID
        PATCH /apisix/admin/routes/1       # Partial update
        DELETE /apisix/admin/routes/1      # Delete route

[6] SPECIAL ENDPOINTS
    └─ Schema Introspection:

        GET /apisix/admin/schema/route
        └─ Returns JSON Schema for route resource

        GET /apisix/admin/plugins/list
        └─ Returns list of available plugins

        GET /apisix/admin/plugins/jwt-auth
        └─ Returns schema for jwt-auth plugin

        POST /apisix/admin/plugin_metadata/jwt-auth
        └─ Set global metadata for plugin
```

---

## 10. Error Handling

### Error Handling Strategies

```
┌─────────────────────────────────────────────────────────────────┐
│                  Error Handling Flow                             │
└─────────────────────────────────────────────────────────────────┘

[1] PLUGIN ERRORS
    └─ When plugin returns error:
        │
        ├─ Plugin returns: (status_code, body)
        │   Example: return 401, {message = "Unauthorized"}
        │
        ├─ APISIX immediately responds:
        │   └─ core.response.exit(status_code, body)
        │       ├─ Sets status code
        │       ├─ Sets response body
        │       └─ Stops further processing
        │
        └─ Remaining plugins are skipped

[2] UPSTREAM ERRORS
    └─ When upstream server fails:
        │
        ├─ Connection failure:
        │   ├─ balancer.get_last_failure()
        │   │   └─ Returns: "failed", status
        │   │
        │   ├─ Passive healthcheck marks unhealthy
        │   │
        │   └─ Retry with next server (if available)
        │       └─ Up to max_fails times
        │
        ├─ HTTP error response (5xx):
        │   ├─ Set X-APISIX-Upstream-Status header
        │   ├─ Run passive healthcheck
        │   └─ Return response to client
        │
        └─ Timeout:
            ├─ connect_timeout: Connection establishment
            ├─ send_timeout: Sending request
            └─ read_timeout: Reading response

[3] CONFIGURATION ERRORS
    └─ When config invalid:
        │
        ├─ At admin API:
        │   └─ Schema validation fails:
        │       └─ Return 400 Bad Request
        │           {
        │             "error_msg": "property 'uri' is required"
        │           }
        │
        ├─ At etcd watch:
        │   └─ Invalid config detected:
        │       ├─ Log error
        │       ├─ Skip invalid config
        │       └─ Keep using previous valid config
        │
        └─ At startup:
            └─ Config load fails:
                ├─ Log fatal error
                ├─ Retry (startup_retry times)
                └─ Exit if all retries fail

[4] SYSTEM ERRORS
    └─ Runtime errors:
        │
        ├─ Lua error (pcall catches):
        │   └─ Log error with stack trace
        │       └─ Return 500 Internal Server Error
        │
        ├─ Shared memory full:
        │   └─ Log "no memory" warning
        │       ├─ LRU eviction kicks in
        │       └─ Continue with degraded performance
        │
        ├─ etcd unavailable:
        │   └─ Use cached configuration
        │       ├─ Log warning
        │       ├─ Retry connection
        │       └─ Continue serving with stale config
        │
        └─ File descriptor exhaustion:
            └─ worker_rlimit_nofile reached:
                ├─ Return 503 Service Unavailable
                └─ Log critical error

[5] ERROR RESPONSE FORMAT
    └─ Standard error response:

        HTTP/1.1 <status_code>
        Content-Type: application/json
        X-APISIX-Upstream-Status: <upstream_status>

        {
          "error_msg": "<human-readable message>",
          "code": <optional error code>,
          "request_id": "<request ID if tracking enabled>"
        }

[6] ERROR LOGGING
    └─ Error levels (nginx error_log_level):
        │
        ├─ debug: Detailed debugging info
        ├─ info: Informational messages
        ├─ notice: Normal but significant
        ├─ warn: Warning conditions
        ├─ error: Error conditions (default)
        ├─ crit: Critical conditions
        ├─ alert: Action must be taken immediately
        └─ emerg: System is unusable

        Log location: logs/error.log
```

---

## Kesimpulan

Dokumen ini menjelaskan secara detail cara kerja internal Apache APISIX:

1. **Request Lifecycle**: Flow lengkap dari client request hingga response
2. **HTTP Flow**: Detailed access phase dengan semua langkah validasi dan processing
3. **Stream Flow**: L4 TCP/UDP proxying
4. **Plugin System**: Priority-based execution dengan multiple phases
5. **Configuration**: etcd-based dynamic config vs YAML standalone
6. **Load Balancing**: Server selection algorithms dan retry logic
7. **Service Discovery**: Integration dengan Consul, K8s, Nacos, dll
8. **SSL/TLS**: Complete handshake flow termasuk mTLS security
9. **Admin API**: CRUD operations dan schema validation
10. **Error Handling**: Comprehensive error handling strategies

Pemahaman mendalam tentang flow ini penting untuk:
- **Troubleshooting**: Debug production issues dengan tepat
- **Performance Tuning**: Optimize bottlenecks
- **Custom Development**: Extend APISIX dengan plugins atau modifications
- **Security Hardening**: Understand attack surfaces dan mitigations
