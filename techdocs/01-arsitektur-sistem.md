# Arsitektur Sistem Apache APISIX

## Daftar Isi
- [1. Gambaran Umum](#1-gambaran-umum)
- [2. C4 Model - Context Diagram](#2-c4-model---context-diagram)
- [3. C4 Model - Container Diagram](#3-c4-model---container-diagram)
- [4. C4 Model - Component Diagram](#4-c4-model---component-diagram)
- [5. Design Patterns](#5-design-patterns)
- [6. Critical Parts](#6-critical-parts)

---

## 1. Gambaran Umum

Apache APISIX adalah cloud-native, high-performance API Gateway yang dibangun di atas **OpenResty/Nginx** menggunakan **LuaJIT**. Sistem ini dirancang untuk menangani traffic HTTP/HTTPS, gRPC, TCP/UDP dengan performa tinggi dan skalabilitas yang baik.

### Teknologi Stack
- **Runtime**: OpenResty (Nginx + LuaJIT)
- **Bahasa**: Lua (320+ files)
- **Configuration Storage**: etcd (default), YAML (standalone), JSON
- **Protocol Support**: HTTP/1.1, HTTP/2, HTTP/3 (QUIC), gRPC, WebSocket, MQTT, TCP/UDP

### Statistik Proyek
- **121 HTTP Plugins** + 6 Stream Plugins
- **35+ Core Modules**
- **5 Load Balancing Algorithms**
- **6 Service Discovery Integrations**
- **3 HTTP Routers** + 1 Stream Router

---

## 2. C4 Model - Context Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                        System Context                                │
└─────────────────────────────────────────────────────────────────────┘

    ┌──────────────┐                                  ┌──────────────┐
    │   Mobile     │                                  │     Web      │
    │   Clients    │                                  │   Browsers   │
    └──────┬───────┘                                  └──────┬───────┘
           │                                                 │
           │ HTTP/HTTPS                         HTTP/HTTPS  │
           │ WebSocket                          gRPC        │
           └──────────────┬──────────────────────┬──────────┘
                          │                      │
                          ▼                      ▼
           ┌──────────────────────────────────────────────┐
           │                                              │
           │         Apache APISIX API Gateway            │
           │                                              │
           │  • Traffic Management                        │
           │  • Authentication & Authorization            │
           │  • Rate Limiting                             │
           │  • Observability                             │
           │  • Protocol Transformation                   │
           │                                              │
           └───────┬──────────────────┬──────────────┬────┘
                   │                  │              │
        ┌──────────▼────────┐  ┌──────▼──────┐  ┌──▼───────────┐
        │                   │  │             │  │              │
        │  Upstream         │  │   etcd      │  │  Prometheus  │
        │  Services         │  │  Cluster    │  │  Monitoring  │
        │                   │  │             │  │              │
        │  • Microservices  │  │ Config      │  │  Metrics     │
        │  • REST APIs      │  │ Storage     │  │  Collection  │
        │  • gRPC Services  │  │             │  │              │
        │                   │  │             │  │              │
        └───────────────────┘  └─────────────┘  └──────────────┘
                │                      │
                │                      │
        ┌───────▼──────────┐  ┌────────▼─────────┐
        │                  │  │                  │
        │  Service         │  │  Secret          │
        │  Discovery       │  │  Management      │
        │                  │  │                  │
        │  • Consul        │  │  • Vault         │
        │  • Eureka        │  │  • AWS Secrets   │
        │  • Kubernetes    │  │  • GCP Secrets   │
        │  • Nacos         │  │                  │
        └──────────────────┘  └──────────────────┘

    ┌─────────────────┐              ┌──────────────────┐
    │                 │              │                  │
    │  Logging        │              │  External        │
    │  Systems        │              │  Auth Providers  │
    │                 │              │                  │
    │  • Kafka        │              │  • Keycloak      │
    │  • Elasticsearch│              │  • LDAP          │
    │  • Splunk       │              │  • OIDC          │
    │  • CloudWatch   │              │  • CAS           │
    │                 │              │                  │
    └─────────────────┘              └──────────────────┘
```

**Deskripsi Context:**
- **APISIX** bertindak sebagai single entry point untuk semua API traffic
- Berkomunikasi dengan **etcd** untuk konfigurasi dinamis dan sinkronisasi
- Mengirim traffic ke **upstream services** dengan load balancing
- Terintegrasi dengan **service discovery** untuk endpoint otomatis
- Mengekspos **metrics** untuk monitoring
- Mengirim **logs** ke berbagai sistem logging
- Menggunakan **external auth providers** untuk autentikasi

---

## 3. C4 Model - Container Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Apache APISIX Container                           │
└─────────────────────────────────────────────────────────────────────┘

External Clients
       │
       │ HTTP/HTTPS/gRPC/WebSocket
       ▼
┌──────────────────────────────────────────────────────────────────────┐
│                         NGINX/OpenResty                              │
│  ┌────────────────────────────────────────────────────────────┐     │
│  │                    HTTP Subsystem                          │     │
│  │                                                            │     │
│  │  ┌─────────────┐  ┌──────────────┐  ┌─────────────┐      │     │
│  │  │   Access    │  │   Header     │  │    Body     │      │     │
│  │  │   Phase     │→ │   Filter     │→ │   Filter    │      │     │
│  │  └─────────────┘  └──────────────┘  └─────────────┘      │     │
│  │         │                                      │           │     │
│  │         ▼                                      ▼           │     │
│  │  ┌─────────────┐  ┌──────────────┐  ┌─────────────┐      │     │
│  │  │  Rewrite    │  │   Balancer   │  │    Log      │      │     │
│  │  │   Phase     │→ │    Phase     │→ │   Phase     │      │     │
│  │  └─────────────┘  └──────────────┘  └─────────────┘      │     │
│  └────────────────────────────────────────────────────────────┘     │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────┐     │
│  │                  Stream Subsystem (L4)                     │     │
│  │                                                            │     │
│  │  ┌─────────────┐  ┌──────────────┐  ┌─────────────┐      │     │
│  │  │  Preread    │→ │   Balancer   │→ │    Log      │      │     │
│  │  │   Phase     │  │    Phase     │  │   Phase     │      │     │
│  │  └─────────────┘  └──────────────┘  └─────────────┘      │     │
│  └────────────────────────────────────────────────────────────┘     │
└──────────────────────────────────────────────────────────────────────┘
                               │
                ┌──────────────┼──────────────┐
                │              │              │
                ▼              ▼              ▼
    ┌───────────────────┐ ┌────────────┐ ┌──────────────┐
    │                   │ │            │ │              │
    │  LuaJIT Runtime   │ │   Admin    │ │   Control    │
    │                   │ │    API     │ │     API      │
    │  ┌─────────────┐  │ │            │ │              │
    │  │   Core      │  │ │  REST API  │ │  Internal    │
    │  │   Modules   │  │ │  v3        │ │  Metrics     │
    │  └─────────────┘  │ │            │ │  Status      │
    │  ┌─────────────┐  │ │  Port:9180 │ │  Port:9090   │
    │  │   Plugin    │  │ │            │ │              │
    │  │   System    │  │ └────────────┘ └──────────────┘
    │  └─────────────┘  │
    │  ┌─────────────┐  │
    │  │   Router    │  │
    │  │   Engine    │  │
    │  └─────────────┘  │
    │  ┌─────────────┐  │
    │  │  Balancer   │  │
    │  │   System    │  │
    │  └─────────────┘  │
    └───────────────────┘
            │
            ▼
    ┌───────────────────┐
    │                   │
    │  Shared Memory    │
    │   (lua_shared)    │
    │                   │
    │  • plugin-*       │
    │  • upstream-*     │
    │  • etcd-*         │
    │  • lrucache-*     │
    │  • worker-events  │
    │                   │
    └───────────────────┘

External Dependencies:
    │
    ├─→ [etcd Cluster] - Configuration Storage
    ├─→ [Service Discovery] - Consul/Eureka/K8s/Nacos
    ├─→ [Secret Managers] - Vault/AWS/GCP
    └─→ [Logging Systems] - Kafka/ES/Splunk
```

**Container Responsibilities:**

1. **NGINX/OpenResty**: Web server dan reverse proxy
2. **LuaJIT Runtime**: Eksekusi business logic
3. **Admin API**: Management interface (Port 9180)
4. **Control API**: Internal monitoring (Port 9090)
5. **Shared Memory**: Inter-worker communication dan caching

---

## 4. C4 Model - Component Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│              APISIX Core Components (Detail View)                    │
└─────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────┐
│                         Router Component                             │
│                                                                      │
│  /apisix/router/                                                    │
│  ┌────────────────────┐  ┌─────────────────────┐                   │
│  │ radixtree_host_uri │  │  radixtree_uri      │                   │
│  │  (default)         │  │                     │                   │
│  │                    │  │  Match by URI only  │                   │
│  │  Match by:         │  └─────────────────────┘                   │
│  │  • Host + URI      │                                            │
│  │  • Priority-based  │  ┌─────────────────────┐                   │
│  └────────────────────┘  │ radixtree_uri_with_ │                   │
│                          │  parameter          │                   │
│  ┌────────────────────┐  │                     │                   │
│  │  radixtree_sni     │  │  URI with params    │                   │
│  │  (SSL routing)     │  └─────────────────────┘                   │
│  └────────────────────┘                                            │
│                                                                      │
│  Uses: lua-resty-radixtree (Radix Tree data structure)             │
└──────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────────┐
│                       Plugin Component                               │
│                                                                      │
│  /apisix/plugin.lua (Plugin Manager)                                │
│  ┌────────────────────────────────────────────────────────────┐     │
│  │  Plugin Lifecycle Management                               │     │
│  │  • load_plugin()    - Dynamic loading                      │     │
│  │  • filter()         - Plugin filtering                     │     │
│  │  • run_plugin()     - Execution by phase                   │     │
│  │  • merge_service_route() - Config merging                  │     │
│  └────────────────────────────────────────────────────────────┘     │
│                                                                      │
│  Plugin Phases (Execution Order):                                   │
│  init → destroy → rewrite → access → balancer →                     │
│  header_filter → body_filter → log → delayed_body_filter            │
│                                                                      │
│  /apisix/plugins/ (121 HTTP Plugins)                                │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐                │
│  │ Auth Plugins │ │Traffic Mgmt  │ │Observability │                │
│  │              │ │              │ │              │                │
│  │ • jwt-auth   │ │ • limit-req  │ │ • prometheus │                │
│  │ • key-auth   │ │ • limit-conn │ │ • zipkin     │                │
│  │ • basic-auth │ │ • rate-limit │ │ • skywalking │                │
│  │ • hmac-auth  │ │ • api-breaker│ │ • datadog    │                │
│  │ • ldap-auth  │ │ • proxy-cache│ │ • file-logger│                │
│  │ • oidc       │ │ • cors       │ │ • kafka-log  │                │
│  └──────────────┘ └──────────────┘ └──────────────┘                │
│                                                                      │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐                │
│  │ AI Plugins   │ │Transformation│ │ Serverless   │                │
│  │              │ │              │ │              │                │
│  │ • ai-proxy   │ │ • grpc-trans │ │ • aws-lambda │                │
│  │ • ai-rag     │ │ • body-trans │ │ • azure-func │                │
│  │ • ai-prompt  │ │ • proxy-rewr │ │ • openwhisk  │                │
│  └──────────────┘ └──────────────┘ └──────────────┘                │
└──────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────────┐
│                      Balancer Component                              │
│                                                                      │
│  /apisix/balancer.lua (Main Balancer)                               │
│  • pick_server()         - Server selection                         │
│  • create_server_picker() - Strategy initialization                 │
│  • set_balancer_opts()   - Timeout & retry config                   │
│                                                                      │
│  /apisix/balancer/ (Load Balancing Algorithms)                      │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐                │
│  │  roundrobin  │ │    chash     │ │     ewma     │                │
│  │              │ │              │ │              │                │
│  │  Weighted    │ │  Consistent  │ │  Exponential │                │
│  │  Round Robin │ │   Hashing    │ │   Weighted   │                │
│  │              │ │              │ │   Moving Avg │                │
│  │  Default     │ │  Session     │ │  Latency     │                │
│  │  Algorithm   │ │  Affinity    │ │  Based       │                │
│  └──────────────┘ └──────────────┘ └──────────────┘                │
│                                                                      │
│  ┌──────────────┐ ┌──────────────┐                                  │
│  │  least_conn  │ │   priority   │                                  │
│  │              │ │              │                                  │
│  │  Least       │ │  Priority    │                                  │
│  │  Connections │ │  Based       │                                  │
│  └──────────────┘ └──────────────┘                                  │
│                                                                      │
│  Features:                                                           │
│  • Health Checking (Active & Passive)                               │
│  • Retry Logic                                                       │
│  • Circuit Breaker                                                   │
└──────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────────┐
│                    Configuration Component                           │
│                                                                      │
│  /apisix/core/config_*.lua                                          │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐                │
│  │ config_etcd  │ │ config_yaml  │ │ config_xds   │                │
│  │              │ │              │ │              │                │
│  │  etcd-based  │ │  File-based  │ │  xDS Proto   │                │
│  │  Dynamic     │ │  Standalone  │ │  Service Mesh│                │
│  │  Watch       │ │  K8s Mode    │ │  Integration │                │
│  └──────────────┘ └──────────────┘ └──────────────┘                │
│                                                                      │
│  Configuration Resources:                                           │
│  • Routes           - API routing rules                             │
│  • Services         - Upstream service grouping                     │
│  • Upstreams        - Backend server configuration                  │
│  • Consumers        - API consumers & credentials                   │
│  • SSL Certificates - TLS/SSL configuration                         │
│  • Global Rules     - Apply to all requests                         │
│  • Plugin Configs   - Reusable plugin configuration                 │
│  • Secrets          - Sensitive data (Vault/AWS/GCP)                │
└──────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────────┐
│                   Service Discovery Component                        │
│                                                                      │
│  /apisix/discovery/                                                 │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐                │
│  │   consul     │ │   eureka     │ │  kubernetes  │                │
│  └──────────────┘ └──────────────┘ └──────────────┘                │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐                │
│  │    nacos     │ │  consul_kv   │ │     dns      │                │
│  └──────────────┘ └──────────────┘ └──────────────┘                │
│                                                                      │
│  Auto-discovery upstream nodes from service registry                │
└──────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────────┐
│                        Core Utilities                                │
│                                                                      │
│  /apisix/core/                                                      │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐                │
│  │   lrucache   │ │   request    │ │   response   │                │
│  │              │ │              │ │              │                │
│  │  LRU Cache   │ │  HTTP Req    │ │  HTTP Resp   │                │
│  │  High Perf   │ │  Helpers     │ │  Helpers     │                │
│  └──────────────┘ └──────────────┘ └──────────────┘                │
│                                                                      │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐                │
│  │    schema    │ │     json     │ │     etcd     │                │
│  │              │ │              │ │              │                │
│  │  Validation  │ │  JSON Codec  │ │  etcd Client │                │
│  │  JSONSchema  │ │              │ │              │                │
│  └──────────────┘ └──────────────┘ └──────────────┘                │
│                                                                      │
│  ┌──────────────┐ ┌──────────────┐                                  │
│  │     ctx      │ │   tablepool  │                                  │
│  │              │ │              │                                  │
│  │  Request Ctx │ │  Object Pool │                                  │
│  │  Management  │ │  Performance │                                  │
│  └──────────────┘ └──────────────┘                                  │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 5. Design Patterns

### 5.1 Plugin Pattern (Strategy Pattern)

**Lokasi**: `/apisix/plugin.lua`

Plugin system menggunakan Strategy Pattern untuk ekstensibilitas:

```lua
-- Plugin interface (apisix/plugin.lua:132-200)
function load_plugin(name, plugins_list, plugin_type)
    -- Setiap plugin harus implement:
    -- • schema      - Configuration schema (JSONSchema)
    -- • priority    - Execution order
    -- • version     - Plugin version
    -- • init()      - Optional initialization
    -- • destroy()   - Optional cleanup
    -- • <phase>()   - Phase handlers (rewrite, access, etc.)
end
```

**Keuntungan**:
- Extensible: Mudah menambah plugin baru
- Hot-reload: Plugin dapat di-load/unload tanpa restart
- Priority-based: Kontrol execution order
- Isolated: Plugin terisolasi satu sama lain

**Lifecycle Phases**:
1. `init` - Plugin initialization
2. `rewrite` - URL rewriting, pre-processing
3. `access` - Authentication, authorization, rate limiting
4. `balancer` - Load balancing decisions
5. `header_filter` - Modify response headers
6. `body_filter` - Modify response body
7. `log` - Logging, analytics
8. `delayed_body_filter` - Delayed body processing

### 5.2 Factory Pattern

**Lokasi**: `/apisix/balancer.lua`

Balancer menggunakan Factory Pattern untuk membuat load balancer instances:

```lua
-- apisix/balancer.lua:98-132
function create_server_picker(upstream, checker)
    local picker = pickers[upstream.type]
    if not picker then
        -- Lazy loading balancer algorithm
        pickers[upstream.type] = require("apisix.balancer." .. upstream.type)
        picker = pickers[upstream.type]
    end

    -- Factory creates appropriate picker based on type
    return picker.new(nodes, upstream)
end
```

**Supported Types**:
- `roundrobin` - Default weighted round-robin
- `chash` - Consistent hashing
- `ewma` - Latency-based (EWMA algorithm)
- `least_conn` - Least connections
- `priority` - Priority-based routing

### 5.3 Observer Pattern

**Lokasi**: `/apisix/core/config_etcd.lua`, `/apisix/events.lua`

Configuration changes dari etcd menggunakan Observer Pattern:

```lua
-- Watch etcd for changes
-- When configuration changes:
--   1. etcd watch triggers
--   2. Notify all workers via worker-events
--   3. Update local cache
--   4. Reload affected components
```

**Event Flow**:
```
etcd change → watch callback → worker-events.post()
  → all workers notified → local cache updated → hot reload
```

### 5.4 Chain of Responsibility

**Lokasi**: `/apisix/init.lua:465-479` (common_phase)

Request processing menggunakan Chain of Responsibility:

```lua
-- apisix/init.lua:465-479
local function common_phase(phase_name)
    local api_ctx = ngx.ctx.api_ctx

    -- 1. Run global rules (apply to all requests)
    plugin.run_global_rules(api_ctx, api_ctx.global_rules, phase_name)

    -- 2. Run route-specific plugins (if script exists)
    if api_ctx.script_obj then
        script.run(phase_name, api_ctx)
        return api_ctx, true
    end

    -- 3. Run plugins in priority order
    return plugin.run_plugin(phase_name, nil, api_ctx)
end
```

**Execution Chain**:
```
Global Rules → Route Script (if exists) → Route Plugins (by priority)
```

### 5.5 Template Method Pattern

**Lokasi**: `/apisix/cli/ngx_tpl.lua`

Nginx configuration generation menggunakan Template Method:

```lua
-- Base template dengan placeholders
-- Subclass fills in:
--   • worker_processes
--   • listen ports
--   • upstream definitions
--   • lua_shared_dict sizes
--   • custom snippets
```

### 5.6 Object Pool Pattern

**Lokasi**: `/apisix/core/tablepool.lua`

Untuk performance, menggunakan object pooling:

```lua
-- apisix/init.lua:677
local api_ctx = core.tablepool.fetch("api_ctx", 0, 32)
-- ... use api_ctx ...
core.tablepool.release("api_ctx", api_ctx)  -- apisix/init.lua:1059
```

**Pooled Objects**:
- `api_ctx` - Request context (reduces GC pressure)
- `plugins` - Plugin list
- `matched_route_record` - Route matching results

### 5.7 Proxy Pattern

**Lokasi**: `/apisix/upstream.lua`, `/apisix/balancer.lua`

APISIX itself adalah Proxy Pattern implementation:
- Intercepts client requests
- Applies transformations (plugins)
- Forwards to upstream
- Processes responses

### 5.8 Decorator Pattern

**Lokasi**: Plugin system

Plugins decorate base request handling:
- Each plugin adds functionality
- Can be stacked
- Order matters (priority)

**Example Flow**:
```
Base Request Handler
  → decorated by [rate-limiting]
  → decorated by [jwt-auth]
  → decorated by [cors]
  → decorated by [proxy-rewrite]
  → forward to upstream
```

---

## 6. Critical Parts

### 6.1 Request Context Management

**Lokasi**: `/apisix/init.lua:677`, `/apisix/core/ctx.lua`

**CRITICAL**: Request context harus di-manage dengan benar untuk menghindari:
- Memory leaks
- Context pollution antar requests
- Performance degradation

```lua
-- apisix/init.lua:668-678
function _M.http_access_phase()
    local ngx_ctx = ngx.ctx

    -- IMPORTANT: Always fetch fresh context from pool
    local api_ctx = core.tablepool.fetch("api_ctx", 0, 32)
    ngx_ctx.api_ctx = api_ctx

    core.ctx.set_vars_meta(api_ctx)
    -- ... processing ...
end

-- apisix/init.lua:1029-1060
function _M.http_log_phase()
    -- CRITICAL: Always release context back to pool
    core.ctx.release_vars(api_ctx)
    if api_ctx.plugins then
        core.tablepool.release("plugins", api_ctx.plugins)
    end
    core.tablepool.release("api_ctx", api_ctx)
end
```

**Best Practices**:
1. Selalu fetch dari tablepool di awal request
2. Selalu release ke tablepool di log phase
3. Jangan cache api_ctx across requests
4. Clear sensitive data sebelum release

### 6.2 Plugin Priority Order

**Lokasi**: `/apisix/plugin.lua:86-88`, `/conf/config.yaml.example:467-571`

**CRITICAL**: Plugin execution order HARUS benar untuk security dan functionality:

```yaml
# Execution order (HIGH to LOW priority):
plugins:
  - real-ip                        # priority: 23000
  - ai                             # priority: 22900
  - client-control                 # priority: 22000
  - request-id                     # priority: 12015
  - zipkin                         # priority: 12011
  # ... auth plugins (2600-2500) ...
  - jwt-auth                       # priority: 2510
  - key-auth                       # priority: 2500
  # ... rate limiting (1003-1001) ...
  - limit-conn                     # priority: 1003
  - limit-count                    # priority: 1002
  - limit-req                      # priority: 1001
  # ... proxy & transformation (1010-900) ...
  - proxy-rewrite                  # priority: 1008
  - redirect                       # priority: 900
```

**SECURITY CONCERN**:
- Auth plugins HARUS execute sebelum business logic
- Rate limiting HARUS sebelum upstream forwarding
- Real-IP detection HARUS paling awal (untuk accurate logging)

### 6.3 Shared Memory Management

**Lokasi**: `/conf/config.yaml.example:279-305`

**CRITICAL**: Shared memory size HARUS adequate untuk production:

```yaml
nginx_config:
  http:
    lua_shared_dict:
      plugin-limit-req: 10m         # Rate limiting state
      plugin-limit-count: 10m       # Counter state
      upstream-healthcheck: 10m     # Health check status
      worker-events: 10m            # Inter-worker communication
      lrucache-lock: 10m            # Cache synchronization
      etcd-cluster-health-check: 10m
```

**Consequences of Undersized Memory**:
- `no memory` errors in logs
- Plugin failures
- Healthcheck failures
- Worker event loss
- Cache thrashing

**Monitoring**:
- Check error.log untuk "no memory" warnings
- Increase size jika dictionary penuh
- Restart APISIX untuk apply changes

### 6.4 etcd Connection Resilience

**Lokasi**: `/apisix/core/config_etcd.lua`

**CRITICAL**: etcd connection loss handling:

```yaml
deployment:
  etcd:
    host:
      - "http://127.0.0.1:2379"
      - "http://127.0.0.1:2380"  # Multiple hosts for HA
      - "http://127.0.0.1:2381"
    timeout: 30
    watch_timeout: 50
    resync_delay: 5              # Retry with jitter
    startup_retry: 2
```

**Failure Scenarios**:
1. **etcd down at startup**: Retry `startup_retry` times
2. **etcd down during runtime**: Use cached config, retry connection
3. **Network partition**: Exponential backoff with jitter
4. **Watch timeout**: Automatic reconnection

**Best Practices**:
- Always use 3+ etcd nodes
- Monitor etcd cluster health
- Set appropriate timeouts
- Enable TLS for production

### 6.5 LRU Cache Strategy

**Lokasi**: `/apisix/core/lrucache.lua`

**CRITICAL**: Cache sizing affects performance:

```lua
-- apisix/plugin.lua:50-61
local merged_route = core.lrucache.new({
    ttl = 300,    -- 5 minutes TTL
    count = 512   -- Max entries
})
```

**Tuning Guidelines**:
- `count`: Number of unique routes × 1.5
- `ttl`: Balance between freshness and performance
- Monitor cache hit/miss ratio

**Cache Types**:
- `merged_route` - Route merging cache (512 entries)
- `expr_lrucache` - Expression evaluation (512 entries)
- `lrucache_server_picker` - Load balancer state (256 entries)
- `lrucache_addr` - Address parsing (4096 entries)

### 6.6 SSL/TLS Client Verification

**Lokasi**: `/apisix/init.lua:306-424`

**CRITICAL SECURITY**: mTLS verification bypass prevention:

```lua
-- apisix/init.lua:306-321
local function verify_tls_session_resumption()
    local session_hostname, err = apisix_ssl.session_hostname()
    if session_hostname and session_hostname ~= ngx.ctx.client_hello_sni then
        -- SECURITY: Prevent mTLS bypass via session resumption
        core.log.error("sni in client hello mismatch hostname of ssl session")
        return false
    end
    return true
end
```

**Attack Vector**:
- Attacker reuses TLS session from authorized client
- Session SNI differs from current request SNI
- Could bypass mTLS authentication

**Protection**:
- Always verify SNI matches session hostname
- Check on every request (not just handshake)
- Log security violations

### 6.7 X-Forwarded-* Header Trust

**Lokasi**: `/apisix/init.lua:595-665`

**CRITICAL SECURITY**: Prevent header spoofing:

```lua
-- apisix/init.lua:595-633
local function handle_x_forwarded_headers(api_ctx)
    local addr_is_trusted = trusted_addresses_util.is_trusted(
        api_ctx.var.realip_remote_addr
    )

    if not addr_is_trusted then
        -- SECURITY: Override untrusted X-Forwarded-* headers
        api_ctx.var.original_x_forwarded_proto = api_ctx.var.http_x_forwarded_proto
        -- ... store originals ...

        -- Use trusted values from APISIX observation
        local proto = api_ctx.var.scheme
        local host = api_ctx.var.host
        local port = api_ctx.var.server_port

        core.request.set_header(api_ctx, "X-Forwarded-Proto", proto)
        core.request.set_header(api_ctx, "X-Forwarded-Host", host)
        core.request.set_header(api_ctx, "X-Forwarded-Port", port)
    end
end
```

**Attack Prevention**:
- Client sends `X-Forwarded-For: 127.0.0.1` to bypass IP restrictions
- APISIX overwrites with real client IP
- Only trusted IPs (configured in `trusted_addresses`) can set headers

**Configuration**:
```yaml
apisix:
  trusted_addresses:
    - 127.0.0.0/24      # Localhost
    - 172.18.0.0/16     # Docker network
    # Add your load balancer IPs
```

### 6.8 Worker Process Lifecycle

**Lokasi**: `/apisix/init.lua:88-169`

**CRITICAL**: Initialization order MUST be correct:

```lua
-- apisix/init.lua:110-169
function _M.http_init_worker()
    -- 1. Random seed (for load balancing randomization)
    math.randomseed(seed)

    -- 2. Event system initialization
    require("apisix.events").init_worker()

    -- 3. LRU cache initialization
    core.lrucache.init_worker()

    -- 4. Service discovery
    local discovery = require("apisix.discovery.init").discovery
    if discovery and discovery.init_worker then
        discovery.init_worker()
    end

    -- 5. Load balancer
    require("apisix.balancer").init_worker()

    -- 6. Admin API
    require("apisix.admin.init").init_worker()

    -- 7. Configuration center
    if core.config.init_worker then
        core.config.init_worker()  -- Start etcd watch
    end

    -- 8. Plugin system
    plugin.init_worker()

    -- 9-15. Other components...
end
```

**Why Order Matters**:
- Events must be initialized before anyone posts events
- Cache before components that use cache
- Config before plugins (plugins read config)
- Discovery before balancer (balancer uses discovered nodes)

### 6.9 Graceful Shutdown

**Lokasi**: `/conf/config.yaml.example:170`

**CRITICAL**: Prevent request loss during reload:

```yaml
nginx_config:
  worker_shutdown_timeout: 240s  # Wait for in-flight requests
```

**Shutdown Process**:
1. Nginx receives QUIT signal
2. Stop accepting new connections
3. Wait for existing requests to complete (max 240s)
4. Force shutdown if timeout exceeded

**Best Practices**:
- Set timeout > longest expected request duration
- Monitor active connections before reload
- Use `apisix reload` instead of restart when possible

### 6.10 Health Check Configuration

**Lokasi**: `/apisix/balancer.lua:63-95`

**CRITICAL**: Health check affects availability:

```lua
-- apisix/balancer.lua:63-95
local function fetch_health_nodes(upstream, checker)
    -- If health check enabled:
    for _, node in ipairs(nodes) do
        local ok, err = healthcheck_manager.fetch_node_status(checker, ...)
        if ok then
            up_nodes = transform_node(up_nodes, node)
        end
    end

    -- IMPORTANT: If ALL nodes unhealthy, use all nodes anyway
    if core.table.nkeys(up_nodes) == 0 then
        core.log.warn("all upstream nodes is unhealthy, use default")
        for _, node in ipairs(nodes) do
            up_nodes = transform_node(up_nodes, node)
        end
    end
end
```

**Failure Mode**:
- If health checks too aggressive: All nodes marked unhealthy
- Fallback: Use all nodes to prevent complete outage
- Better: Tune health check parameters

**Tuning**:
```yaml
upstream:
  checks:
    active:
      http_path: /health
      healthy:
        interval: 2        # Check every 2s
        successes: 2       # 2 success = healthy
      unhealthy:
        interval: 1        # Check every 1s when unhealthy
        http_failures: 3   # 3 failures = unhealthy
    passive:
      healthy:
        http_statuses: [200, 201]
      unhealthy:
        http_statuses: [500, 502, 503]
```

---

## Kesimpulan

Apache APISIX menggunakan arsitektur modular dengan design patterns yang proven:
- **Plugin Pattern** untuk ekstensibilitas
- **Factory Pattern** untuk load balancer selection
- **Observer Pattern** untuk configuration hot-reload
- **Chain of Responsibility** untuk request processing

**Critical parts** yang perlu perhatian khusus:
1. Request context lifecycle (memory leaks)
2. Plugin priority order (security)
3. Shared memory sizing (stability)
4. etcd resilience (availability)
5. SSL/TLS verification (security)
6. Header trust management (security)
7. Health check tuning (reliability)

Pemahaman mendalam tentang arsitektur ini penting untuk:
- Troubleshooting production issues
- Optimizing performance
- Securing deployments
- Extending functionality via custom plugins
