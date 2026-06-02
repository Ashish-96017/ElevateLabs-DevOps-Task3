# ElevateLabs-DevOps-Task3

## Infrastructure Provisioning with Terraform and Docker

### DevOps Internship – Elevate Labs

---

## Project Overview

This project demonstrates Infrastructure as Code (IaC) using Terraform and Docker.

Terraform is used to automatically provision and manage Docker resources, including:

* Pulling the Nginx Docker image
* Creating and running a Docker container
* Managing infrastructure through Terraform state
* Destroying infrastructure when no longer needed

The project shows the complete Terraform workflow from initialization to deployment and cleanup.

---

## Technologies Used

* Terraform
* Docker
* Nginx
* Windows 11
* Git
* GitHub

---

## Project Structure

```text
ElevateLabs-DevOps-Task3/
│
├── main.tf
├── README.md
│
└── screenshots/
    ├── 01-terraform-init.png
    ├── 02-terraform-plan.png
    ├── 03-terraform-apply.png
    ├── 04-terraform-state-list.png
    ├── 05-nginx-running.png
    ├── 06-terraform-destroy-plan.png
    ├── 07-docker-ps.png
    └── 08-terraform-destroy-complete.png
```

---

## Terraform Configuration

The Terraform configuration performs the following tasks:

1. Connects to the Docker provider.
2. Pulls the latest Nginx image.
3. Creates a Docker container named `terraform-nginx`.
4. Maps container port 80 to host port 8081.
5. Tracks resources using Terraform state.
6. Allows infrastructure cleanup using Terraform destroy.

---

## Terraform Commands Used

### Initialize Terraform

```bash
terraform init
```

Downloads and initializes the required provider plugins.

---

### Preview Infrastructure Changes

```bash
terraform plan
```

Shows the execution plan before creating resources.

---

### Create Infrastructure

```bash
terraform apply
```

Creates the Docker image and container.

---

### View Terraform State

```bash
terraform state list
```

Displays resources currently managed by Terraform.

---

### Destroy Infrastructure

```bash
terraform destroy
```

Removes all resources created by Terraform.

---

## Docker Resources Created

### Docker Image

```text
nginx:latest
```

### Docker Container

```text
terraform-nginx
```

### Port Mapping

```text
Host Port:      8081
Container Port: 80
```

---

## Verification

After deployment, the Nginx application was successfully accessible at:

```text
http://localhost:8081
```

The default Nginx welcome page confirmed successful provisioning and deployment.

---

## Screenshots Included

The repository contains screenshots demonstrating:

* Terraform Initialization
* Terraform Plan
* Terraform Apply
* Terraform State List
* Running Docker Containers
* Nginx Running in Browser
* Terraform Destroy Plan
* Terraform Destroy Completion

---

## Learning Outcomes

Through this project, I learned:

* Infrastructure as Code (IaC) concepts
* Terraform workflow and lifecycle
* Terraform providers and resources
* Docker image and container management
* Infrastructure state management
* Automated infrastructure provisioning
* Infrastructure cleanup and destruction
* Version control using Git and GitHub

---

## Author

Ashish Shakoriya

DevOps Internship Project – Elevate Labs
