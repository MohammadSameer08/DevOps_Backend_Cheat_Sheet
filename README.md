# DevOps & Backend Cheat Sheet

> A quick revision guide based on the topics we've discussed.

------------------------------------------------------------------------

# Git

``` bash
git status
git add .
git commit -m "message"
git pull
git push
git checkout -b feature
git branch
git merge
```

## Remember

-   `status` → Current changes
-   `add` → Stage
-   `commit` → Save locally
-   `push` → Upload
-   `pull` → Download latest

------------------------------------------------------------------------

# Docker

## Workflow

Source Code ↓ Dockerfile ↓ docker build ↓ docker run ↓ Container

## Commands

``` bash
docker build -t app .
docker run -d -p 3000:3000 app
docker ps
docker logs <container>
docker exec -it <container> sh
docker stop <container>
docker rm <container>
docker images
docker pull
docker push
```

------------------------------------------------------------------------

# Nginx

Purpose: - Reverse Proxy - SSL Termination - Static Files - Load
Balancing

Example

``` nginx
location / {
    proxy_pass http://localhost:3000;
}
```

------------------------------------------------------------------------

# EC2

Typical Deployment

User ↓ Load Balancer ↓ EC2 ↓ Nginx ↓ Node.js App

Deploy

``` bash
git pull
npm install
npm run build
pm2 restart app
```

------------------------------------------------------------------------

# Elastic Beanstalk

-   PaaS
-   Handles EC2
-   Handles Load Balancer
-   Handles Auto Scaling
-   Supports Rollback

------------------------------------------------------------------------

# ECS

Cluster ↓ Task Definition ↓ Service ↓ Task (Running Container)

Remember

-   Cluster → Collection
-   Task Definition → Blueprint
-   Task → Running Container
-   Service → Keeps Tasks Running

------------------------------------------------------------------------

# ECR

Store Docker Images

Workflow

docker build ↓ docker tag ↓ docker push ↓ ECR ↓ ECS pulls image

------------------------------------------------------------------------

# Load Balancer

-   Receives traffic
-   Sends traffic to healthy EC2
-   Works with Auto Scaling

------------------------------------------------------------------------

# Auto Scaling

-   Adds EC2
-   Removes EC2
-   Registers instances with Target Group automatically

------------------------------------------------------------------------

# Route53

DNS Service

Domain ↓ Route53 ↓ Load Balancer ↓ EC2

------------------------------------------------------------------------

# Lambda

-   Serverless
-   Event Driven
-   Pay per execution
-   No server management

------------------------------------------------------------------------

# CI/CD (GitLab)

Developer ↓ Git Push ↓ Pipeline ↓ Build ↓ Test ↓ Docker Build ↓ Push to
ECR ↓ Deploy ECS/EC2

Common YAML

``` yaml
stages:
  - build
  - deploy
```

------------------------------------------------------------------------

# Terraform

``` bash
terraform init
terraform plan
terraform apply
terraform destroy
```

Flow

Write Code ↓ Plan ↓ Apply ↓ Infrastructure Created

------------------------------------------------------------------------

# Kafka

Producer ↓ Topic ↓ Consumer

Remember

-   Producer sends
-   Topic stores
-   Consumer reads

------------------------------------------------------------------------

# AWS CLI

``` bash
aws configure
aws s3 cp
aws ecr get-login-password
aws ecs update-service
```

------------------------------------------------------------------------

# Things to Memorize

-   Concepts
-   Architecture
-   Workflow
-   Frequently used commands

Don't memorize every flag.

Use documentation for syntax.
