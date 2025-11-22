# Dokumentasi Teknis Apache APISIX

Selamat datang di dokumentasi teknis lengkap untuk Apache APISIX. Dokumentasi ini dibuat untuk memberikan pemahaman mendalam tentang arsitektur, cara kerja, dan konfigurasi sistem.

## Daftar Dokumen

### [01. Arsitektur Sistem](01-arsitektur-sistem.md)
**Topik**: Arsitektur, C4 Model, Design Patterns, Critical Parts

Dokumen ini menjelaskan:
- Gambaran umum arsitektur Apache APISIX
- **C4 Model Diagrams**:
  - Context Diagram - Interaksi sistem dengan external entities
  - Container Diagram - Komponen internal APISIX
  - Component Diagram - Detail setiap komponen utama
- **Design Patterns** yang digunakan:
  - Plugin Pattern (Strategy Pattern)
  - Factory Pattern
  - Observer Pattern
  - Chain of Responsibility
  - Template Method Pattern
  - Object Pool Pattern
  - Proxy Pattern
  - Decorator Pattern
- **Critical Parts** yang perlu perhatian khusus:
  - Request Context Management
  - Plugin Priority Order
  - Shared Memory Management
  - etcd Connection Resilience
  - LRU Cache Strategy
  - SSL/TLS Client Verification
  - X-Forwarded-* Header Trust
  - Worker Process Lifecycle
  - Graceful Shutdown
  - Health Check Configuration

**Target Audience**: Developers, Architects, DevOps Engineers

---

### [02. Cara Kerja Code](02-cara-kerja-code.md)
**Topik**: Request Lifecycle, Execution Flow, Internal Processing

Dokumen ini menjelaskan detail teknis tentang:
- **Request Lifecycle**: Flow lengkap dari initialization hingga response
- **HTTP Request Flow**: Detail setiap langkah di access phase
  - Context Initialization
  - URI Normalization
  - Security (mTLS, X-Forwarded headers)
  - Route Matching
  - Plugin Execution
  - Upstream Handling
- **Stream (L4) Request Flow**: TCP/UDP proxy processing
- **Plugin Execution Flow**:
  - Plugin loading dan filtering
  - Phase-based execution (rewrite, access, balancer, header_filter, body_filter, log)
  - Priority-based ordering
  - Example: JWT Auth plugin
- **Configuration Loading**:
  - etcd-based configuration (watch & sync)
  - YAML-based standalone mode
  - Hot reload mechanism
- **Load Balancing Flow**:
  - Server picker creation
  - Algorithm selection (roundrobin, chash, ewma, least_conn, priority)
  - Health check integration
  - Retry logic
- **Service Discovery Integration**: Consul, Kubernetes, Nacos, Eureka, DNS
- **SSL/TLS Handling**: Complete handshake flow, mTLS, upstream TLS
- **Admin API Flow**: CRUD operations, authentication, validation
- **Error Handling**: Plugin errors, upstream errors, configuration errors

**Target Audience**: Developers, Advanced Users, Troubleshooters

---

### [03. Konfigurasi Environment](03-konfigurasi-environment.md)
**Topik**: Configuration Parameters, Environment Setup, Use Case Scenarios

Dokumen ini adalah referensi lengkap untuk konfigurasi:
- **Deployment Modes**:
  - Traditional (single instance)
  - Standalone (Kubernetes/GitOps)
  - Data Plane + Control Plane (distributed)
- **Network & Port Configuration**:
  - HTTP/HTTPS listening
  - Stream (L4) TCP/UDP
  - Admin API & Control API
  - PROXY Protocol
- **etcd Configuration**: Single node, HA cluster, TLS, authentication
- **Nginx Configuration**:
  - Worker processes
  - Limits & timeouts
  - Logging (access & error)
  - Shared memory (lua_shared_dict)
  - Upstream keepalive
- **Plugin Configuration**:
  - Global attributes (prometheus, skywalking, opentelemetry, etc.)
  - Enable/disable plugins
  - Priority configuration
- **SSL/TLS Configuration**:
  - Basic setup
  - HTTP/3 (QUIC)
  - Mutual TLS (mTLS)
  - Upstream TLS
  - Data encryption
- **Service Discovery**:
  - Consul
  - Kubernetes (single & multi-cluster)
  - Nacos
  - Eureka
  - DNS-based
- **Use Case Scenarios** dengan konfigurasi lengkap:
  1. Microservices API Gateway
  2. AI Gateway
  3. Multi-Tenant SaaS Platform
  4. Blue-Green Deployment
  5. gRPC Gateway
  6. WebSocket Proxy
- **Environment Variables**: Docker, Kubernetes deployments

**Target Audience**: DevOps Engineers, System Administrators, Platform Engineers

---

## Cara Menggunakan Dokumentasi

