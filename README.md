# oddball-code-challenge-repo-1755873422044

# DevOps Engineer Challenge
## Problem Description
Imagine you are part of a DevOps team at Oddball. Your team is working on a pivotal Federal program that impacts millions of Americans' daily lives. You have been tasked with setting up a CI/CD pipeline for a new project. This project is a web application that is built using a microservices architecture. It's your responsibility to ensure that the application's services are continuously integrated and deployed.

## Requirements
1. Set up a Github Actions workflow that builds and tests the application every time a change is pushed to the repository.
2. Create a Kubernetes configuration that can be used to deploy the application's services.
3. Use Terraform to provision the necessary AWS resources for the application. This should include at least an ECS cluster, S3 bucket, RDS instance, and a Lambda function.
4. Write an Ansible playbook that automates the deployment of the application on the provisioned AWS resources.
5. Use Docker to package the application's services into containers.

## Technical Specifications
- The application is a simple web application that consists of three services: a front-end service, a back-end service, and a database service.
- The front-end service is a static website that is served by an Nginx server.
- The back-end service is a Node.js application that communicates with the database service.
- The database service is a PostgreSQL database.
- The application's source code is hosted on GitHub.

## Evaluation Criteria
- The correctness of your Github Actions workflow, Kubernetes configuration, Terraform scripts, Ansible playbook, and Dockerfiles.
- Your ability to automate the application's build, test, and deployment processes.
- Your ability to provision AWS resources using Terraform.
- Your understanding of DevOps best practices.
- Your ability to work with Docker and Kubernetes.
  
## Submission Instructions
Please submit your solution in a GitHub repository. The repository should contain:
- A Github Actions workflow file
- A Kubernetes configuration file
- Terraform scripts
- An Ansible playbook
- Dockerfiles for the application's services
- A README.md file that explains how to use your solution.

Please ensure that your code is clean, well-commented, and adheres to industry-standard best practices. Good luck!

### Starter Code Files

#### Github Actions Workflow (`.github/workflows/main.yml`)
```yaml
# This is a basic workflow to help you get started with Actions

name: CI

# Controls when the action will run. Triggers the workflow on push or pull request
# events but only for the master branch
on:
  push:
    branches: [ master ]
  pull_request:
    branches: [ master ]

# A workflow run is made up of one or more jobs that can run sequentially or in parallel
jobs:
  # This workflow contains a single job called "build"
  build:
    # The type of runner that the job will run on
    runs-on: ubuntu-latest

    # Steps represent a sequence of tasks that will be executed as part of the job
    steps:
    # Checks-out your repository under $GITHUB_WORKSPACE, so your job can access it
    - uses: actions/checkout@v2

    # Runs a single command using the runners shell
    - name: Run a one-line script
      run: echo Hello, world!

    # Runs a set of commands using the runners shell
    - name: Run a multi-line script
      run: |
        echo Add other actions to build,
        echo test, and deploy your project.
```

#### Kubernetes Configuration (`deployment.yaml`)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: my-app:latest
        ports:
        - containerPort: 8080
```

#### Terraform Script (`main.tf`)
```hcl
provider "aws" {
  region = "us-west-2"
}

resource "aws_instance" "example" {
  ami           = "ami-0c94855ba95c574c8"
  instance_type = "t2.micro"
}
```

#### Ansible Playbook (`site.yml`)
```yaml
---
- hosts: webservers
  vars:
    http_port: 80
    max_clients: 200
  remote_user: root
  tasks:
  - name: ensure apache is at the latest version
    yum:
      name: httpd
      state: latest
```

#### Dockerfile (`Dockerfile`)
```dockerfile
# Use an official Python runtime as a parent image
FROM python:3.7-slim