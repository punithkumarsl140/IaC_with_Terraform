# Terraform Docker Container

This project provisions a Docker container using Terraform.

## What it does
- Pulls the latest nginx image.
- Starts a container mapping port 8080 to 80.

## How to Run
1. `terraform init`
2. `terraform plan`
3. `terraform apply`
4. Access via `http://<EC2-IP>:8080`
5. `terraform destroy`

## Tools Used
- Terraform
- Docker
