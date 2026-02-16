Welcome to the CS4135_Facility_Booking_System wiki!

# 1. Project Overview
University facility (e.g., lecture rooms, lab rooms, sport areas) is usually in high demand and difficult to coordinate. This project provides a facility booking system that allows authenticated students and stuff to reserve facilities, while administrators can review and approve booking requests. The system aims to provide controlled access, prevent scheduling conflicts, support facility management, and offer user-friendly functionalities.

# 2. System Architecture
Frontend: 
 - Uses React
 - Communicates with the backend via HTTP requests

Backend: 
 - Uses microservices architecture with Spring Boot
 - Services are accessed through an API Gateway
 - Services communicate via REST and message broker

# 3. Project Structure
### Backend Repository Structure

```
CS4135_Facility_Booking_Backend-main/
│
├── user-service/
├── facility-service/
├── booking-service/
├── approval-service/
├── notification-service/
├── nlp-service/
├── api-gateway/
│
├── docs/
│   ├── api-specs/
│   ├── architecture/
│   ├── requirements/
│   └── uml-diagrams/
│
├── README.md
└── .gitignore
```

**Service Directories**

Each service directory represents an independent Spring Boot microservice responsible for a specific domain:

- `user-service` — authentication, roles, identity
- `facility-service` — facility data and availability
- `booking-service` — booking lifecycle logic
- `approval-service` — approval workflow
- `notification-service` — event notifications
- `nlp-service` — natural language booking parsing
- `api-gateway` — routing + authentication enforcement

**Documentation Folder**

The `docs/` directory stores shared system documentation:

- `api-specs` — endpoint definitions
- `architecture` — system diagrams
- `requirements` — technical specs
- `uml-diagrams` — UML models


### Frontend Repository Structure

```
CS4135_Facility_Booking_Frontend-main/
│
├── user-service/src/
├── facility-service/src/
├── booking-service/src/
├── approval-service/src/
├── notification-service/src/
├── nlp-service/app/
├── api-gateway/src/
│
├── docs/
│   ├── api-specs/
│   ├── architecture/
│   └── requirements/
│
├── README.md
└── .gitignore
```

**Frontend Modules**

The frontend is organised into service-based modules mirroring backend domains. This ensures consistency between frontend integration layers and backend microservices.

Each module handles UI + API communication for its domain service.


### Structural Design Principle
The repositories follow a **domain-aligned modular structure**. Each service is isolated into its own directory to:

- reduce coupling between components  
- allow parallel development  
- simplify testing and deployment  
- improve maintainability  

This structure mirrors real-world distributed system repository organisation used in industry microservice architectures.

# 5. API endpoints
Each microservice exposes REST endpoints documented using OpenAPI/Swagger.

### Core Services

**Booking Service**
- POST `/bookings`
- PUT `/bookings/{id}`
- DELETE `/bookings/{id}`
- GET `/bookings/{id}`

**Facility Service**
- GET `/facilities`
- POST `/facilities`
- PUT `/facilities/{id}`
- DELETE `/facilities/{id}`

**Approval Service**
- GET `/approvals/pending`
- POST `/approvals/{bookingId}/approve`
- POST `/approvals/{bookingId}/reject`

**Notification Service**
- GET `/notifications?userId=` — retrieve user notifications  
- PATCH `/notifications/{id}/read` — mark notification as read  

### Logging / Observability Standards

All services must follow a shared logging specification:

- Logs must be structured JSON format  
- Must include `timestamp`, `service`, `level`, `traceId`, and `message`  
- Correlation IDs must propagate across services  
- Security events must be logged (authentication failures, approvals, booking state changes)  
- Logs must never contain sensitive data such as passwords or tokens  

# 6. Decisions log