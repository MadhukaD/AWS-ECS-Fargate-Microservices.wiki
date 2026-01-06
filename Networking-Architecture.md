The networking layer follows AWS best practices for running ECS tasks securely in private subnets.

## VPC Design
- Single VPC
- Two public subnets (ALB, NAT Gateways)
- Two private subnets (ECS tasks)
- Multi-AZ deployment for high availability

## Internet Access Model
- Internet Gateway attached to the VPC
- Two NAT Gateways in public subnets
- ECS tasks run in private subnets without public IPs

## Traffic Flow
- Internet → ALB (Public Subnet)
- ALB → ECS Tasks (Private Subnet)
- ECS Tasks → NAT Gateway → Internet (Outbound only)
