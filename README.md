# Item Management API

Simple Spring Boot REST API to manage items.

## Run Locally

1. Install Java 17+
2. Install Maven
3. Run:
   mvn spring-boot:run

Server starts at:
http://localhost:8080

## Endpoints

POST /api/items
GET /api/items/{id}

## Storage

In-memory ArrayList (data resets on restart)
