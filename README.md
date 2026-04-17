# Scalable Taxi Application System Design (Algerian Market)

This case study presents the system design of an original taxi application built for the Algerian market. The goal is to support thousands of drivers and riders daily with a real-time, scalable architecture while accounting for Algeria’s unique constraints such as weak network conditions, cash-based workflows, and infrastructure cost sensitivity.

## Tech Stack

### Mobile

![React Native](https://img.shields.io/badge/Mobile-React%20Native-20232A?style=for-the-badge\&logo=react)

### Backend

![NestJS](https://img.shields.io/badge/Backend-NestJS-E0234E?style=for-the-badge\&logo=nestjs)
![FastAPI](https://img.shields.io/badge/Service-FastAPI-009688?style=for-the-badge\&logo=fastapi)

### Data

![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-316192?style=for-the-badge\&logo=postgresql)
![Redis](https://img.shields.io/badge/Cache-Redis-DC382D?style=for-the-badge\&logo=redis)

### Infrastructure

![OpenStreetMap](https://img.shields.io/badge/Maps-OpenStreetMap-7EBF4B?style=for-the-badge\&logo=openstreetmap)

## System Overview

The platform is designed as a real-time distributed system from day one, but implemented in a controlled and incremental way so it can start simple and evolve cleanly.

The architecture separates responsibilities across several layers:

* **React Native mobile client** for both Android and iOS from a single codebase.
* **NestJS backend** as the main application and event layer, with native WebSocket support.
* **FastAPI service** for compute-heavy and algorithmic tasks such as driver matching.
* **PostgreSQL** as the source of truth for persistent transactional data.
* **Redis** for caching, verification codes, geospatial driver lookup, session-like shared state, and PubSub.
* **OpenStreetMap** for mapping and GPS-related functionality without depending on expensive proprietary APIs.
* **Djezzy VPS infrastructure** to keep latency low for Algerian users and reduce deployment cost.

The system is built feature by feature, with each module following a clear flow from mobile client to backend services to the data layer.

## High-Level Architecture

![Architecture](./architecture/overview.png)

## Core System Flows

### 1. Authentication

Authentication is intentionally lightweight, because every other system flow depends on it.

The mobile app sends a phone number and receives a verification code. The backend handles this in NestJS through a dedicated authentication module, then issues JWT tokens after successful verification.

PostgreSQL stores users and drivers as separate entities, while still sharing common identity logic. Redis stores verification codes with expiration so validation is fast and the database is not overloaded by short-lived authentication data.

This design keeps the login flow secure, simple, and fast.

### 2. Driver Availability & Location Tracking

Driver availability is the backbone of the system.

When a driver goes online, the mobile app starts streaming GPS coordinates every few seconds through a WebSocket connection. NestJS maintains persistent WebSocket connections and forwards the location updates into Redis using geospatial indexing.

Redis acts as the real-time location layer and stores active drivers with latitude and longitude. PostgreSQL is not used for live tracking because high-frequency writes would make it too slow for this use case. Instead, PostgreSQL stores historical ride data and persistent records.

To handle unstable networks, which are common in Algeria, the mobile client dynamically reduces update frequency when connection quality drops. This helps preserve continuity without overwhelming the network.
![Architecture](./architecture/Location_module.png)


### 3. Ride Request & Matching

Ride request and matching must be fast, deterministic, and scalable.

When a user requests a ride, the mobile app sends the origin and destination to the backend. The ride service in NestJS creates a ride record in PostgreSQL with the initial state set to `requested`.

The service then calls the matching engine implemented in FastAPI. That service queries Redis for nearby drivers through geospatial queries and ranks candidates using a scoring function that combines:

* distance,
* driver rating,
* reliability.

The top drivers are notified simultaneously through WebSocket events. The first driver to accept gets assigned, and the ride transitions to `accepted`.

This approach avoids sequential driver selection and minimizes matching latency.

![Architecture](./architecture/Maching.png)


### 4. Real-Time Ride Tracking

Once a driver is assigned, the user and driver subscribe to ride-specific WebSocket channels.

Driver location updates are streamed continuously and broadcast to the rider in real time. NestJS acts as the central event hub, while Redis PubSub distributes events internally across backend instances when the system scales horizontally.

This is important because a distributed deployment must still deliver consistent live updates even when traffic is routed across multiple servers.

### 5. Pricing & Payments

Pricing is calculated entirely in the backend using a deterministic formula based on distance and estimated time. The calculated fare is stored in PostgreSQL as part of the ride record.

Because the Algerian market is primarily cash based, payment is treated as a confirmation step rather than a full transaction-processing workflow. When the ride ends, the driver confirms that payment was received, and the backend marks the ride as `completed`.

This keeps the product simpler while still preserving financial traceability.

### 6. Voice Communication (WebRTC)

For in-app communication between rider and driver, the system uses WebRTC instead of traditional telephony.

NestJS acts as the signaling server and exchanges session descriptions and connection metadata between the peers. Once the connection is established, audio flows directly between user and driver devices.

This reduces server load, lowers latency, improves privacy, and avoids telecom costs.

### 7. Notifications

Critical events such as ride requests, driver arrival, and ride completion are delivered through push notifications.

NestJS integrates with Firebase Cloud Messaging for notification delivery. Redis queues help protect messages during spikes so they are not lost under load. SMS is reserved only as a fallback for critical events such as authentication.

This gives the system multiple delivery paths while keeping the core flow resilient.

## Designing for Real-World Constraints

### Weak Network Conditions

Weak and unstable connectivity is a real deployment constraint in many areas of Algeria.

The system handles this by reducing GPS update frequency when signal quality drops. WebSocket connections are maintained where possible, and the client adapts its transmission behavior to preserve continuity.

The result is a live system that remains usable even when the network is not ideal.

### Cost Constraints

The architecture avoids unnecessary complexity and expensive external dependencies.

OpenStreetMap is used instead of paid mapping APIs, and payment is modeled as a confirmation flow rather than a full payment gateway integration. This reduces operational cost while preserving the core business value.

The overall system is designed to be production-ready without becoming financially heavy to operate.

### Infrastructure Limitations

To keep latency low and infrastructure manageable, the system is deployed on VPS hosting through Djezzy.

This approach is appropriate for an early-stage or regional platform because it provides a practical balance between cost, locality, and performance. The architecture is also designed so it can evolve gradually as traffic increases.

### User Behavior (Cash-based economy)

The system assumes that cash is the dominant payment method.

Instead of forcing online payment as a core dependency, the application records payment as a confirmation state at the end of the ride. This matches user behavior while keeping the data model consistent and auditable.

## Scalability Strategy

The system is designed to scale horizontally from the start.

### Stateless Services

All backend services are stateless, which makes it possible to run multiple instances without complex session affinity.

This simplifies deployment and allows new instances to be added as demand grows.

### Horizontal Scaling

Traffic is distributed across multiple VPS instances through a load balancer.

Because application state is not locked inside a single process, new backend nodes can be added independently.

### Redis as Shared State

Redis acts as a shared layer for:

* caching,
* verification codes,
* real-time driver location,
* PubSub event distribution.

This avoids using PostgreSQL for high-frequency live operations and keeps the system responsive.

### PostgreSQL Read Replicas

PostgreSQL remains the source of truth for durable business data, while read replicas are used to absorb growing read traffic.

Writes stay on the primary node, while replicas help support analytics, history lookup, and general query load.

### Partitioning Strategy

As demand grows, data is partitioned by city.

This reduces contention, improves performance, and makes it easier to isolate workload growth by geographic region.

## Reliability & Fault Handling

Reliability is designed into the system rather than added later.

If a driver disconnects during a ride, the system detects missing location updates and marks the driver as offline. The ride service then triggers reassignment through the matching service.

If a user disconnects, the ride continues. Reconnection logic restores the session once the user comes back online.

Timeouts and retries are handled centrally in the backend to ensure consistent behavior across all flows. This prevents each client from implementing its own recovery logic in an inconsistent way.

## Deployment & Operations

The full system is containerized and deployed on VPS instances provided by Djezzy.

Continuous deployment pipelines push updates with zero downtime. This makes it possible to ship improvements without interrupting live operations.

Operational visibility is provided through centralized logging and metrics. The most important tracked indicators include:

* ride latency,
* matching success rate,
* system health.

Alerts are triggered automatically when thresholds are exceeded so operational issues can be handled quickly.

## Key Engineering Decisions

Several design choices were made explicitly to support real-time behavior, scalability, and regional practicality:

* **Redis for real-time geo queries instead of PostgreSQL**
  Redis is significantly better suited for high-frequency live location updates and fast proximity lookups.

* **FastAPI for matching**
  Matching is isolated as a compute-heavy service so the main backend remains clean and maintainable.

* **WebSockets for real-time communication**
  WebSockets are used for live location streaming, ride updates, and driver notifications because polling would be too slow and inefficient.

* **OpenStreetMap instead of paid mapping APIs**
  This avoids vendor lock-in and reduces cost while still supporting GPS and map-based workflows.

* **PostgreSQL as the durable source of truth**
  Transactional consistency is preserved for users, rides, pricing, and ride history.

* **Redis PubSub for distributed event propagation**
  This keeps multi-instance deployments synchronized without tight coupling.

## System Characteristics

| Property         | Value                          |
| ---------------- | ------------------------------ |
| Architecture     | Distributed, real-time         |
| Scalability      | Horizontal                     |
| Latency Target   | Low latency (< 200ms events)   |
| Data Consistency | Strong (PostgreSQL) + Eventual |
| Real-time Layer  | Redis + WebSockets             |
| Fault Tolerance  | Automatic recovery flows       |

## Future Improvements

The architecture leaves room for future evolution without requiring a redesign.

Potential improvements include:

* smarter matching algorithm,
* dynamic pricing,
* analytics dashboard,
* fraud detection.

These additions would increase business intelligence, improve dispatch quality, and help the platform mature over time.

## Conclusion

This system design delivers a production-oriented taxi platform built for the Algerian market.

It supports real-time driver tracking, fast matching, reliable ride lifecycle management, and communication features while staying practical under weak network conditions, cash-based usage patterns, and infrastructure cost constraints.

The result is a scalable architecture that can support thousands of drivers and riders with consistent performance and clear growth potential.
