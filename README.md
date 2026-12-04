# Jutjubić — video sharing platform

YouTube-style web application built for the *Internet Software Architectures* (ISA) course at the Faculty of Technical Sciences, Novi Sad (2025/26).

## Features

- Registration with email account activation, login with JWT, protection against repeated failed logins
- Video upload (up to 200 MB) and streaming, thumbnails with caching
- Comments and likes, view counting that is safe under concurrent access
- Location-based discovery of nearby videos with a configurable radius
- Token-bucket rate limiter
- Trending videos: scheduled popularity calculation and a nightly ETL pipeline
- Monitoring with Spring Boot Actuator, Prometheus and Grafana
- Unit, integration, concurrency and load tests, with JaCoCo coverage

## Tech stack

| Layer | Technologies |
|---|---|
| Backend | Java 17, Spring Boot 3, Spring Security, Spring Data JPA, JJWT, Spring Mail |
| Frontend | Angular |
| Database | PostgreSQL (H2 for tests) |
| Monitoring | Actuator, Micrometer, Prometheus, Grafana |
| Testing | JUnit, Spring Boot Test, JaCoCo |

## Running locally

**Requirements:** Java 17, Node.js and npm, PostgreSQL

1. Create a PostgreSQL database named `isa-database`.
2. In `backend/src/main/resources/application.properties`, set your database credentials and SMTP settings (used for account activation emails).
3. Start the backend:
   ```bash
   cd backend
   ./mvnw spring-boot:run
   ```
   The API runs on `http://localhost:8080`.
4. Start the frontend:
   ```bash
   cd frontend
   npm install
   npm start
   ```
   The app runs on `http://localhost:4200`.
5. Optional monitoring: run Prometheus with the `prometheus.yml` from the repository root. It scrapes `http://localhost:8080/actuator/prometheus`.

## Running tests

```bash
cd backend
./mvnw test
```

## Authors

- Igor Glišović ([@sogli32](https://github.com/sogli32))
- Aleksa Doroslovac
