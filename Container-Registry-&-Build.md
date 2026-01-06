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

## Role of CodeBuild

AWS CodeBuild is responsible for:

- Building Docker images
- Authenticating to ECR
- Pushing images securely

Each service has its own CodeBuild project.

### buildspec.yml — Why It’s Important

The buildspec.yml file defines:

- Build phases
- Commands to run
- Environment variables

Typical Build Flow

1. Login to ECR
2. Build Docker image
3. Tag image
4. Push to ECR

Because each service has its own buildspec.yml, build logic can evolve independently.