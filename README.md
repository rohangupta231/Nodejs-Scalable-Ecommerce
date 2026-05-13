# Scalable E-commerce Backend

A containerized Node.js and TypeScript backend for an e-commerce platform, split into independently deployable microservices. The system uses an API gateway for synchronous HTTP traffic, MongoDB per stateful service, and Kafka for asynchronous post-payment notifications.

This project is based on the Roadmap.sh Scalable E-Commerce Platform challenge:
https://roadmap.sh/projects/scalable-ecommerce-platform/solutions?u=67074b79fb4be684dbd801db

![Architecture overview](https://github.com/user-attachments/assets/b84ad495-8e13-4a37-880e-feddc00c836d)

## Overview

- API requests enter through the API Gateway on `localhost:3000`.
- The gateway proxies requests to internal services and applies JWT and role checks.
- User, product catalog, shopping cart, and order services each use their own MongoDB database.
- Payment processing is handled by Stripe.
- When a payment succeeds, the payment service publishes a Kafka event on the `payment-successful` topic.
- The notification service consumes that event and sends an email through Resend.

## Tech Stack

- Node.js
- TypeScript
- Express
- MongoDB and Mongoose
- Docker and Docker Compose
- Kafka and KafkaJS
- Stripe
- Resend
- Cloudinary
- Zod
- JWT
- http-proxy-middleware

## Service Map

| Service | Internal Port | Publicly Exposed | Responsibility |
| --- | --- | --- | --- |
| API Gateway | 3000 | Yes (`localhost:3000`) | Public entrypoint, request routing, JWT validation, role-based access control |
| User Service | 3001 | No | Registration, login, and user profile access |
| Product Catalog Service | 3002 | No | Categories, products, inventory, and product image uploads |
| Shopping Cart Service | 3003 | No | User cart operations and product lookups |
| Order Service | 3004 | No | Order creation and order history |
| Payment Service | 3005 | No | Stripe checkout sessions, Stripe webhook handling, Kafka event publishing |
| Notification Service | None | No | Kafka consumer that sends payment confirmation emails |

## Exposed Infrastructure Ports

These ports are published by `docker-compose.yml` for local development:

| Port | Container | Purpose |
| --- | --- | --- |
| 3000 | `api-gateway` | Public HTTP entrypoint |
| 9093 | `kafka` | External Kafka listener for local tooling |
| 27017 | `user-mongodb` | User service database |
| 27018 | `product-catalog-mongodb` | Product catalog database |
| 27019 | `shopping-cart-mongodb` | Shopping cart database |
| 27020 | `order-mongodb` | Order service database |

MongoDB data is persisted under the local `volumes/` directory.

## Architecture

### Clean Architecture

The HTTP services are organized around Clean Architecture boundaries:

```text
<service>/
	src/
		application/
		domain/
		infrastructure/
		presentation/
```

This keeps business rules isolated from framework-specific code and makes each service easier to evolve independently.

![Clean architecture](https://github.com/user-attachments/assets/c0d7b7df-573b-46ea-9be6-3c7f746c06e1)

### Request and Event Flow

- Client requests go to the API Gateway.
- The gateway forwards traffic to internal HTTP services over the private Docker network.
- Stripe webhook events are forwarded to the payment service.
- The payment service publishes a `payment-successful` Kafka event.
- The notification service consumes that event and sends an email through Resend.

![Event-driven architecture](https://github.com/user-attachments/assets/8e1d3992-00cf-473f-ab8c-8bbb4c72eec6)

## Configuration

The repository does not include ready-to-run environment files. Instead, it provides one `.env.template` in the project root and one `.env.template` in each service.

Each service template contains example values for two modes:

- `.env` for Docker Compose containers
- `.env.dev` for local `npm run dev` execution

Create the files you need from the matching block in each template instead of copying the whole template verbatim.

### Required Secrets and Settings

| Location | Required Values |
| --- | --- |
| Root `.env` | `STRIPE_SECRET_KEY` |
| `api-gateway/.env` or `.env.dev` | `PORT`, service URLs, `JWT_SECRET` |
| `user-service/.env` or `.env.dev` | `PORT`, `MONGO_URI`, `JWT_SECRET` |
| `product-catalog-service/.env` or `.env.dev` | `PORT`, `MONGO_URI`, `CLOUDINARY_FOLDER`, `CLOUD_NAME`, `API_KEY`, `API_SECRET` |
| `shopping-cart-service/.env` or `.env.dev` | `PORT`, `MONGO_URI`, `PRODUCTS_API_URL` |
| `order-service/.env` or `.env.dev` | `PORT`, `MONGO_URI`, `PRODUCTS_API_URL` |
| `payment-service/.env` or `.env.dev` | `PORT`, `ORDER_API_URL`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_CURRENCY`, `KAFKA_BROKERS`, `KAFKA_CLIENT_ID` |
| `payment-service/.env.dev` only | `STRIPE_SECRET_KEY` |
| `notification-service/.env` or `.env.dev` | `RESEND_API_KEY`, `KAFKA_BROKERS`, `KAFKA_CLIENT_ID`, `KAFKA_GROUP_ID` |

## Running with Docker Compose

1. Create the root `.env` from `.env.template` and set `STRIPE_SECRET_KEY`.
2. In each service folder, create a `.env` file using the `.env` block from that service's `.env.template`.
3. Fill in all external secrets for Stripe, Resend, Cloudinary, and JWT.
4. Start the stack:

```bash
docker compose up --build
```

After startup:

- API Gateway is available at `http://localhost:3000`
- Internal HTTP services are reachable only inside the Docker network
- Kafka is available on `localhost:9093` for local clients
- MongoDB instances are available on `localhost:27017` through `localhost:27020`

### Stripe Webhook Notes

The compose stack includes a `stripe-cli` container that forwards Stripe events to:

```text
http://host.docker.internal:3000/webhook
```

If `host.docker.internal` is not available in your Linux Docker setup, run Stripe CLI on the host instead and forward events to `http://localhost:3000/webhook`, or add an appropriate host gateway mapping to the compose service.

## Running Services Locally

If you want to run the services outside Docker but keep Kafka and MongoDB in containers:

1. Install dependencies in each service directory.

```bash
for service in api-gateway user-service product-catalog-service shopping-cart-service order-service payment-service notification-service; do
	(cd "$service" && npm install)
done
```

2. Create `.env.dev` files from the `.env.dev` sections in each service template.
3. Start only the infrastructure dependencies:

```bash
docker compose up user-mongodb product-catalog-mongodb shopping-cart-mongodb order-mongodb zooper kafka
```

4. Run each service in its own terminal with `npm run dev`.

Useful examples:

```bash
cd api-gateway && npm run dev
cd user-service && npm run dev
cd product-catalog-service && npm run dev
cd shopping-cart-service && npm run dev
cd order-service && npm run dev
cd payment-service && npm run dev
cd notification-service && npm run dev
```

To seed product data during local development:

```bash
cd product-catalog-service && npm run seed
```

## API Gateway Routes

The API Gateway proxies public routes to internal service routes and applies auth rules before forwarding.

| Public Route | Proxied Target | Access |
| --- | --- | --- |
| `POST /auth/register` | `user-service /api/auth/register` | Public |
| `POST /auth/login` | `user-service /api/auth/login` | Public |
| `/user` | `user-service /api/user/:userId` | JWT required |
| `/category` | `product-catalog-service /api/category` | `GET` is public, non-`GET` requires admin |
| `/product` | `product-catalog-service /api/product` | `GET` is public, non-`GET` requires admin |
| `/cart` | `shopping-cart-service /api/cart/:userId` | JWT required |
| `/order` | `order-service /api/order/:userId` | JWT required |
| `/order/:orderId` | `order-service /api/order/:userId/:orderId` | JWT required |
| `/payment` | `payment-service /api/payment/:userId` | JWT required |
| `POST /webhook` | `payment-service /api/payment/webhook` | Stripe webhook |

For `/user`, `/cart`, `/order`, and `/payment`, the gateway derives the user id from the authenticated JWT and injects it into the proxied internal route.

## Available Scripts

Most services expose the same scripts:

- `npm run dev` starts the service with Nodemon and `.env.dev`
- `npm run build` compiles TypeScript into `dist/`
- `npm run start` builds and runs the compiled output

Additional script:

- `product-catalog-service`: `npm run seed`

The `test` script is currently a placeholder in each package.

## CI/CD

The repository includes a GitHub Actions workflow at `.github/workflows/build-and-push.yml` that builds and pushes Docker images for the following services when changes land on `main`:

- `api-gateway`
- `user-service`
- `product-catalog-service`
- `shopping-cart-service`
- `order-service`
- `payment-service`
- `notification-service`

## Production Hardening Ideas

- Add automated tests for service contracts, use cases, and gateway routing
- Add health checks and readiness checks for each container
- Centralize logs and metrics with Prometheus, Grafana, or CloudWatch
- Move secrets to a managed secret store
- Deploy on ECS, Fargate, or EKS with managed Kafka such as Amazon MSK
