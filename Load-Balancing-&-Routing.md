An internet-facing Application Load Balancer (ALB) acts as the single entry point.

## Target Groups
- user-service → Port 3001, health check `/health`
- product-service → Port 3002, health check `/health`

## Listener Rules (Path-Based Routing)
- /users* → user-service
- /products* → product-service

This enables multiple microservices to be hosted behind a single ALB.
