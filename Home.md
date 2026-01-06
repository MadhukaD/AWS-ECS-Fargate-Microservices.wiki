# AWS ECS Fargate Microservices – Architecture & Deployment Guide

This project demonstrates how to design, containerize, and deploy **multiple microservices** on **AWS ECS Fargate** using **Terraform** and a **fully automated CI/CD pipeline**.

## Microservices
The system consists of two simple REST APIs:
- **user-service** (port `3001`)
- **product-service** (port `3002`)

Each service is independently built, containerized, and deployed while sharing common AWS infrastructure components.

## Key Technologies
- AWS ECS (Fargate)
- Terraform
- Amazon ECR
- Application Load Balancer
- AWS CodeBuild & CodePipeline
- EventBridge

Use the pages in this Wiki to understand the architecture, networking, security, and deployment flow in detail.