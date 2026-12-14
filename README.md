unzip ~/Downloads/consumer.zip
unzip ~/Downloads/producer.zip
ls producer consumer
toring dashboard.

**Stack:** Java 21, Spring Boot, Apache Kafka, PostgreSQL, Redis, React (TypeScript), Docker

## Architecture

Producer -> Kafka -> Consumer -> PostgreSQL / Redis -> WebSocket -> React dashboard

## Running locally

    docker compose up -d

## Status

- [ ] Infrastructure (Kafka, Postgres, Redis)
- [ ] Producer service
- [ ] Consumer service
- [ ] Idempotency and dead-letter queue
- [ ] Metrics and Redis caching
- [ ] Live dashboard
- [ ] Load generator
