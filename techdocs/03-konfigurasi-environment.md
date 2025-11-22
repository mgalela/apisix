# Konfigurasi Environment & Parameters Apache APISIX

## Daftar Isi
- [1. Struktur Konfigurasi](#1-struktur-konfigurasi)
- [2. Deployment Mode](#2-deployment-mode)
- [3. Network & Port Configuration](#3-network--port-configuration)
- [4. etcd Configuration](#4-etcd-configuration)
- [5. Nginx Configuration](#5-nginx-configuration)
- [6. Plugin Configuration](#6-plugin-configuration)
- [7. SSL/TLS Configuration](#7-ssltls-configuration)
- [8. Service Discovery](#8-service-discovery)
- [9. Use Case Scenarios](#9-use-case-scenarios)
- [10. Environment Variables](#10-environment-variables)

---

## 1. Struktur Konfigurasi

### File Konfigurasi

```
/home/user/apisix/conf/
├── config.yaml               # Main configuration (user edits)
├── config.yaml.example       # Full example with all options
├── apisix.yaml              # Standalone mode: routes, upstreams, etc.
├── debug.yaml               # Debug configuration
├── mime.types               # MIME type mappings
└── cert/                    # SSL certificates directory
```

### Hierarki Konfigurasi

```yaml
# config.yaml structure

apisix:                      # APISIX core settings
  node_listen: []            # Listening ports
  ssl: {}                    # SSL/TLS settings
  router: {}                 # Routing configuration
  proxy_mode: "http"         # http | stream | http&stream

nginx_config:                # Nginx-specific settings
  error_log: ""              # Error log path
  worker_processes: auto     # Number of workers
  http: {}                   # HTTP subsystem
  stream: {}                 # Stream (L4) subsystem

deployment:                  # Deployment settings
  role: traditional          # traditional | data_plane | control_plane
  admin: {}                  # Admin API config
  etcd: {}                   # etcd cluster config

discovery:                   # Service discovery
  consul: {}
  kubernetes: {}
  nacos: {}

plugin_attr:                 # Plugin-specific attributes
  prometheus: {}
  skywalking: {}
```

---

## 2. Deployment Mode

### Mode 1: Traditional (Default)

**Deskripsi**: Single instance dengan Admin API dan data plane dalam satu proses.

**Konfigurasi**:
```yaml
deployment:
  role: traditional
  role_traditional:
    config_provider: etcd     # etcd | yaml | json

  admin:
    admin_key_required: true
    admin_key:
      - name: admin
        key: edd1c9f0985e76a2
        role: admin

  etcd:
    host:
      - "http://127.0.0.1:2379"
    prefix: /apisix
    timeout: 30
```

**Use Case**: Development, small deployments, single-region

**Pros**:
- Simple setup
- Single point of management
- Easy debugging

**Cons**:
- No separation of concerns
- Admin API exposed on same instance

---

### Mode 2: Standalone (Kubernetes)

**Deskripsi**: File-based configuration tanpa etcd. Cocok untuk K8s/GitOps.

**Konfigurasi**:
```yaml
deployment:
  role: traditional
  role_traditional:
    config_provider: yaml     # Use YAML file

apisix:
  config_center: yaml         # Enable YAML mode
```

**File**: `conf/apisix.yaml`
```yaml
routes:
  - id: 1
    uri: /api/*
    upstream:
      type: roundrobin
      nodes:
        - host: 127.0.0.1
          port: 8080
          weight: 1
    plugins:
      prometheus: {}

upstreams:
  - id: 1
    type: roundrobin
    nodes:
      - host: 192.168.1.10
        port: 8080
        weight: 1

consumers:
  - username: john
    plugins:
      key-auth:
        key: secret-key-123

ssl:
  - sni: api.example.com
    cert: /path/to/cert.pem
    key: /path/to/key.pem

global_rules:
  - id: 1
    plugins:
      prometheus:
        prefer_name: true
```

**Deployment dengan ConfigMap (Kubernetes)**:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: apisix-config
data:
  config.yaml: |
    deployment:
      role: traditional
      role_traditional:
        config_provider: yaml

  apisix.yaml: |
    routes:
      - id: 1
        uri: /api/*
        upstream_id: 1
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: apisix
spec:
  replicas: 3
  template:
    spec:
      containers:
      - name: apisix
        image: apache/apisix:3.7.0
        volumeMounts:
        - name: config
          mountPath: /usr/local/apisix/conf/config.yaml
          subPath: config.yaml
        - name: config
          mountPath: /usr/local/apisix/conf/apisix.yaml
          subPath: apisix.yaml
      volumes:
      - name: config
        configMap:
          name: apisix-config
```

**Use Case**: Kubernetes, GitOps, immutable infrastructure

**Pros**:
- No etcd dependency
- GitOps friendly
- Immutable deployments

**Cons**:
- Manual synchronization across instances
- No hot reload (requires restart)
- Admin API limited functionality

---

### Mode 3: Data Plane + Control Plane (Distributed)

**Deskripsi**: Separation of concerns - control plane manages config, data plane handles traffic.

**Control Plane Configuration**:
```yaml
deployment:
  role: control_plane
  role_control_plane:
    config_provider: etcd

  etcd:
    host:
      - "http://etcd-1:2379"
      - "http://etcd-2:2379"
      - "http://etcd-3:2379"
    prefix: /apisix

  admin:
    admin_listen:
      ip: 0.0.0.0
      port: 9180
    admin_key:
      - name: admin
        key: ${ADMIN_API_KEY}
        role: admin

apisix:
  enable_admin: true          # Enable Admin API
  enable_control: true        # Enable Control API
```

**Data Plane Configuration**:
```yaml
deployment:
  role: data_plane
  role_data_plane:
    config_provider: etcd     # etcd | xds

  etcd:
    host:
      - "http://etcd-1:2379"
      - "http://etcd-2:2379"
      - "http://etcd-3:2379"
    prefix: /apisix
    timeout: 30

apisix:
  enable_admin: false         # Disable Admin API on data plane
  enable_control: true        # Enable Control API (metrics/health)
  node_listen:
    - 9080
  ssl:
    enable: true
    listen:
      - port: 9443
        enable_http3: true

nginx_config:
  worker_processes: auto      # Scale based on CPU cores
```

**Use Case**: Production, high availability, security separation

**Pros**:
- Security isolation (Admin API separate)
- Horizontal scaling of data plane
- Independent upgrades

**Cons**:
- More complex setup
- Requires etcd cluster
- Network overhead

---

## 3. Network & Port Configuration

### HTTP/HTTPS Listening

```yaml
apisix:
  # Simple single port
  node_listen: 9080

  # OR multiple ports with advanced config
  node_listen:
    - 9080                    # Simple format

    - port: 9081
      enable_http2: true      # Enable HTTP/2

    - ip: 127.0.0.2           # Bind to specific IP
      port: 9082

    - port: 9083
      enable_http3: false     # Disable HTTP/3 (default)

    - port: 9084
      enable_ipv6: true       # Enable IPv6

  # SSL/TLS ports
  ssl:
    enable: true
    listen:
      - port: 9443
        enable_http3: false   # HTTP/3 with QUIC

      - ip: 0.0.0.0
        port: 9444
        enable_http3: true    # Enable HTTP/3 on this port

      - ip: 127.0.0.1
        port: 9445            # Localhost only
```

**Scenario: Multi-Region with IPv4/IPv6**:
```yaml
apisix:
  enable_ipv6: true
  node_listen:
    # Public IPv4
    - ip: 203.0.113.10
      port: 80

    # Public IPv6
    - ip: 2001:db8::1
      port: 80

    # Internal IPv4
    - ip: 10.0.1.10
      port: 8080
```

---

### Stream (L4) TCP/UDP Ports

```yaml
apisix:
  proxy_mode: "http&stream"   # Enable both HTTP and Stream

  stream_proxy:
    tcp:
      - addr: 9100            # Simple TCP port
        tls: false

      - addr: 9101            # TCP with TLS
        tls: true

      - addr: "127.0.0.1:9102"  # Bind to specific IP

    udp:
      - 9200                  # Simple UDP port
      - "0.0.0.0:9201"        # All interfaces
      - "127.0.0.1:9202"      # Localhost only
```

**Scenario: Redis Proxy**:
```yaml
apisix:
  proxy_mode: "stream"        # Stream-only mode

  stream_proxy:
    tcp:
      - addr: 6379            # Redis default port
        tls: false

# Then create stream route:
# PUT /apisix/admin/stream_routes/1
# {
#   "remote_addr": "0.0.0.0/0",
#   "server_addr": "0.0.0.0",
#   "server_port": 6379,
#   "upstream": {
#     "type": "roundrobin",
#     "nodes": {
#       "redis-1:6379": 1,
#       "redis-2:6379": 1
#     }
#   }
# }
```

---

### Admin API & Control API

```yaml
apisix:
  enable_admin: true          # Enable Admin API
  enable_control: true        # Enable Control API

deployment:
  admin:
    admin_listen:
      ip: 127.0.0.1           # Restrict to localhost
      port: 9180

    # OR bind to specific interface
    # admin_listen:
    #   ip: 192.168.1.100
    #   port: 9180

    allow_admin:              # IP whitelist
      - 127.0.0.0/24          # Localhost
      - 192.168.1.0/24        # Internal network
      # - "::/64"             # IPv6 range

# Control API configuration
# control:
#   ip: 127.0.0.1             # Default: 127.0.0.1
#   port: 9090                # Default: 9090
```

**Scenario: Secure Admin API dengan HTTPS**:
```yaml
deployment:
  admin:
    admin_listen:
      ip: 0.0.0.0
      port: 9180

    https_admin: true         # Enable HTTPS for Admin API

    admin_api_mtls:
      admin_ssl_cert: "/path/to/admin-cert.pem"
      admin_ssl_cert_key: "/path/to/admin-key.pem"
      admin_ssl_ca_cert: "/path/to/ca.pem"

    admin_key:
      - name: admin
        key: "${ADMIN_KEY}"   # Use environment variable
        role: admin

    allow_admin:
      - 10.0.0.0/8            # Corporate network
```

---

### PROXY Protocol

**Deskripsi**: Preserve client IP when behind L4 load balancer.

```yaml
apisix:
  proxy_protocol:
    listen_http_port: 9181    # HTTP with PROXY protocol
    listen_https_port: 9182   # HTTPS with PROXY protocol
    enable_tcp_pp: true       # Enable for stream proxy
    enable_tcp_pp_to_upstream: true  # Forward to upstream
```

**Scenario: Behind AWS NLB**:
```yaml
# AWS NLB forwards with PROXY protocol v2
apisix:
  proxy_protocol:
    listen_http_port: 9181
    listen_https_port: 9182

  # Regular ports (from ALB without PROXY protocol)
  node_listen:
    - 9080
  ssl:
    listen:
      - port: 9443

# Nginx will parse PROXY protocol header to get real client IP
# Available in: $remote_addr, $realip_remote_addr
```

---

## 4. etcd Configuration

### Basic etcd Setup

```yaml
deployment:
  etcd:
    host:
      - "http://127.0.0.1:2379"
    prefix: /apisix           # Namespace in etcd
    timeout: 30               # Connection timeout (seconds)
    watch_timeout: 50         # Watch timeout (seconds)
    startup_retry: 2          # Retry count on startup
```

---

### High Availability etcd Cluster

```yaml
deployment:
  etcd:
    host:
      - "https://etcd-1.example.com:2379"
      - "https://etcd-2.example.com:2379"
      - "https://etcd-3.example.com:2379"

    prefix: /apisix
    timeout: 30
    watch_timeout: 50

    # Health check settings
    health_check_timeout: 10  # Health check timeout
    resync_delay: 5           # Resync delay after failure (+ 50% jitter)
    startup_retry: 3          # More retries for production

    # Authentication
    user: root
    password: "${ETCD_PASSWORD}"  # Use env var for security

    # TLS configuration
    tls:
      cert: /path/to/etcd-client-cert.pem
      key: /path/to/etcd-client-key.pem
      verify: true            # Verify etcd server cert
      # sni: etcd.example.com # SNI for TLS
```

**Scenario: Multi-Region etcd**:
```yaml
# Region: us-east-1
deployment:
  etcd:
    host:
      - "https://etcd-us-east-1a.internal:2379"
      - "https://etcd-us-east-1b.internal:2379"
      - "https://etcd-us-east-1c.internal:2379"
    prefix: /apisix/us-east-1
    timeout: 30

    tls:
      cert: /etc/apisix/certs/etcd-client.pem
      key: /etc/apisix/certs/etcd-client-key.pem
      verify: true

# Region: eu-west-1
deployment:
  etcd:
    host:
      - "https://etcd-eu-west-1a.internal:2379"
      - "https://etcd-eu-west-1b.internal:2379"
      - "https://etcd-eu-west-1c.internal:2379"
    prefix: /apisix/eu-west-1
    timeout: 30
```

---

## 5. Nginx Configuration

### Worker Processes

```yaml
nginx_config:
  # Auto-detect CPU cores
  worker_processes: auto

  # OR use environment variable (useful in containers)
  # worker_processes: ${APISIX_WORKER_PROCESSES}

  # OR fixed number
  # worker_processes: 4

  # CPU affinity (recommended for physical machines)
  enable_cpu_affinity: false  # false in containers
  # enable_cpu_affinity: true # true on bare metal

  # Development mode (single worker for easier debugging)
  # enable_dev_mode: true
```

**Scenario: Kubernetes dengan Resource Limits**:
```yaml
# Kubernetes Pod spec
resources:
  requests:
    cpu: "4"
    memory: "4Gi"
  limits:
    cpu: "8"
    memory: "8Gi"

# APISIX config
nginx_config:
  worker_processes: ${APISIX_WORKER_PROCESSES}  # Set by init container

# Init container calculates workers:
# CPU_LIMIT=$(cat /sys/fs/cgroup/cpu/cpu.cfs_quota_us)
# CPU_PERIOD=$(cat /sys/fs/cgroup/cpu/cpu.cfs_period_us)
# WORKERS=$((CPU_LIMIT / CPU_PERIOD))
# export APISIX_WORKER_PROCESSES=$WORKERS
```

---

### Worker Limits

```yaml
nginx_config:
  worker_rlimit_nofile: 20480  # File descriptors per worker
                                # Should be > worker_connections

  worker_shutdown_timeout: 240s # Graceful shutdown timeout
                                 # Wait for in-flight requests

  event:
    worker_connections: 10620   # Max concurrent connections per worker
                                # Total = workers × connections
```

**Sizing Guidelines**:
```
worker_connections = Expected concurrent connections / worker_processes
worker_rlimit_nofile = worker_connections × 2 (at least)

Example:
- 100k concurrent connections
- 8 worker processes
- worker_connections = 100000 / 8 = 12500
- worker_rlimit_nofile = 12500 × 2 = 25000
```

---

### Logging

```yaml
nginx_config:
  error_log: logs/error.log
  error_log_level: warn         # debug | info | notice | warn | error | crit

  http:
    enable_access_log: true
    access_log: logs/access.log
    access_log_buffer: 16384    # Buffer size (bytes)

    # Custom log format
    access_log_format: |
      "$remote_addr - $remote_user [$time_local] $http_host \"$request\" $status $body_bytes_sent $request_time \"$http_referer\" \"$http_user_agent\" $upstream_addr $upstream_status $upstream_response_time \"$upstream_scheme://$upstream_host$upstream_uri\""

    # OR use JSON format
    # access_log_format: |
    #   {"time":"$time_iso8601","client":"$remote_addr","method":"$request_method","uri":"$uri","status":$status,"body_bytes":$body_bytes_sent,"request_time":$request_time,"upstream":"$upstream_addr","upstream_status":"$upstream_status"}
    # access_log_format_escape: json
```

**Scenario: Structured Logging dengan AI Metrics**:
```yaml
nginx_config:
  http:
    access_log_format: |
      {"timestamp":"$time_iso8601","client_ip":"$remote_addr","method":"$request_method","host":"$http_host","uri":"$uri","status":$status,"bytes_sent":$body_bytes_sent,"request_time":$request_time,"referer":"$http_referer","user_agent":"$http_user_agent","upstream_addr":"$upstream_addr","upstream_status":"$upstream_status","upstream_time":"$upstream_response_time","request_type":"$request_type","llm_ttft":"$llm_time_to_first_token","llm_prompt_tokens":"$llm_prompt_tokens","llm_completion_tokens":"$llm_completion_tokens"}
    access_log_format_escape: json

  stream:
    enable_access_log: true
    access_log: logs/access_stream.log
    access_log_format: |
      "$remote_addr [$time_local] $protocol $status $bytes_sent $bytes_received $session_time"
```

---

### Timeouts

```yaml
nginx_config:
  http:
    keepalive_timeout: 60s      # Keep-alive timeout
    client_header_timeout: 60s  # Reading client request header
    client_body_timeout: 60s    # Reading client request body
    send_timeout: 10s           # Sending response to client

    # Client limits
    client_max_body_size: 0     # 0 = unlimited (default in APISIX)
                                 # Set to limit: 10m, 100m, etc.
```

**Scenario: File Upload Service**:
```yaml
nginx_config:
  http:
    client_max_body_size: 100m  # Allow 100MB uploads
    client_body_timeout: 300s   # 5 minutes to upload

    keepalive_timeout: 75s
    send_timeout: 60s
```

**Scenario: Streaming Service**:
```yaml
nginx_config:
  http:
    keepalive_timeout: 3600s    # 1 hour for long-lived connections
    send_timeout: 3600s         # 1 hour for streaming
    client_body_timeout: 60s
```

---

### Upstream Keepalive

```yaml
nginx_config:
  http:
    upstream:
      keepalive: 320            # Keepalive connections pool size
      keepalive_requests: 1000  # Requests per connection
      keepalive_timeout: 60s    # Keepalive timeout
```

**Performance Tuning**:
```yaml
# High-traffic scenario
nginx_config:
  worker_processes: 16
  event:
    worker_connections: 10000
  http:
    upstream:
      keepalive: 1000           # worker_processes × 50-100
      keepalive_requests: 10000 # Higher for persistent connections
      keepalive_timeout: 120s   # Longer timeout
```

---

### Shared Memory (lua_shared_dict)

```yaml
nginx_config:
  http:
    lua_shared_dict:
      # Core dictionaries
      internal-status: 10m
      lrucache-lock: 10m
      worker-events: 10m

      # Plugin dictionaries
      plugin-limit-req: 10m
      plugin-limit-count: 10m
      plugin-limit-conn: 10m
      plugin-api-breaker: 10m

      # Upstream dictionaries
      upstream-healthcheck: 10m
      balancer-ewma: 10m
      balancer-ewma-locks: 10m
      balancer-ewma-last-touched-at: 10m

      # Discovery & etcd
      discovery: 1m
      etcd-cluster-health-check: 10m

      # Auth & security
      jwks: 1m
      introspection: 10m
      access-tokens: 1m
      cas-auth: 10m

      # Observability
      prometheus-metrics: 10m   # Increase if many metrics
      tracing_buffer: 10m

      # Other
      ext-plugin: 1m
      tars: 1m
      ocsp-stapling: 10m
      mcp-session: 10m

  stream:
    lua_shared_dict:
      etcd-cluster-health-check-stream: 10m
      lrucache-lock-stream: 10m
      plugin-limit-conn-stream: 10m
      worker-events-stream: 10m
      tars-stream: 1m
      upstream-healthcheck-stream: 10m
```

**Troubleshooting**:
```bash
# Check shared dict usage
curl http://127.0.0.1:9090/v1/control/dump | jq '.shareddict'

# If you see errors like "no memory" in error.log:
# 1. Identify which dictionary is full
# 2. Increase its size
# 3. Reload APISIX
```

**Sizing Guidelines**:
- `plugin-limit-*`: 10m can store ~1M entries
- `upstream-healthcheck`: 1m per 100 upstream nodes
- `prometheus-metrics`: 10m baseline, +5m per 10k routes
- `worker-events`: Rarely needs increase
- Custom dicts: Start with 10m, monitor usage

---

## 6. Plugin Configuration

### Global Plugin Attributes

```yaml
plugin_attr:
  # Prometheus plugin
  prometheus:
    export_uri: /apisix/prometheus/metrics
    metric_prefix: apisix_
    enable_export_server: true
    export_addr:
      ip: 127.0.0.1
      port: 9091
    refresh_interval: 15      # Metric cache refresh (seconds)

    # Custom metrics with extra labels
    metrics:
      http_status:
        expire: 0             # Never expire (0)
        extra_labels:
          - upstream_addr: $upstream_addr
          - status: $upstream_status

      http_latency:
        expire: 3600          # 1 hour
        extra_labels:
          - upstream_addr: $upstream_addr

      bandwidth:
        expire: 0
        extra_labels:
          - upstream_addr: $upstream_addr

    # Custom histogram buckets
    default_buckets:
      - 10    # 10ms
      - 50    # 50ms
      - 100   # 100ms
      - 200   # 200ms
      - 500   # 500ms
      - 1000  # 1s
      - 2000  # 2s
      - 5000  # 5s

  # SkyWalking plugin
  skywalking:
    service_name: APISIX
    service_instance_name: "${HOSTNAME}"
    endpoint_addr: http://skywalking-oap:12800
    report_interval: 3

  # OpenTelemetry plugin
  opentelemetry:
    trace_id_source: x-request-id
    resource:
      service.name: APISIX
      service.namespace: production
      service.version: 3.7.0
    collector:
      address: otel-collector:4318
      request_timeout: 3
      request_headers:
        Authorization: "Bearer ${OTEL_TOKEN}"
    batch_span_processor:
      drop_on_queue_full: false
      max_queue_size: 1024
      batch_timeout: 2
      inactive_timeout: 1
      max_export_batch_size: 16
    set_ngx_var: false        # Don't export to nginx vars (performance)

  # Log Rotate plugin
  log-rotate:
    timeout: 10000            # Milliseconds
    interval: 3600            # Seconds (1 hour)
    max_kept: 168             # Keep 7 days (168 hours)
    max_size: -1              # No size limit (-1)
    enable_compression: true  # Gzip old logs

  # Zipkin plugin
  zipkin:
    set_ngx_var: false

  # Inspect plugin (debugging)
  inspect:
    delay: 3                  # Check hooks file every 3s
    hooks_file: "/usr/local/apisix/plugin_inspect_hooks.lua"

  # Proxy Mirror plugin
  proxy-mirror:
    timeout:
      connect: 60s
      read: 60s
      send: 60s

  # Redirect plugin
  # redirect:
  #   https_port: 8443        # Default HTTPS port for redirects

  # Dubbo Proxy plugin
  dubbo-proxy:
    upstream_multiplex_count: 32

  # Server Info plugin
  server-info:
    report_ttl: 60            # Report interval to etcd
```

---

### Enable/Disable Plugins

```yaml
# HTTP plugins (sorted by priority - high to low)
plugins:
  - real-ip                        # priority: 23000
  - ai                             # priority: 22900
  - client-control                 # priority: 22000
  - request-id                     # priority: 12015

  # Tracing
  - zipkin                         # priority: 12011
  # - skywalking                   # priority: 12010 (disabled)
  # - opentelemetry                # priority: 12009 (disabled)

  # External plugins
  - ext-plugin-pre-req             # priority: 12000

  # Fault injection & mocking
  - fault-injection                # priority: 11000
  - mocking                        # priority: 10900

  # Serverless
  - serverless-pre-function        # priority: 10000

  # Security
  - cors                           # priority: 4000
  - ip-restriction                 # priority: 3000
  - ua-restriction                 # priority: 2999
  - referer-restriction            # priority: 2990
  - csrf                           # priority: 2980
  - uri-blocker                    # priority: 2900
  - request-validation             # priority: 2800
  - chaitin-waf                    # priority: 2700

  # Authentication (executed in order)
  - multi-auth                     # priority: 2600
  - openid-connect                 # priority: 2599
  - cas-auth                       # priority: 2597
  - authz-casbin                   # priority: 2560
  - authz-casdoor                  # priority: 2559
  - wolf-rbac                      # priority: 2555
  - ldap-auth                      # priority: 2540
  - hmac-auth                      # priority: 2530
  - basic-auth                     # priority: 2520
  - jwt-auth                       # priority: 2510
  - jwe-decrypt                    # priority: 2509
  - key-auth                       # priority: 2500

  # Authorization
  - consumer-restriction           # priority: 2400
  - attach-consumer-label          # priority: 2399
  - forward-auth                   # priority: 2002
  - opa                            # priority: 2001
  - authz-keycloak                 # priority: 2000

  # Caching & transformation
  - proxy-cache                    # priority: 1085
  - body-transformer               # priority: 1080

  # AI plugins
  - ai-prompt-template             # priority: 1071
  - ai-prompt-decorator            # priority: 1070
  - ai-prompt-guard                # priority: 1072
  - ai-rag                         # priority: 1060
  - ai-aws-content-moderation      # priority: 1040
  - ai-rate-limiting               # priority: 1030

  # Traffic management
  - proxy-mirror                   # priority: 1010
  - proxy-rewrite                  # priority: 1008
  - workflow                       # priority: 1006
  - api-breaker                    # priority: 1005
  - limit-conn                     # priority: 1003
  - limit-count                    # priority: 1002
  - limit-req                      # priority: 1001

  # AI Proxy
  - ai-proxy                       # priority: 999
  - ai-proxy-multi                 # priority: 998

  # Compression
  - gzip                           # priority: 995

  # Routing
  - traffic-split                  # priority: 966
  - redirect                       # priority: 900
  - response-rewrite               # priority: 899

  # Protocol transformation
  - mcp-bridge                     # priority: 510
  - degraphql                      # priority: 509
  - kafka-proxy                    # priority: 508
  - grpc-transcode                 # priority: 506
  - grpc-web                       # priority: 505
  - http-dubbo                     # priority: 504

  # Observability
  - public-api                     # priority: 501
  - prometheus                     # priority: 500
  - datadog                        # priority: 495

  # Logging (all priority 400-410)
  - lago                           # priority: 415
  - loki-logger                    # priority: 414
  - elasticsearch-logger           # priority: 413
  - echo                           # priority: 412
  - loggly                         # priority: 411
  - http-logger                    # priority: 410
  - splunk-hec-logging             # priority: 409
  - skywalking-logger              # priority: 408
  - google-cloud-logging           # priority: 407
  - sls-logger                     # priority: 406
  - tcp-logger                     # priority: 405
  - kafka-logger                   # priority: 403
  - rocketmq-logger                # priority: 402
  - syslog                         # priority: 401
  - udp-logger                     # priority: 400
  - file-logger                    # priority: 399
  - clickhouse-logger              # priority: 398
  - tencent-cloud-cls              # priority: 397

  # Debugging
  - inspect                        # priority: 200

  # Custom plugins (use priority 0-100)
  - example-plugin                 # priority: 0

  # Serverless (negative priority - run after upstream)
  - aws-lambda                     # priority: -1899
  - azure-functions                # priority: -1900
  - openwhisk                      # priority: -1901
  - openfunction                   # priority: -1902
  - serverless-post-function       # priority: -2000

  # External plugins post
  - ext-plugin-post-req            # priority: -3000
  - ext-plugin-post-resp           # priority: -4000

# Stream plugins (L4)
stream_plugins:
  - ip-restriction                 # priority: 3000
  - limit-conn                     # priority: 1003
  - mqtt-proxy                     # priority: 1000
  - syslog                         # priority: 401
```

**Custom Plugin Loading**:
```yaml
# To disable a plugin, comment it out or remove it

# To add custom plugin:
plugins:
  - my-custom-plugin              # priority defined in plugin code

# Plugin file location:
# apisix/plugins/my-custom-plugin.lua
```

---

## 7. SSL/TLS Configuration

### Basic SSL/TLS

```yaml
apisix:
  ssl:
    enable: true
    listen:
      - port: 9443
        enable_http3: false

    ssl_protocols: "TLSv1.2 TLSv1.3"
    ssl_ciphers: "ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384"

    ssl_session_tickets: false    # Disable for PFS
    # ssl_trusted_certificate: system

    # Fallback SNI if client doesn't send SNI
    # fallback_sni: "default.example.com"
```

---

### HTTP/3 (QUIC) Configuration

```yaml
apisix:
  ssl:
    enable: true
    listen:
      # HTTP/3 requires separate port
      - port: 9443
        enable_http3: true      # Enable QUIC/HTTP3

      # Can have both HTTP/2 and HTTP/3
      - port: 9444
        enable_http3: false     # HTTP/2 only
```

**Client Usage**:
```bash
# HTTP/3 client
curl --http3 https://example.com:9443/

# Server advertises HTTP/3 via Alt-Svc header:
# Alt-Svc: h3=":9443"; ma=86400
```

---

### Mutual TLS (mTLS)

**SSL Certificate with Client Verification**:
```bash
# Create SSL with mTLS
curl -X PUT http://127.0.0.1:9180/apisix/admin/ssl/1 \
  -H 'X-API-KEY: edd1c9f0985e76a2' \
  -d '{
    "sni": "api.example.com",
    "cert": "'"$(cat server-cert.pem)"'",
    "key": "'"$(cat server-key.pem)"'",
    "client": {
      "ca": "'"$(cat ca-cert.pem)"'",
      "depth": 2,
      "skip_mtls_uri_regex": [
        "^/public/.*",
        "^/health$",
        "^/metrics$"
      ]
    },
    "ssl_protocols": "TLSv1.2 TLSv1.3"
  }'
```

**Testing**:
```bash
# With valid client cert
curl https://api.example.com:9443/api/data \
  --cert client-cert.pem \
  --key client-key.pem \
  --cacert ca-cert.pem

# Without client cert (should fail except for /public/*)
curl https://api.example.com:9443/api/data  # 400 Bad Request

# Public endpoint (skips mTLS)
curl https://api.example.com:9443/public/info  # 200 OK
```

---

### Upstream TLS (APISIX as Client)

```bash
# Create upstream with TLS client certificate
curl -X PUT http://127.0.0.1:9180/apisix/admin/upstreams/1 \
  -H 'X-API-KEY: edd1c9f0985e76a2' \
  -d '{
    "type": "roundrobin",
    "scheme": "https",
    "nodes": {
      "backend.example.com:443": 1
    },
    "tls": {
      "client_cert_id": 2
    },
    "pass_host": "node",
    "upstream_host": "backend.example.com"
  }'

# Create client certificate (type: client)
curl -X PUT http://127.0.0.1:9180/apisix/admin/ssl/2 \
  -H 'X-API-KEY: edd1c9f0985e76a2' \
  -d '{
    "type": "client",
    "cert": "'"$(cat client-cert.pem)"'",
    "key": "'"$(cat client-key.pem)"'"
  }'
```

---

### Data Encryption (Keyring)

```yaml
apisix:
  data_encryption:
    enable_encrypt_fields: true
    keyring:
      - qeddd145sfvddff3    # Primary key (AES-128-CBC, 16 hex chars)
      - edd1c9f0985e76a2    # Old key (for decryption)

    # IMPORTANT: Key rotation
    # 1. Add new key at the top
    # 2. Keep old keys for decryption
    # 3. After all data re-encrypted, remove old keys
```

**Encrypted Fields**:
- SSL private keys
- Plugin `encrypt_fields` (e.g., API keys, passwords)

**Plugin with Encryption**:
```bash
# Plugin schema with encrypted field
curl -X PUT http://127.0.0.1:9180/apisix/admin/routes/1 \
  -H 'X-API-KEY: edd1c9f0985e76a2' \
  -d '{
    "uri": "/api/*",
    "plugins": {
      "custom-auth": {
        "api_key": "secret-key-123",  # Will be encrypted in etcd
        "_meta": {
          "encrypt_fields": ["api_key"]
        }
      }
    },
    "upstream": {
      "type": "roundrobin",
      "nodes": {
        "127.0.0.1:8080": 1
      }
    }
  }'

# In etcd, api_key is stored encrypted:
# "api_key": "encrypted:abc123def456..."
```

---

## 8. Service Discovery

### Consul

```yaml
discovery:
  consul:
    servers:
      - "http://consul-1:8500"
      - "http://consul-2:8500"
      - "http://consul-3:8500"

    skip_services:           # Services to ignore
      - "consul"
      - "vault"

    timeout:
      connect: 2000          # 2 seconds
      read: 2000
      wait: 60               # Long polling timeout

    weight: 1                # Default node weight
    fetch_interval: 3        # Polling interval (if not keepalive)
    keepalive: true          # Use long polling (recommended)

    default_service:         # Fallback if service not found
      host: "127.0.0.1"
      port: 8080
      metadata:
        fail_timeout: 1
        weight: 1
        max_fails: 1

    dump:
      path: "logs/consul.dump"
      expire: 2592000        # 30 days
      load_on_init: true     # Load dump on startup (faster)
```

**Usage**:
```bash
# Register service in Consul
curl -X PUT http://consul:8500/v1/agent/service/register \
  -d '{
    "ID": "web-1",
    "Name": "web",
    "Tags": ["v1", "production"],
    "Address": "192.168.1.10",
    "Port": 8080,
    "Check": {
      "HTTP": "http://192.168.1.10:8080/health",
      "Interval": "10s"
    }
  }'

# Create route using Consul discovery
curl -X PUT http://127.0.0.1:9180/apisix/admin/routes/1 \
  -H 'X-API-KEY: edd1c9f0985e76a2' \
  -d '{
    "uri": "/web/*",
    "upstream": {
      "service_name": "web",
      "discovery_type": "consul",
      "type": "roundrobin"
    }
  }'

# APISIX will:
# 1. Query Consul for "web" service
# 2. Get healthy instances
# 3. Load balance across them
# 4. Auto-update when instances change
```

---

### Kubernetes

```yaml
discovery:
  kubernetes:
    # Single-cluster mode
    service:
      schema: https
      host: ${KUBERNETES_SERVICE_HOST}
      port: ${KUBERNETES_SERVICE_PORT}

    client:
      token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
      # OR use token directly:
      # token: "eyJhbGciOiJSUzI1NiIsImtpZCI6..."

    # Namespace filtering
    namespace_selector:
      equal: default          # Only watch "default" namespace
      # OR
      # not_equal: kube-system
      # OR
      # match:
      #   - default
      #   - production
      #   - ^staging-.*$
      # OR
      # not_match:
      #   - kube-system
      #   - kube-public

    # Label filtering
    label_selector: |
      app=web,tier=frontend

    shared_size: 1m           # 1m can store ~1000 endpoints

# Multi-cluster mode
# discovery:
#   - id: prod      # Cluster ID (max 8 chars, lowercase)
#     service:
#       schema: https
#       host: prod-k8s-api.example.com
#       port: 6443
#     client:
#       token_file: /etc/apisix/k8s-prod-token
#     namespace_selector:
#       equal: production
#     shared_size: 10m
#
#   - id: staging
#     service:
#       schema: https
#       host: staging-k8s-api.example.com
#       port: 6443
#     client:
#       token_file: /etc/apisix/k8s-staging-token
#     namespace_selector:
#       equal: staging
#     shared_size: 5m
```

**Usage**:
```yaml
# Kubernetes Service
apiVersion: v1
kind: Service
metadata:
  name: backend
  namespace: default
  labels:
    app: backend
spec:
  selector:
    app: backend
  ports:
  - port: 8080
    targetPort: 8080
---
# APISIX Route
# PUT /apisix/admin/routes/1
{
  "uri": "/api/*",
  "upstream": {
    "service_name": "backend.default.svc.cluster.local",
    "discovery_type": "kubernetes",
    "type": "roundrobin"
  }
}

# OR using multi-cluster:
# {
#   "uri": "/api/*",
#   "upstream": {
#     "service_name": "prod:backend.production.svc.cluster.local",
#     "discovery_type": "kubernetes",
#     "type": "roundrobin"
#   }
# }
```

---

### Nacos

```yaml
discovery:
  nacos:
    host:
      - "http://nacos-1:8848"
      - "http://nacos-2:8848"

    prefix: "/nacos/v1/"
    fetch_interval: 30        # Seconds
    weight: 100               # Default weight

    timeout:
      connect: 2000
      send: 2000
      read: 5000

    # Alibaba Cloud MSE (Microservices Engine)
    access_key: "${NACOS_ACCESS_KEY}"
    secret_key: "${NACOS_SECRET_KEY}"
```

---

### Eureka

```yaml
discovery:
  eureka:
    host:
      - "http://eureka-1:8761"
      - "http://eureka-2:8761"

    prefix: /eureka/
    fetch_interval: 30
    weight: 100

    timeout:
      connect: 2000
      send: 2000
      read: 5000
```

---

### DNS-based Discovery

```yaml
discovery:
  dns:
    servers:
      - "127.0.0.1:8600"      # Consul DNS
      # - "1.1.1.1"           # Cloudflare

    # OR use system resolver
    # resolv_conf: /etc/resolv.conf

    order:                    # Resolution order
      - last                  # Try last successful type first
      - SRV                   # DNS SRV records
      - A                     # IPv4
      - AAAA                  # IPv6
      - CNAME                 # Canonical name
```

**Usage**:
```bash
# Create SRV record (via Consul DNS)
# _web._tcp.service.consul. 0 IN SRV 1 1 8080 web-1.node.consul.
# _web._tcp.service.consul. 0 IN SRV 1 1 8080 web-2.node.consul.

# Create route
curl -X PUT http://127.0.0.1:9180/apisix/admin/routes/1 \
  -H 'X-API-KEY: edd1c9f0985e76a2' \
  -d '{
    "uri": "/web/*",
    "upstream": {
      "service_name": "_web._tcp.service.consul",
      "discovery_type": "dns",
      "type": "roundrobin"
    }
  }'
```

---

## 9. Use Case Scenarios

### Scenario 1: Microservices API Gateway

**Requirements**:
- Multiple microservices behind APISIX
- JWT authentication
- Rate limiting per consumer
- Service discovery via Consul
- Distributed tracing
- Metrics collection

**Configuration**:
```yaml
# config.yaml
apisix:
  node_listen:
    - 80
  ssl:
    enable: true
    listen:
      - port: 443
        enable_http3: true

deployment:
  role: data_plane
  role_data_plane:
    config_provider: etcd

  etcd:
    host:
      - "https://etcd-1:2379"
      - "https://etcd-2:2379"
      - "https://etcd-3:2379"
    prefix: /apisix
    tls:
      verify: true

discovery:
  consul:
    servers:
      - "http://consul:8500"
    keepalive: true
    fetch_interval: 3

plugins:
  - request-id
  - zipkin
  - jwt-auth
  - limit-count
  - prometheus
  - http-logger

plugin_attr:
  zipkin:
    endpoint_addr: http://zipkin:9411/api/v2/spans

  prometheus:
    enable_export_server: true
    export_addr:
      ip: 0.0.0.0
      port: 9091
```

**Routes**:
```bash
# User service
curl -X PUT http://127.0.0.1:9180/apisix/admin/routes/1 \
  -H 'X-API-KEY: edd1c9f0985e76a2' \
  -d '{
    "name": "user-service",
    "uri": "/api/users/*",
    "plugins": {
      "jwt-auth": {},
      "limit-count": {
        "count": 100,
        "time_window": 60,
        "key_type": "var",
        "key": "consumer_name"
      },
      "zipkin": {
        "sample_ratio": 1
      }
    },
    "upstream": {
      "service_name": "user-service",
      "discovery_type": "consul",
      "type": "roundrobin"
    }
  }'

# Product service
curl -X PUT http://127.0.0.1:9180/apisix/admin/routes/2 \
  -H 'X-API-KEY: edd1c9f0985e76a2' \
  -d '{
    "name": "product-service",
    "uri": "/api/products/*",
    "plugins": {
      "jwt-auth": {},
      "limit-count": {
        "count": 200,
        "time_window": 60,
        "key_type": "var",
        "key": "consumer_name"
      },
      "proxy-cache": {
        "cache_ttl": 300,
        "cache_zone": "memory_cache"
      }
    },
    "upstream": {
      "service_name": "product-service",
      "discovery_type": "consul",
      "type": "chash",
      "hash_on": "consumer",
      "checks": {
        "active": {
          "http_path": "/health",
          "healthy": {
            "interval": 2,
            "successes": 2
          },
          "unhealthy": {
            "interval": 1,
            "http_failures": 3
          }
        }
      }
    }
  }'

# Consumer
curl -X PUT http://127.0.0.1:9180/apisix/admin/consumers/alice \
  -H 'X-API-KEY: edd1c9f0985e76a2' \
  -d '{
    "username": "alice",
    "plugins": {
      "jwt-auth": {
        "key": "alice-key",
        "secret": "alice-secret",
        "algorithm": "HS256"
      }
    }
  }'
```

---

### Scenario 2: AI Gateway

**Requirements**:
- Route requests to multiple AI providers (OpenAI, Anthropic, etc.)
- Rate limiting for AI APIs
- Prompt template injection
- Token counting and logging
- Cost tracking

**Configuration**:
```yaml
plugins:
  - ai
  - ai-proxy
  - ai-prompt-template
  - ai-rate-limiting
  - prometheus

plugin_attr:
  prometheus:
    enable_export_server: true
    export_addr:
      ip: 0.0.0.0
      port: 9091
```

**Routes**:
```bash
# OpenAI proxy
curl -X PUT http://127.0.0.1:9180/apisix/admin/routes/1 \
  -H 'X-API-KEY: edd1c9f0985e76a2' \
  -d '{
    "name": "openai-chat",
    "uri": "/v1/chat/completions",
    "plugins": {
      "key-auth": {},
      "ai-prompt-template": {
        "templates": [
          {
            "role": "system",
            "content": "You are a helpful assistant. Always be concise."
          }
        ]
      },
      "ai-rate-limiting": {
        "max_tokens_per_minute": 100000,
        "max_requests_per_minute": 60
      },
      "ai-proxy": {
        "provider": "openai",
        "api_key": "${OPENAI_API_KEY}",
        "model": "gpt-4"
      }
    },
    "upstream": {
      "scheme": "https",
      "type": "roundrobin",
      "nodes": {
        "api.openai.com:443": 1
      },
      "pass_host": "node"
    }
  }'

# Multi-provider with fallback
curl -X PUT http://127.0.0.1:9180/apisix/admin/routes/2 \
  -H 'X-API-KEY: edd1c9f0985e76a2' \
  -d '{
    "name": "ai-chat-multi",
    "uri": "/ai/chat",
    "plugins": {
      "key-auth": {},
      "ai-proxy-multi": {
        "providers": [
          {
            "provider": "openai",
            "api_key": "${OPENAI_API_KEY}",
            "model": "gpt-4",
            "priority": 1
          },
          {
            "provider": "anthropic",
            "api_key": "${ANTHROPIC_API_KEY}",
            "model": "claude-3-opus",
            "priority": 2
          }
        ],
        "fallback": true
      }
    }
  }'

# Consumer with AI budget
curl -X PUT http://127.0.0.1:9180/apisix/admin/consumers/company-a \
  -H 'X-API-KEY: edd1c9f0985e76a2' \
  -d '{
    "username": "company-a",
    "plugins": {
      "key-auth": {
        "key": "company-a-key-123"
      },
      "ai-rate-limiting": {
        "max_tokens_per_hour": 1000000,
        "max_requests_per_hour": 1000
      }
    }
  }'
```

---

### Scenario 3: Multi-Tenant SaaS Platform

**Requirements**:
- Tenant isolation
- Per-tenant rate limiting
- Per-tenant authentication
- Per-tenant custom domains
- Tenant-level analytics

**Configuration**:
```bash
# Tenant A (custom domain)
curl -X PUT http://127.0.0.1:9180/apisix/admin/routes/tenant-a \
  -H 'X-API-KEY: edd1c9f0985e76a2' \
  -d '{
    "name": "tenant-a",
    "host": "tenant-a.example.com",
    "uri": "/api/*",
    "plugins": {
      "key-auth": {},
      "consumer-restriction": {
        "whitelist": ["tenant-a-user-1", "tenant-a-user-2"]
      },
      "limit-count": {
        "count": 1000,
        "time_window": 3600,
        "key_type": "var",
        "key": "http_host"
      },
      "proxy-rewrite": {
        "headers": {
          "X-Tenant-ID": "tenant-a"
        }
      },
      "prometheus": {
        "prefer_name": true
      }
    },
    "upstream": {
      "type": "roundrobin",
      "nodes": {
        "backend:8080": 1
      }
    }
  }'

# SSL for tenant A
curl -X PUT http://127.0.0.1:9180/apisix/admin/ssl/tenant-a \
  -H 'X-API-KEY: edd1c9f0985e76a2' \
  -d '{
    "sni": "tenant-a.example.com",
    "cert": "'"$(cat tenant-a-cert.pem)"'",
    "key": "'"$(cat tenant-a-key.pem)"'"
  }'

# Tenant A consumers
curl -X PUT http://127.0.0.1:9180/apisix/admin/consumers/tenant-a-user-1 \
  -H 'X-API-KEY: edd1c9f0985e76a2' \
  -d '{
    "username": "tenant-a-user-1",
    "plugins": {
      "key-auth": {
        "key": "tenant-a-user-1-key"
      }
    },
    "labels": {
      "tenant": "tenant-a"
    }
  }'

# Tenant B (different rate limits)
curl -X PUT http://127.0.0.1:9180/apisix/admin/routes/tenant-b \
  -H 'X-API-KEY: edd1c9f0985e76a2' \
  -d '{
    "name": "tenant-b",
    "host": "tenant-b.example.com",
    "uri": "/api/*",
    "plugins": {
      "key-auth": {},
      "consumer-restriction": {
        "whitelist": ["tenant-b-user-1"]
      },
      "limit-count": {
        "count": 10000,
        "time_window": 3600,
        "key_type": "var",
        "key": "http_host"
      },
      "proxy-rewrite": {
        "headers": {
          "X-Tenant-ID": "tenant-b"
        }
      }
    },
    "upstream": {
      "type": "roundrobin",
      "nodes": {
        "backend:8080": 1
      }
    }
  }'
```

---

### Scenario 4: Blue-Green Deployment

**Requirements**:
- Gradual traffic shifting
- A/B testing
- Canary releases

**Configuration**:
```bash
# Create upstreams
curl -X PUT http://127.0.0.1:9180/apisix/admin/upstreams/blue \
  -H 'X-API-KEY: edd1c9f0985e76a2' \
  -d '{
    "type": "roundrobin",
    "nodes": {
      "blue-v1.backend:8080": 1
    }
  }'

curl -X PUT http://127.0.0.1:9180/apisix/admin/upstreams/green \
  -H 'X-API-KEY: edd1c9f0985e76a2' \
  -d '{
    "type": "roundrobin",
    "nodes": {
      "green-v2.backend:8080": 1
    }
  }'

# Traffic split route (90% blue, 10% green)
curl -X PUT http://127.0.0.1:9180/apisix/admin/routes/1 \
  -H 'X-API-KEY: edd1c9f0985e76a2' \
  -d '{
    "uri": "/api/*",
    "plugins": {
      "traffic-split": {
        "rules": [
          {
            "weighted_upstreams": [
              {
                "upstream_id": "blue",
                "weight": 90
              },
              {
                "upstream_id": "green",
                "weight": 10
              }
            ]
          }
        ]
      }
    },
    "upstream_id": "blue"
  }'

# Gradually increase green traffic:
# 90/10 → 70/30 → 50/50 → 30/70 → 0/100

# Header-based routing (beta users to green)
curl -X PUT http://127.0.0.1:9180/apisix/admin/routes/1 \
  -H 'X-API-KEY: edd1c9f0985e76a2' \
  -d '{
    "uri": "/api/*",
    "plugins": {
      "traffic-split": {
        "rules": [
          {
            "match": [
              {
                "vars": [
                  ["http_x_beta_user", "==", "true"]
                ]
              }
            ],
            "weighted_upstreams": [
              {
                "upstream_id": "green",
                "weight": 1
              }
            ]
          },
          {
            "weighted_upstreams": [
              {
                "upstream_id": "blue",
                "weight": 1
              }
            ]
          }
        ]
      }
    },
    "upstream_id": "blue"
  }'
```

---

### Scenario 5: gRPC Gateway

**Requirements**:
- gRPC to HTTP transcoding
- gRPC health checking
- Load balancing
- TLS to upstream

**Configuration**:
```bash
# gRPC transcoding
curl -X PUT http://127.0.0.1:9180/apisix/admin/routes/1 \
  -H 'X-API-KEY: edd1c9f0985e76a2' \
  -d '{
    "uri": "/grpc/user/*",
    "plugins": {
      "grpc-transcode": {
        "proto_id": "1",
        "service": "UserService",
        "method": "GetUser"
      }
    },
    "upstream": {
      "scheme": "grpcs",
      "type": "roundrobin",
      "nodes": {
        "grpc-backend:50051": 1
      },
      "checks": {
        "active": {
          "type": "grpc",
          "grpc_service": "grpc.health.v1.Health",
          "grpc_method": "Check",
          "healthy": {
            "interval": 2,
            "successes": 2
          }
        }
      }
    }
  }'

# Upload proto file
curl -X PUT http://127.0.0.1:9180/apisix/admin/protos/1 \
  -H 'X-API-KEY: edd1c9f0985e76a2' \
  -d '{
    "content": "syntax = \"proto3\";\npackage user;\nservice UserService {\n  rpc GetUser(UserRequest) returns (UserResponse) {}\n}\nmessage UserRequest {\n  string id = 1;\n}\nmessage UserResponse {\n  string id = 1;\n  string name = 2;\n}"
  }'

# Test
curl http://127.0.0.1:9080/grpc/user/123
# Translated to gRPC call: UserService.GetUser({id: "123"})
```

---

### Scenario 6: WebSocket Proxy

**Requirements**:
- WebSocket support
- Load balancing WebSocket connections
- Authentication before upgrade

**Configuration**:
```bash
curl -X PUT http://127.0.0.1:9180/apisix/admin/routes/1 \
  -H 'X-API-KEY: edd1c9f0985e76a2' \
  -d '{
    "uri": "/ws/*",
    "enable_websocket": true,
    "plugins": {
      "key-auth": {}
    },
    "upstream": {
      "type": "roundrobin",
      "nodes": {
        "ws-backend-1:8080": 1,
        "ws-backend-2:8080": 1
      }
    }
  }'

# Client connects:
# wscat -c "ws://localhost:9080/ws/chat?apikey=user-key-123"
```

---

## 10. Environment Variables

### Supported Environment Variables

```bash
# Worker processes (override config)
export APISIX_WORKER_PROCESSES=16

# Deployment settings
export APISIX_DEPLOYMENT_ROLE=data_plane
export APISIX_DEPLOYMENT_ETCD_HOST="https://etcd:2379"
export APISIX_DEPLOYMENT_ETCD_PREFIX="/apisix"

# Admin API
export APISIX_ADMIN_API_KEY="edd1c9f0985e76a2"

# etcd authentication
export ETCD_USER=root
export ETCD_PASSWORD=secret

# Service discovery
export KUBERNETES_SERVICE_HOST=10.0.0.1
export KUBERNETES_SERVICE_PORT=6443

# Custom environment variables (access in config)
nginx_config:
  envs:
    - MY_CUSTOM_VAR
    - API_VERSION

# Then use in Lua:
# local my_var = os.getenv("MY_CUSTOM_VAR")
```

---

### Docker Environment

**Dockerfile**:
```dockerfile
FROM apache/apisix:3.7.0

# Copy custom config
COPY config.yaml /usr/local/apisix/conf/config.yaml

# Set environment variables
ENV APISIX_WORKER_PROCESSES=8
ENV APISIX_ADMIN_API_KEY=${ADMIN_KEY}

EXPOSE 9080 9443
```

**docker-compose.yml**:
```yaml
version: '3'

services:
  etcd:
    image: bitnami/etcd:3.5
    environment:
      - ALLOW_NONE_AUTHENTICATION=yes
      - ETCD_ADVERTISE_CLIENT_URLS=http://etcd:2379
    ports:
      - "2379:2379"

  apisix:
    image: apache/apisix:3.7.0
    volumes:
      - ./config.yaml:/usr/local/apisix/conf/config.yaml
    environment:
      - APISIX_WORKER_PROCESSES=4
    ports:
      - "9080:9080"
      - "9443:9443"
      - "9180:9180"
    depends_on:
      - etcd
```

---

### Kubernetes Deployment

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: apisix-config
data:
  config.yaml: |
    deployment:
      role: data_plane
      role_data_plane:
        config_provider: etcd
      etcd:
        host:
          - "http://etcd:2379"

    apisix:
      node_listen:
        - 9080
---
apiVersion: v1
kind: Secret
metadata:
  name: apisix-secrets
type: Opaque
stringData:
  admin-key: edd1c9f0985e76a2
  etcd-password: secret
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: apisix
spec:
  replicas: 3
  selector:
    matchLabels:
      app: apisix
  template:
    metadata:
      labels:
        app: apisix
    spec:
      containers:
      - name: apisix
        image: apache/apisix:3.7.0
        ports:
        - containerPort: 9080
          name: http
        - containerPort: 9443
          name: https
        env:
        - name: APISIX_WORKER_PROCESSES
          value: "4"
        - name: APISIX_ADMIN_API_KEY
          valueFrom:
            secretKeyRef:
              name: apisix-secrets
              key: admin-key
        - name: ETCD_PASSWORD
          valueFrom:
            secretKeyRef:
              name: apisix-secrets
              key: etcd-password
        volumeMounts:
        - name: config
          mountPath: /usr/local/apisix/conf/config.yaml
          subPath: config.yaml
        resources:
          requests:
            cpu: "2"
            memory: "2Gi"
          limits:
            cpu: "4"
            memory: "4Gi"
        livenessProbe:
          httpGet:
            path: /status
            port: 9090
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /status/ready
            port: 9090
          initialDelaySeconds: 10
          periodSeconds: 5
      volumes:
      - name: config
        configMap:
          name: apisix-config
---
apiVersion: v1
kind: Service
metadata:
  name: apisix
spec:
  type: LoadBalancer
  ports:
  - port: 80
    targetPort: 9080
    name: http
  - port: 443
    targetPort: 9443
    name: https
  selector:
    app: apisix
```

---

## Kesimpulan

Dokumentasi ini mencakup:

1. **Struktur Konfigurasi**: File-file config dan hirarkinya
2. **Deployment Modes**: Traditional, Standalone, Data/Control Plane
3. **Network Configuration**: HTTP, HTTPS, HTTP/3, Stream (L4), Admin API
4. **etcd Configuration**: Single node, cluster, HA, TLS
5. **Nginx Configuration**: Workers, limits, logging, timeouts, shared memory
6. **Plugin Configuration**: Global attributes, enable/disable
7. **SSL/TLS**: Basic, HTTP/3, mTLS, upstream TLS, encryption
8. **Service Discovery**: Consul, Kubernetes, Nacos, Eureka, DNS
9. **Use Cases**: Microservices, AI Gateway, Multi-tenant, Blue-Green, gRPC, WebSocket
10. **Environment Variables**: Docker, Kubernetes deployments

Setiap section dilengkapi dengan:
- Penjelasan parameter
- Contoh konfigurasi
- Use case scenarios yang representatif
- Best practices dan tuning guidelines
- Troubleshooting tips

Dokumentasi ini dapat digunakan sebagai referensi lengkap untuk mengkonfigurasi Apache APISIX di berbagai environment dan use case.
