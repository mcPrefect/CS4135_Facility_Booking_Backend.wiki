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

### ADR-001: Microservices Domain Boundaries (Feb 10, 2026)
**Decision**: Six backend services - User, Facility, Booking, Approval, Notification, NLP  
**Rationale**: Clear bounded contexts, enables parallel development, one service per team member  
**Team decision**

### ADR-002: JWT Authentication (Feb 10, 2026)
**Decision**: JWT tokens stored in HTTPOnly cookies  
**Rationale**: Industry-standard, stateless architecture, prevents XSS attacks  
**Team decision**

### ADR-003: Two-Repository Architecture (Feb 11, 2026)
**Decision**: Separate backend and frontend repositories  
**Rationale**: Independent deployment cycles, clear separation of concerns, aligns with TA recommendation  
**Team decision**

### ADR-004: Event-Driven Communication (Feb 11, 2026)
**Decision**: RabbitMQ message broker for async events  
**Rationale**: Decouples services, reliable notification delivery, supports event sourcing  
**Key events**: BookingRequested, BookingApproved, BookingRejected, BookingCancelled  
**Team decision**

### ADR-005: NLP Service Technology Stack (Feb 12, 2026)
**Decision**: FastAPI (Python) + OpenAI GPT API  
**Rationale**: Optimised for NLP workloads, demonstrates independent learning, 
**Team decision**

### ADR-006: Responsible Split Adjustment (Mar 27, 2026)
**Decision**: The team decided to revert to the orginal reponsibility split, where one team member is responsible for the frontend and API integration with backend and other team members focus in backend microservices.

**Rationale**: The revised plan (each member handling both a microservice and its corresponding frontend) was reconsidered due to potential issues with frontend consistency and Booking & Approval integration.
A single dedicated frontend owner provides better UI consistency, clearer ownership, and reduces integration risks across services.
Additionally, the change was made before implementation began, minimizing disruption.

**Team decision**
