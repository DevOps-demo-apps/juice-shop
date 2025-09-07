# Juice Shop Microservices Architecture

This folder contains the microservices-based refactor of the OWASP Juice Shop application. Each service is independent, responsible for a specific domain, and communicates via REST APIs. This approach improves scalability, maintainability, and enables independent deployment of components.

---

## Microservices Overview

- **api-gateway**: Routes requests to the appropriate service.
- **auth-service**: Handles authentication and authorization.
- **product-service**: Manages product catalog and product-related operations.
- **order-service**: Handles order placement and management.
- **user-service**: Manages user profiles and user-related operations.

---

## Directory Structure

```
microservices/
├── api-gateway/
│   ├── index.js
│   ├── Dockerfile
│   └── README.md
├── auth-service/
│   ├── index.js
│   ├── Dockerfile
│   └── README.md
├── product-service/
│   ├── index.js
│   ├── Dockerfile
│   └── README.md
├── order-service/
│   ├── index.js
│   ├── Dockerfile
│   └── README.md
├── user-service/
│   ├── index.js
│   ├── Dockerfile
│   └── README.md
└── docker-compose.yml
```

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/DevOps-demo-apps/juice-shop.git

cd juice-shop
git checkout microservices
```

### 2. Build and Start All Services

```bash
docker-compose up --build
```

- The API Gateway will be available at `http://localhost:3000`
- Each service runs on its own port (see `docker-compose.yml`)

### 3. Service Endpoints

| Service         | Port   | Example Endpoint      |
|-----------------|--------|----------------------|
| api-gateway     | 3000   | `/products`, `/users`, `/orders`, `/login` |
| product-service | 3001   | `/products`          |
| auth-service    | 3002   | `/login`             |
| order-service   | 3003   | `/orders`            |
| user-service    | 3004   | `/users`             |

---

## Development

- Each service is a standalone Node.js Express app.
- To run a service locally:
  ```bash
  cd microservices/<service-name>
  npm install
  node index.js
  ```
- Update each service’s `index.js` to expand with actual Juice Shop logic.

---

## Expanding Each Service

- Move relevant routes, controllers, and models from the monolithic Juice Shop codebase into the appropriate microservice.
- Connect each service to its own database (e.g., SQLite, PostgreSQL).
- Update the API Gateway to route requests to all services.
- Refactor the frontend to call the API Gateway.

---

## Testing

- Add unit and integration tests for each service.
- Use tools like Jest, Mocha, or Supertest.

---

## Contribution

1. Fork the repository and create your feature branch (`git checkout -b feature/my-feature`)
2. Commit your changes (`git commit -am 'Add new feature'`)
3. Push to the branch (`git push origin feature/my-feature`)
4. Open a Pull Request

---

## License

This project is licensed under the MIT License.

---

## References

- [OWASP Juice Shop](https://owasp-juice.shop)
- [Microservices Architecture](https://martinfowler.com/microservices/)
- [Node.js](https://nodejs.org/)
-