### Untuk Pemula
1. Mulai dengan [01-arsitektur-sistem.md](01-arsitektur-sistem.md) bagian "Gambaran Umum"
2. Lihat C4 Context Diagram untuk memahami interaksi sistem
3. Pelajari [03-konfigurasi-environment.md](03-konfigurasi-environment.md) bagian "Use Case Scenarios" yang relevan
4. Eksperimen dengan konfigurasi dasar

### Untuk Developers
1. Pelajari [01-arsitektur-sistem.md](01-arsitektur-sistem.md) untuk memahami design patterns
2. Baca [02-cara-kerja-code.md](02-cara-kerja-code.md) untuk memahami execution flow
3. Fokus pada "Plugin Execution Flow" jika ingin membuat custom plugin
4. Review "Critical Parts" sebelum membuat changes

### Untuk DevOps/Platform Engineers
1. Fokus pada [03-konfigurasi-environment.md](03-konfigurasi-environment.md)
2. Pilih deployment mode yang sesuai (traditional, standalone, distributed)
3. Konfigurasi monitoring (prometheus, zipkin, skywalking)
4. Setup service discovery (consul, kubernetes, nacos)
5. Review "Critical Parts" di [01-arsitektur-sistem.md](01-arsitektur-sistem.md) untuk production hardening

### Untuk Troubleshooting
1. Cek [02-cara-kerja-code.md](02-cara-kerja-code.md) bagian "Error Handling"
2. Review [01-arsitektur-sistem.md](01-arsitektur-sistem.md) bagian "Critical Parts" yang relevan
3. Periksa konfigurasi di [03-konfigurasi-environment.md](03-konfigurasi-environment.md)
4. Lihat log levels dan shared memory sizing

---

## Quick Reference

### File Konfigurasi Penting
```
/home/user/apisix/conf/
├── config.yaml              # Main configuration
├── config.yaml.example      # Full example
├── apisix.yaml             # Standalone mode config
└── cert/                   # SSL certificates
```

### Port Default
- **9080**: HTTP
- **9443**: HTTPS
- **9180**: Admin API
- **9090**: Control API (metrics, health)
- **9091**: Prometheus metrics (if enabled)

### Komponen Utama (Lokasi Code)
- **Core**: `/home/user/apisix/apisix/core/`
- **Plugins**: `/home/user/apisix/apisix/plugins/`
- **Router**: `/home/user/apisix/apisix/router/`
- **Balancer**: `/home/user/apisix/apisix/balancer/`
- **Admin API**: `/home/user/apisix/apisix/admin/`
- **Discovery**: `/home/user/apisix/apisix/discovery/`

### Useful Commands
```bash
# Start APISIX
./bin/apisix start

# Reload configuration
./bin/apisix reload

# Stop APISIX
./bin/apisix stop

# Check configuration
./bin/apisix test

# View logs
tail -f logs/error.log
tail -f logs/access.log

# Health check
curl http://127.0.0.1:9090/v1/healthcheck

# Metrics
curl http://127.0.0.1:9091/apisix/prometheus/metrics
```

### Admin API Examples
```bash
# List all routes
curl http://127.0.0.1:9180/apisix/admin/routes \
  -H 'X-API-KEY: edd1c9f0985e76a2'

# Create route
curl -X PUT http://127.0.0.1:9180/apisix/admin/routes/1 \
  -H 'X-API-KEY: edd1c9f0985e76a2' \
  -d '{
    "uri": "/api/*",
    "upstream": {
      "type": "roundrobin",
      "nodes": {
        "127.0.0.1:8080": 1
      }
    }
  }'

# Get route schema
curl http://127.0.0.1:9180/apisix/admin/schema/route \
  -H 'X-API-KEY: edd1c9f0985e76a2'
```

---

## Diagram Reference

### Request Flow (Simplified)
```
Client Request
     │
     ▼
┌─────────────┐
│   Router    │ Match route by host + URI
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Plugins   │ Execute in priority order
└──────┬──────┘ (auth → rate limit → transform)
       │
       ▼
┌─────────────┐
│  Balancer   │ Pick upstream server
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Upstream   │ Forward request
└──────┬──────┘
       │
       ▼
Client Response
```

### Plugin Phases
```
rewrite → access → balancer → header_filter → body_filter → log
```

### Configuration Sync (etcd mode)
```
Admin API → etcd → Watch → Worker Events → All APISIX Nodes
```

---

## Kontribusi & Feedback

Jika menemukan error atau ingin menambahkan dokumentasi:
1. Review dokumentasi yang ada
2. Identifikasi gap atau error
3. Update file yang relevan
4. Commit dengan pesan yang jelas

---

## Referensi External

- **Official Docs**: https://apisix.apache.org/docs/
- **GitHub**: https://github.com/apache/apisix
- **Plugin Hub**: https://apisix.apache.org/plugins/
- **API Docs**: https://apisix.apache.org/docs/apisix/admin-api/

---

## Versi Dokumentasi

- **Created**: 2025-11-22
- **APISIX Version**: 3.7.0+
- **Last Updated**: 2025-11-22

---

**Happy Coding! 🚀**
