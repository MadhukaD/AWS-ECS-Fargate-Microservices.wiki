# AWS ECS Fargate Microservices – Architecture & Deployment Guide

This repository demonstrates a **real-world microservices deployment pattern** using AWS-managed services. Instead of running containers on EC2, it uses AWS ECS with Fargate, which removes server management overhead and improves scalability and security.

The project intentionally uses:

- Two independent services to simulate a real microservices setup
- Shared infrastructure to reduce cost and operational complexity
- Automation-first approach using Terraform and CI/CD pipelines

Who This Is For

- Beginners learning AWS ECS, Fargate, and CI/CD
- DevOps engineers designing production-grade container platforms
- Interviewers reviewing cloud architecture and DevOps skills

What This Project Is Not

- Not a monolithic application
- Not a Kubernetes-based setup
- Not using public IP–based container access

This design follows AWS-recommended patterns for containerized workloads.

Use the pages in this Wiki to understand the architecture, networking, security, and deployment flow in detail.