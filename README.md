# Modular-AWS-Infrastructure-Deployment-using-Terraform
- Designed a multi-environment AWS infrastructure using Terraform modules with S3 remote state + DynamoDB locking.
- Deployed Node.js backend app on AWS EC2 instances +RDS(PostgreSQL) with autoscaling and IAM role-based access.
- Built a custom VPC with public, private subnets, NAT Gateway, Internet Gateway for secure network isolation.
- Configured remote state backend using S3 + DynamoDB table for state locking to avoid race conditions.
- Used Terraform workspaces/modules to cleanly separate environments and prevent misconfigurations.
- Automated EC2 instance setup using Linux bootstrap scripts for package installation, logging configuration.
- Built CI/CD pipeline using GitHub Actions to automate build and application deployment to AWS infrastructure.
- Diagnosed and resolved application downtime by analyzing EC2 logs and network configurations
- Configured CloudWatch for logging and monitoring of EC2 instances and application health after deployment.
