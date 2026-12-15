# Infrastructure as Code (IaC) Automation Using Terraform and Docker

## 1. Project Overview

This project demonstrates the implementation of Infrastructure as Code (IaC) using Terraform to provision and manage a local Docker container.

The objective is to automate Docker image retrieval and container creation using Terraform configuration files instead of manually managing Docker resources.

A Docker container running NGINX is provisioned using the Terraform Docker Provider and accessed through a local browser.

## 2. Project Objectives

- Configure Terraform to communicate with Docker Engine.
- Automate Docker image management and container provisioning.
- Understand Terraform initialization, validation, planning, and application.
- Inspect infrastructure using Terraform State.
- Destroy provisioned infrastructure using Terraform.


## 3. Architecture

The project follows this workflow:

1. Terraform configuration is written in `main.tf`.
2. Terraform initializes the Docker provider.
3. Terraform downloads the NGINX Docker image.
4. Terraform creates a Docker container.
5. The application is accessed through localhost.
6. Terraform State tracks the provisioned resources.
7. Terraform Destroy removes the infrastructure.

## 4. Project Structure

```text
terraform-docker-iac/
│
├── main.tf
├── README.md
├── .gitignore
├── .terraform.lock.hcl
│
├── terraform-init.log
├── terraform-validate.log
├── terraform-plan.log
├── terraform-apply.log
├── terraform-destroy.log
```

## 5. Docker Provider

The `kreuzwerker/docker` provider allows Terraform to interact with Docker Engine through the local Docker socket.



## 6. Terraform downloads the NGINX image and creates the Docker container.

<img width="1280" height="800" alt="terraform apply sucessful" src="https://github.com/user-attachments/assets/a1d89f4c-7ef3-476e-8330-1dc54734c37b" />


Access the NGINX application through:


<img width="1280" height="800" alt="nginx server appeared" src="https://github.com/user-attachments/assets/1f4157bb-c891-4b5f-aa56-2ddda0ab998f" />



The NGINX welcome page confirms successful container deployment.


## 7. Execution Logs

Execution logs are included in this repository to demonstrate the Terraform workflow and deployment results.

The logs cover initialization, validation, planning, application, and destruction.


