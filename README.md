# Polyglot Persistence API (Spring Boot + 6 databases)

One Spring Boot service that uses the right database for each job: PostgreSQL for products, MongoDB for receipts and analytics, Redis for caching, Cassandra for time-series sensor data, Neo4j for a social graph with recommendations, and Elasticsearch for full-text search. A "smart product page" and a per-user dashboard combine data from several stores in one response.

Built for the Scalable Software Engineering course at the German University in Cairo (2026).

## Stack
- Java, Spring Boot (Web, Data JPA, MongoDB, Redis, Cassandra, Neo4j, Elasticsearch)
- PostgreSQL, MongoDB, Redis, Cassandra, Neo4j, Elasticsearch + Kibana
- Docker Compose for the whole environment (plus Mongo Express and RedisInsight)

## What each store does
| Store | Used for | Example endpoints |
|---|---|---|
| PostgreSQL (JPA) | Product catalogue | `GET/POST /api/products`, `/api/products/category/{category}` |
| MongoDB | Flexible product docs, purchase receipts, aggregations | `/api/mongo/products`, `/api/mongo/products/analytics/category-avg` |
| Redis | Caching hot reads | used by the product and smart-page services |
| Cassandra | Time-series sensor readings | `/api/sensors/{sensorId}/readings/range`, `/latest` |
| Neo4j | Follow graph, friends-of-friends, recommendations | `/api/graph/persons/{name}/fof`, `/recommendations` |
| Elasticsearch | Full-text product search | `/api/search/products/name` |

Cross-store endpoints: `GET /api/smart/product/{id}`, `GET /55-10412/dashboard/{personName}`, `POST /55-10412/purchases`. Seed everything with `GET /api/seed`.

## Run it
```bash
docker compose up -d      # starts every database
mvn spring-boot:run
curl localhost:8080/api/seed
```

Credentials in `docker-compose.yml` and `application.yml` are local development defaults only.
