## Why Use Amazon ECR

Amazon Elastic Container Registry (ECR) is a fully managed Docker image registry.

Benefits:

- Integrated with IAM
- Highly available
- No credentials stored in code
- Low latency with ECS

## Separate Repositories per Service

Each microservice: user-service and product-service has its own ECR repository.

### Why This Matters

- Independent image versioning
- Independent rollbacks
- Cleaner image lifecycle management

Example:

- user-service → user-service:latest
- product-service → product-service:latest

This mirrors real enterprise microservice setups.