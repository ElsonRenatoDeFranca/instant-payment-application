# Instant Payment System

## Overview

This project is a modular, microservices-based Instant Payment System implemented in Java (Spring Boot), following hexagonal (clean) architecture principles. It supports instant payment transactions, user and account management, Pix key operations, and fraud detection.

## Microservices

- **user-service**: Manages users (creation, retrieval, etc.)
- **account-service**: Manages accounts (creation, balance, etc.)
- **pix-service**: Handles Pix key registration, listing, and instant payment transactions
- **fraud-detection-service**: Detects and flags potentially fraudulent transactions
- **common-lib**: Shared DTOs and utility classes

## Prerequisites

- JDK 21 (or compatible)
- Maven 3.8.0+
- Docker & Docker Compose

## Running the System

### 1. Build All Modules

```bash
mvn clean install
```

### 2. Start All Services (Recommended: Docker Compose)

```bash
docker-compose up --build
```

Or, to run a service locally:

```bash
cd user-service && mvn spring-boot:run
# Repeat for account-service, pix-service, fraud-detection-service
```

## API Endpoints

| Service                  | Example Endpoint                        | Description                       |
|-------------------------|-----------------------------------------|-----------------------------------|
| user-service            | `GET /users/{id}`                       | Get user by ID                    |
| account-service         | `GET /accounts/{id}`                    | Get account by ID                 |
| pix-service             | `GET /pix-keys/user/{userId}`           | List Pix keys for a user          |
| fraud-detection-service | `GET /fraud/check/{transactionId}`      | Check if a transaction is fraud   |

All services run on different ports (see `docker-compose.yml` or each service's `application.yml`).

## Testing with Postman

A ready-to-use Postman collection is provided:
- **Instant-Payment-System.postman_collection.json**

### Import & Test
1. Open Postman
2. Import the collection file
3. Use the provided requests to test each microservice (adjust ports/IDs as needed)

## Project Structure

```
instant-payment-system/
├── account-service/
├── user-service/
├── pix-service/
├── fraud-detection-service/
├── common-lib/
├── docker-compose.yml
├── Instant-Payment-System.postman_collection.json
└── readme.md
```

## Development Notes
- All DTOs are in `common-lib` and shared across services
- Each service follows hexagonal architecture: `domain`, `application`, `infrastructure`, `interfaceadapter`
- Use Lombok for boilerplate reduction (getters/setters, constructors)
- Use constructor injection for all Spring beans

## Troubleshooting
- Ensure all services are running and ports are not in use
- If you change DTOs, rebuild all modules
- For Docker issues, try `docker-compose down -v` and then `docker-compose up --build`

