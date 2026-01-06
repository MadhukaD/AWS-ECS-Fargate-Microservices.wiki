## Amazon ECR
Two separate ECR repositories are used:
- user-service
- product-service

Each service pushes its Docker image to its own repository.

## AWS CodeBuild
Each microservice has its own CodeBuild project.

### Responsibilities
- Authenticate with Amazon ECR
- Build Docker images
- Tag and push images
- Service-specific logic via buildspec.yml
