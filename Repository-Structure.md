# Repository Structure

Each microservice is isolated in its own folder, enabling independent builds and deployments.

.
├── user-service/
│ ├── .dockerignore
│ ├── buildspec.yml
│ ├── Dockerfile
│ ├── index.js
│ └── package.json
├── product-service/
│ ├── .dockerignore
│ ├── buildspec.yml
│ ├── Dockerfile
│ ├── index.js
│ └── package.json
├── TerraformCodes/
│ └── Terraform infrastructure definitions
├── pipeline.json
├── .gitignore
└── README.md


## Why this structure?
- Independent service development and deployment
- Service-specific CI/CD pipelines
- Easier scaling and maintenance