# Amazon ECS Fargate Demo Lab

This hands-on lab walks you through deploying a containerized application to **Amazon ECS using AWS Fargate**. You will clone the sample application from GitHub, build a Docker image, push it to Amazon ECR, deploy it on ECS, and verify that it is running.

## Lab Objectives

By the end of this lab, you will be able to:

- Clone an application from GitHub
- Build a Docker image locally
- Run and test the application using Docker
- Push a Docker image to Amazon Elastic Container Registry (ECR)
- Create an Amazon ECS cluster using AWS Fargate
- Create an ECS task definition
- Deploy an ECS service
- Access the running application
- Clean up AWS resources

---

# Prerequisites

Before starting, ensure you have:

- An AWS account
- AWS CLI installed and configured
- Docker Desktop installed and running
- Git installed
- Permissions to use:
  - Amazon ECS
  - Amazon ECR
  - IAM
  - VPC

---

# Part 1 - Clone the Sample Application

Clone the sample application from GitHub:

```bash
git clone https://github.com/ddai2014/ecs-demo.git
```

Change to the project directory:

```bash
cd ecs-demo
```

You are now ready to build the Docker image.

---

# Part 2 - Build and Test the Application

## Build the Docker Image

```bash
docker build -t ecs-demo-app .
```

## Run the Container Locally

```bash
docker run -p 80:80 -e APP_VERSION=v1 ecs-demo-app
```

Open your browser and navigate to:

```
http://localhost
```

Verify that the application loads successfully and displays **Version v1**.

Stop the container by pressing **Ctrl + C** in the terminal before continuing.

---

# Part 3 - Push the Image to Amazon ECR

## Create the Repository (if needed)

```bash
aws ecr create-repository \
    --repository-name ecs-demo-app \
    --region us-east-1
```

> **Note:** Skip this step if the repository already exists.

---

## Login to Amazon ECR

```bash
aws ecr get-login-password --region us-east-1 | docker login \
--username AWS \
--password-stdin <aws-account-id>.dkr.ecr.us-east-1.amazonaws.com
```

---

## Tag the Image

```bash
docker tag ecs-demo-app:latest \
<aws-account-id>.dkr.ecr.us-east-1.amazonaws.com/ecs-demo-app:v1
```

---

## Push the Image

```bash
docker push \
<aws-account-id>.dkr.ecr.us-east-1.amazonaws.com/ecs-demo-app:v1
```

# Part 4 - Create an ECS Cluster

1. Open the **Amazon ECS Console**.
2. Select **Clusters**.
3. Click **Create Cluster**.

Configure the cluster:

| Setting | Value |
|---------|-------|
| Cluster Name | **ecs-demo-cluster** |
| Infrastructure | **AWS Fargate** |

Click **Create**.

---

# Part 5 - Create a Task Definition

Navigate to:

**Amazon ECS → Task Definitions → Create new task definition**

### General Settings

| Setting | Value |
|---------|-------|
| Family | **task-def-1** |
| Launch Type | **AWS Fargate** |
| CPU | **0.25 vCPU** |
| Memory | **0.5 GB** |

### Container Configuration

| Setting | Value |
|---------|-------|
| Container Name | **ecs-demo** |
| Image URI | Select the image from the **ecs-demo-app** ECR repository |
| Container Port | **80** |

#### Environment Variables

| Name | Value |
|------|-------|
| APP_VERSION | **v1** |

Save the task definition.

---

# Part 6 - Deploy the Application

1. Open the newly created task definition.
2. Click **Deploy**.
3. Select **Create Service**.
4. Run a new task using the default settings.
5. Complete the deployment.

Wait until the task status becomes **Running**.

---

# Part 7 - Access the Application

Navigate to:

```text
Cluster
└── Services
    └── Tasks
        └── Running Task
            └── Network Bindings
                └── External Link
```

Click the **External Link** to open the application in your browser.

---

# Part 8 - Configure the Security Group

If the application cannot be reached, verify that the task's security group allows inbound traffic.

Example inbound rule:

| Type | Protocol | Port | Source |
|------|----------|------|--------|
| Custom TCP | TCP | 80 | Your IP (or `0.0.0.0/0` for demonstration purposes) |

> **Important**
>
> Without this rule, the application will not be accessible from the Internet.

---

# Part 9 - Clean Up

To avoid unnecessary AWS charges, delete the resources after completing the lab.

1. Delete the ECS Service.
2. Wait until the service has been removed.
3. Delete the ECS Cluster.
4. (Optional) Deregister the Task Definition.
5. (Optional) Delete the ECR Repository.
