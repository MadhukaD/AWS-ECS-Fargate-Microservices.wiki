The networking layer follows AWS best practices for running ECS tasks securely in private subnets.

<img width="1572" height="375" alt="Screenshot 2026-01-06 150808" src="https://github.com/user-attachments/assets/76635cba-2626-4cfe-8ebb-78f4fd097064" />

## Why This Networking Model Is Used

AWS strongly recommends running containers in private subnets, exposing only a load balancer.

This design:

- Minimizes attack surface
- Prevents direct internet access to containers
- Aligns with zero-trust networking principles

## Public vs Private Subnets
### Public Subnets

Used only for:

- Application Load Balancer
- NAT Gateways

These resources must communicate with the internet.

### Private Subnets

Used for:

- ECS Fargate tasks

Tasks:

- Do NOT have public IPs
- Can only be accessed internally via ALB

## Why Two NAT Gateways?

Each NAT Gateway is AZ-specific.

❌ Single NAT Gateway (bad)

- NAT failure → entire system loses outbound access

✅ Two NAT Gateways (good)

- One AZ fails → other AZ continues operating

This design ensures high availability and fault tolerance.
