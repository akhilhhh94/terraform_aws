# Terraform AWS Setup

This repository contains a Docker setup for running Terraform commands for AWS infrastructure.

## Setup

1. Copy the environment example file:
   ```
   cp env.example .env
   ```

2. Edit the `.env` file with your AWS credentials:
   ```
   AWS_ACCESS_KEY_ID=your_actual_access_key
   AWS_SECRET_ACCESS_KEY=your_actual_secret_key
   AWS_REGION=us-east-1  # Change to your preferred region
   ```

## Usage

Run Terraform commands using Docker Compose:

```bash
# Initialize Terraform
docker-compose run --rm terraform init

# Format Terraform files
docker-compose run --rm terraform fmt

# Validate Terraform files
docker-compose run --rm terraform validate

# Plan infrastructure changes
docker-compose run --rm terraform plan

# Apply infrastructure changes
docker-compose run --rm terraform apply

# Destroy infrastructure
docker-compose run --rm terraform destroy
```

The current directory is mounted to `/workspace` in the container, so all Terraform commands will work with your local files.