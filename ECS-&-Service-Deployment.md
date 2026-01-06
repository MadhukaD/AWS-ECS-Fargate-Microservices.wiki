Amazon ECS (Elastic Container Service) allows you to run containerized applications in AWS. In this project, we use Fargate, the serverless compute engine for ECS. This means:

- No EC2 instances to manage
- Automatic scaling of containers
- Pay only for what you use

The ECS setup ensures that microservices are isolated, highly available, and scalable.

## ECS Cluster

An ECS Cluster is a logical grouping of tasks or services.

Our Setup:

- Cluster type: Fargate
- Region: ap-southeast-1
- Networking: Private subnets only (tasks do not have public IPs)
- High availability: Tasks spread across multiple Availability Zones (AZs)

### Why Fargate?

- Simplifies infrastructure management
- Removes responsibility of patching OS or scaling EC2
- Ideal for microservices where each service can scale independently

## Task Definitions

A Task Definition acts like a blueprint for containers. It specifies:

- Container image (from ECR)
- CPU & memory allocation
- Port mappings (3001 for user-service, 3002 for product-service)
- Environment variables
- Log configuration (CloudWatch logs)
- Networking mode (awsvpc for Fargate)

### How Task Definitions Help:

- Versioned: Each update creates a new revision
- Allows rollbacks: Deploy a previous revision in case of issues
- Ensures consistency: All environments run the same container specs

Example:
```yml
{
  "containerDefinitions": [
    {
      "name": "user-container",
      "image": "348184816643.dkr.ecr.ap-southeast-1.amazonaws.com/user-service:latest",
      "memory": 512,
      "cpu": 256,
      "portMappings": [{"containerPort": 3001}],
      "logConfiguration": {"logDriver": "awslogs"}
    }
  ]
}
```
## ECS Services

An ECS Service ensures that a desired number of tasks are always running.

Key Features:

- Desired task count: ECS automatically starts new tasks if any fail
- Rolling updates: New tasks are deployed first; old tasks are stopped only after the new ones are healthy
- Integration with ALB: Each service registers with its respective target group

### Why Use Separate Services for Each Microservice:

- Independent scaling (user-service can scale differently than product-service)
- Independent deployments (deploy one without affecting the other)
- Fault isolation (one service failing does not take down the other)

## Logging and Monitoring

- CloudWatch Logs: Each container streams logs to CloudWatch for monitoring
- ALB health checks: ECS only routes traffic to healthy tasks
- EventBridge: Tracks deployment and pipeline events for alerts

## Best Practices

- Keep logs structured for easier debugging
- Use task placement strategies for distributing tasks across AZs
- Enable ECS service auto-scaling based on CPU/memory metrics