Security groups are tightly scoped to allow only required traffic by following the Principle of Least Privilege

> - Allow only what is explicitly required, deny everything else.

## ALB Security Group

**Inbound rules**

| Type        | Protocol | Port Range    | Source     | Description        |
|-------------|----------|---------------|------------|--------------------|
| HTTP        | TCP      | 80            | 0.0.0.0/0  | HTTP traffic from anywhere         |

**Outbound rules**

| Type        | Protocol | Port Range    | Source     | Description        |
|-------------|----------|---------------|------------|--------------------|
| Custom TCP  | TCP      | 3001          | ECS Tasks SG  | User service traffic to ECS tasks      |
| Custom TCP  | TCP      | 3002          | ECS Tasks SG  | Product service traffic to ECS tasks    |

## ECS Tasks Security Group

**Inbound rules**: Does NOT allow internet traffic and only accepts traffic from the ALB security group

| Type        | Protocol | Port Range    | Source     | Description        |
|-------------|----------|---------------|------------|--------------------|
| Custom TCP  | TCP      | 3001          | ALB SG  | User service traffic from ALB    |
| Custom TCP  | TCP      | 3002          | ALB SG  | Product service traffic from ALB    |

**Outbound rules**

| Type        | Protocol | Port Range    | Source     | Description        |
|-------------|----------|---------------|------------|--------------------|
| All traffic | All      | All            | 0.0.0.0/0  | Allow all outbound traffic         |

## This ensures:

- No accidental exposure
- Strong isolation between layers

## Why Not Open Ports to 0.0.0.0/0?

Opening container ports publicly:

- Violates security best practices
- Exposes internal services
- Increases risk of attacks

This design avoids that completely.