# 🛍️ eShopping Microservices

![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-18-DD0031?logo=angular&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?logo=rabbitmq&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244c5a?logo=grpc&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)

**An e-commerce platform split into independently deployable services, each owning its data and choosing the store that fits it.** Services talk synchronously over gRPC where a call must answer now, and asynchronously over RabbitMQ where a business event can be processed later.

## 🧭 Architecture

```mermaid
flowchart LR
    client["Angular 18 client"]

    subgraph services["Services (.NET 8, Clean Architecture)"]
        catalog["Catalog API"]
        basket["Basket API"]
        discount["Discount API<br/>(gRPC)"]
        ordering["Ordering API"]
    end

    catalogdb[("MongoDB")]
    basketdb[("Redis")]
    discountdb[("PostgreSQL")]
    orderdb[("SQL Server")]
    bus{{"RabbitMQ<br/>(MassTransit)"}}
    elk["Elasticsearch + Kibana"]

    client --> catalog
    client --> basket
    client --> ordering

    catalog --> catalogdb
    basket --> basketdb
    discount --> discountdb
    ordering --> orderdb

    basket -- "gRPC: get discount" --> discount
    basket -- "BasketCheckoutEvent" --> bus
    bus -- "consume" --> ordering

    services -. "Serilog" .-> elk
```

| Service | Responsibility | Data store | Why that store |
|---|---|---|---|
| **Catalog** | Products, brands and types; filtering and paging | MongoDB | Read-heavy, document-shaped product data |
| **Basket** | Shopping cart and checkout | Redis | Short-lived, key-value state with fast access |
| **Discount** | Coupons, exposed only over gRPC | PostgreSQL (Dapper) | Small relational dataset, low-latency internal calls |
| **Ordering** | Orders created from checkout events | SQL Server (EF Core) | Transactional data with a relational model |

## 🔑 Design Decisions

- **Database per service**: no service reads another service's store. Each persistence technology is chosen for its access pattern, not by default.
- **Sync vs async on purpose**: Basket calls Discount over **gRPC** because it needs the price before answering; checkout is published as a **`BasketCheckoutEvent`** so Ordering can be down without blocking the customer.
- **Clean Architecture inside each service**: `Core` (entities, repository contracts) → `Application` (CQRS commands/queries with MediatR, validation, mapping) → `Infrastructure` (data access) → `API` (controllers, composition).
- **Versioning without breaking consumers**: Basket exposes a `V2` checkout endpoint and a `BasketCheckoutEventV2`, consumed side by side with V1 in Ordering.
- **Resilience and operability**: Polly retries the Ordering database migration until SQL Server is ready, and every service writes structured logs (Serilog) to Elasticsearch, explored in Kibana.

## 🛠️ Stack

**Backend:** .NET 8 · ASP.NET Core · MediatR · FluentValidation · AutoMapper · gRPC · MassTransit · EF Core · Dapper · MongoDB.Driver · StackExchange.Redis · Polly · Asp.Versioning · Swagger

**Data & messaging:** MongoDB · Redis · PostgreSQL · SQL Server · RabbitMQ

**Observability:** Serilog · Elasticsearch · Kibana

**Frontend:** Angular 18 · Bootstrap 5 · ngx-bootstrap · OIDC client (account module)

**Delivery:** Docker Compose · Kubernetes manifests (Catalog) · Portainer · pgAdmin

## 📁 Repository Layout

```text
Services/
├── Catalog/    Catalog.API · Catalog.Application · Catalog.Core · Catalog.Infrastructure
├── Basket/     Basket.API · Basket.Application · Basket.Core · Basket.Infrastructure
├── Discount/   Discount.API · Discount.Application · Discount.Core · Discount.Infrastructure
└── Ordering/   Ordering.API · Ordering.Application · Ordering.Core · Ordering.Infrastructure
Infrastructure/
├── EventBus.Messages   # Integration events shared by publisher and consumer
└── Common.Logging      # Serilog configuration shared by all services
Deployments/k8s/        # Kubernetes manifests (Catalog API + MongoDB)
client/                 # Angular storefront
```

## 🚀 Getting Started

### Prerequisites

- Docker and Docker Compose
- .NET 8 SDK and Node.js (only to run services or the client outside containers)

### Run the backend

```bash
git clone https://github.com/mbarretot/eshopping
cd eshopping
docker compose up -d --build
```

| Component | URL |
|---|---|
| Catalog API | http://localhost:8000/swagger |
| Basket API | http://localhost:8001/swagger |
| Discount API (gRPC) | http://localhost:8002 |
| Ordering API | http://localhost:8003/swagger |
| RabbitMQ management | http://localhost:15672 |
| Kibana | http://localhost:5601 |
| pgAdmin | http://localhost:5050 |
| Portainer | http://localhost:9090 |

The credentials in `docker-compose.override.yml` are local development defaults only.

### Run the client

```bash
cd client
npm install
npm start   # http://localhost:4200
```

The client's account module is wired for OIDC against an API gateway (`:9000`) and an identity provider (`:9009`) that are not part of this repository yet.

## 🗺️ Roadmap

- [x] Catalog, Basket, Discount and Ordering services
- [x] gRPC between Basket and Discount
- [x] Event-driven checkout with RabbitMQ and versioned events
- [x] Centralized logging with Elasticsearch and Kibana
- [ ] API gateway and identity provider in the repository
- [ ] Kubernetes manifests for every service

## 📄 License

MIT. See [LICENSE](LICENSE).
