# EventHub Platform Infrastructure (`platform`)

The `platform/` directory contains the foundational infrastructure components for the **EventHub - Event & Ticketing Platform**. These components provide centralized configuration management via Git, dynamic service discovery across GCP Managed Instance Groups (MIGs), and unified API routing.

---

## 👨‍🎓 Student & Project Metadata

| Requirement | Details |
|---|---|
| **Student Name** | Hansana Sandamini |
| **Student Number / ID** | `241722055` |
| **Slack Handle** | `@Hansana_Sandamini` |
| **GCP Project ID** | `eventhub-project-506715` |
| **Module** | ITS 2130 - Enterprise Cloud Architecture (ECA) |

---

## 🏛️ Infrastructure Architecture

```
+-----------------------------------------------------------------------+
|                       GCP External Load Balancer                      |
|                       http://35.200.169.73:7000                       |
+-----------------------------------+-----------------------------------+
                                    |
                                    v
+-----------------------------------------------------------------------+
|                            API Gateway                                |
|                           (Port: 7000)                                |
+-----------------------------------+-----------------------------------+
                                    | Routing & Discovery
                                    v
                        +-----------------------+
                        |   Service Registry    |
                        |       (Eureka)        |
                        |     (Port: 9001)      |
                        +-----------+-----------+
                                    ^ Dynamic Registration
                                    |
                    +---------------+---------------+
                    |     Central Config Server     |
                    |          (Port: 9000)         |
                    +---------------+---------------+
                                    | Remote Git Sync
                                    v
                    +-------------------------------+
                    | EventHub-Configurations Repo  |
                    | (GitHub Remote Configuration) |
                    +-------------------------------+
```

---

## 📦 Infrastructure Modules

| Component | Directory | Port | Description |
|---|---|---|---|
| **Config-Server** | `./config-server` | `9000` | Centralized configuration server fetching externalized configurations from Git |
| **Service-Registry** | `./service-registry` | `9001` | Netflix Eureka server for dynamic service discovery across GCP MIG nodes |
| **Api-Gateway** | `./api-gateway` | `7000` | Reactive Spring Cloud Gateway providing entry-point routing and load balancing |

---

## 🛠️ Technology Stack & External Services

- **Java**: 25
- **Spring Boot**: 4.1.0
- **Spring Cloud**: 2025.1.2
- **Spring Cloud Config Server**: Remote Git Backend ([`EventHub-Configurations`](https://github.com/Hansana-Sandamini/EventHub-Configurations.git))
- **Spring Cloud Netflix Eureka Server**: Dynamic service discovery
- **Spring Cloud Gateway (WebFlux)**: Reactive API gateway & routing
- **PM2**: Process management & automatic process restart on GCP Compute Engine VM instances (`ecosystem.config.js`)

---

## 🚀 Production Deployment & PM2 Process Management

On GCP Compute Engine VM instances, non-containerized platform infrastructure components are managed using **PM2** to guarantee process reliability and auto-restart capability:

```javascript
// ecosystem.config.js
module.exports = {
    apps : [
        {
            name   : "config-server",
            script : "java -jar ./config-server/target/config-server-0.0.1-SNAPSHOT.jar",
            log_file: "./logs/config-server.log"
        },
        {
            name   : "service-registry",
            script : "java -jar ./service-registry/target/Service-Registry-1.0.0.jar",
            log_file: "./logs/service-registry.log"
        },
        {
            name   : "api-gateway",
            script : "java -jar ./api-gateway/target/api-gateway-0.0.1-SNAPSHOT.jar",
            log_file: "./logs/api-gateway.log"
        }
    ]
}
```

### PM2 Commands:
```bash
# Start all platform services using PM2 configuration
pm2 start ecosystem.config.js

# Check live process status
pm2 status

# Save current PM2 process list for system reboot auto-start
pm2 save
pm2 startup
```

---

## 🌐 Infrastructure Health & Diagnostic Endpoints

- **Production API Gateway Base URL**: `http://35.200.169.73:7000`
- **Eureka Service Dashboard**: `http://35.200.169.73:9001` (GCP) / `http://localhost:9001` (Local)
- **Config Server Status**: `http://35.200.169.73:9000/application/default`
- **API Gateway Routes**: `http://35.200.169.73:7000/actuator/gateway/routes`
