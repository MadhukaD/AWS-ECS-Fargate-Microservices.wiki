## Why an Application Load Balancer Is Used

An Application Load Balancer (ALB) operates at Layer 7 (HTTP/HTTPS) of the OSI model.

This makes it ideal for microservices architectures, where routing decisions are based on:

- URL paths
- HTTP headers
- Hostnames

In this project, the ALB acts as the single, public entry point to the system.

## Benefits of Using ALB

- Supports path-based routing
- Integrates natively with ECS
- Performs health checks
- Enables zero-downtime deployments
- Keeps backend services private

## Internet-Facing ALB

The ALB is deployed in public subnets and configured as internet-facing.

## Why Public Subnets?

- ALB must receive traffic from the internet
- Requires a route to the Internet Gateway
- Needs public IPs provided by AWS automatically

## Why ECS Tasks Are Not Public

ECS tasks:

- Run in private subnets
- Do not have public IP addresses
- Cannot be accessed directly

This ensures strong network isolation and minimizes attack vectors.

## Target Groups — How Traffic Reaches Containers

A Target Group defines where the ALB sends traffic.

In this architecture:

- Each microservice has its own target group
- ECS tasks dynamically register with the target group

## Target Group Configuration
| Service          | Port | Protocol | Health Check |
|------------------|------|----------|--------------|
| user-service     | 3001 | HTTP     | /health      |
| product-service  | 3002 | HTTP     | /health      |

## Why Separate Target Groups?

- Independent scaling
- Independent health checks
- Independent deployments
- Fault isolation

If one service fails, the other remains unaffected.

## Health Checks — Ensuring Reliability

Health checks are critical in production systems.

### How Health Checks Work

- ALB sends periodic HTTP requests to /health
- If a container fails multiple checks:
> - It is marked unhealthy
> - Traffic is stopped
> - ECS replaces the task automatically

### Why /health Endpoint?

- Lightweight
- Fast response
- No dependency on business logic

This ensures only healthy containers receive traffic.

## Listener and Rules — Path-Based Routing
### ALB Listener

- Listens on port 80 (HTTP)
- Receives all incoming traffic

### Listener Rules

Routing is based on request paths:

| Path Pattern | Routed To       |
|--------------|-----------------|
| /users*      | user-service    |
| /products*   | product-service |

### Why Path-Based Routing?

- Single ALB for multiple services
- No port-based access for users
- Cleaner and more professional URLs