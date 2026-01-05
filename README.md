# E-Commerce Microservices Application

A full-stack e-commerce demonstration project built with Spring Boot microservices and Angular, secured by Keycloak.

## 📸 Demo Screenshots

<!-- Place your screenshots in the 'screenshots' folder and uncomment the lines below -->

![Image](https://github.com/user-attachments/assets/0bcbe4cc-702f-4cd6-a8db-ff69cef2d9fd)

![Image](https://github.com/user-attachments/assets/d85a45ef-0b68-423f-8a4a-a54b4261e5ba)

![Image](https://github.com/user-attachments/assets/f771ffa9-661c-413b-a45d-5ba85746c91b)

![Image](https://github.com/user-attachments/assets/f202869d-24dc-45ce-b9d5-8611b47b2c78)

---

## 🏗 Architecture

The system is built on a Microservices architecture:

| Component | Technology | Port | Description |
|-----------|------------|------|-------------|
| **Frontend** | Angular 15+ | `4200` | User Interface for customers and admins. |
| **Inventory Service** | Spring Boot 3/4 | `8087` | Manages products database (H2). |
| **Order Service** | Spring Boot 3/4 | `8088` | Manages orders. Uses OpenFeign to communicate with Inventory. |
| **Keycloak** | Docker | `8080` | IAM provider for authentication (OIDC/OAuth2). |

## 🛠 Prerequisites

- **Java JDK 21**
- **Node.js & npm** (Angular CLI)
- **Docker & Docker Compose**
- **Maven**

## 🚀 Getting Started

### 1. Start Keycloak (IAM)

Start the Keycloak container using Docker Compose at the root of the project:

```bash
docker compose up -d
```

- **URL**: `http://localhost:8080`
- **Admin Console**: `http://localhost:8080/admin`
- **Credentials**: `admin` / `admin`
- **Realm**: Ensure realm `emsi` is imported or created with clients:
    - `emsi-client-ang` (Public client for Angular)
    - `inventory-service` / `order-service` (Bearer-only/Confidential if needed)

### 2. Start Backend Services

**Inventory Service:**
```bash
cd inventory-service
mvn spring-boot:run
```

**Order Service:**
```bash
cd order-service
mvn spring-boot:run
```

### 3. Start Frontend Application

```bash
cd ecom-app-angular
npm install
ng serve
```

Access the application at: `http://localhost:4200`

## 🔐 Security Configuration

- The frontend uses `keycloak-angular` for OIDC authentication.
- Backend services act as **Resource Servers** validating JWT tokens via Keycloak.
- **Microservice Communication**: `Order-Service` calls `Inventory-Service` using a Feign Client. Ensure the token is propagated or the client handles authentication (if secured).

## 🗂 Project Structure

```
├── compose.yml           # Docker Compose for Keycloak
├── ecom-app-angular/     # Frontend Application
├── inventory-service/    # Product Management Microservice
└── order-service/        # Order Management & Orchestration Microservice
```

