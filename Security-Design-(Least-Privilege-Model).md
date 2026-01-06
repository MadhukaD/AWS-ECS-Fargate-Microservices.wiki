Security groups are tightly scoped to allow only required traffic.

## ALB Security Group (ecs_alb_sg)
### Inbound
- HTTP (TCP 80) from 0.0.0.0/0

### Outbound
- Traffic to ECS tasks on ports 3001 and 3002

## ECS Tasks Security Group (ecs_tasks_sg)
### Inbound
- Port 3001 from ALB SG (user-service)
- Port 3002 from ALB SG (product-service)

### Outbound
- Allow all outbound traffic

ECS tasks are not directly accessible from the internet and only accept traffic from the ALB.
