# EventHub Platform Infrastructure (`platform`)

The `platform/` directory contains the foundational infrastructure components for the **EventHub - Event & Ticketing Platform**. These components provide centralized configuration management, dynamic service discovery, and unified API routing across all microservices.

## Architecture Overview

```
+-----------------------------------------------------------------------+
|                             API Gateway                               |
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
                    |  Central Config Server        |
                    |       (Port: 9000)            |
                    +-------------------------------+
```

## Infrastructure Modules

| Component | Directory | Port | Description |
|---|---|---|---|
| **Config-Server** | `./config-server` | `9000` | Centralized configuration server serving native YAML configurations to all services |
| **Service-Registry** | `./service-registry` | `9001` | Netflix Eureka server for dynamic microservice discovery and instance tracking |
| **Api-Gateway** | `./api-gateway` | `7000` | Spring Cloud Gateway providing single entry-point routing, CORS management, and load balancing |

## Technology Stack

- **Java**: 25
- **Spring Boot**: 4.1.0
- **Spring Cloud**: 2025.1.2
- **Spring Cloud Config Server**: Native filesystem backend
- **Spring Cloud Netflix Eureka Server**: Dynamic service discovery
- **Spring Cloud Gateway (WebFlux)**: Reactive API gateway & routing

## Infrastructure Startup Sequence

Infrastructure services **must** be launched in the strict order below before starting any domain microservices:

1. **Config-Server** (`9000`): Serves configurations to all downstream services.
   ```bash
   cd platform/config-server && ./mvnw spring-boot:run
   ```
2. **Service-Registry** (`9001`): Registers platform and microservice instances.
   ```bash
   cd platform/service-registry && ./mvnw spring-boot:run
   ```
3. **Api-Gateway** (`7000`): Listens for external requests and routes to discovered services.
   ```bash
   cd platform/api-gateway && ./mvnw spring-boot:run
   ```

## Infrastructure Health Check URLs

- **Config Server Status**: `http://localhost:9000/application/default`
- **Eureka Service Dashboard**: `http://localhost:9001`
- **API Gateway Routes**: `http://localhost:7000/actuator/gateway/routes`
