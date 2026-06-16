# terraform-portfolio-project

# Terraform Portfolio Project: Next.js Website Deployment on AWS

## Project Overview

This project deploys a modern Next.js portfolio website for a freelance web designer using AWS and Terraform. The goal is to host a static website that is highly available, scalable, cost-effective, and fast for global users.

## Client Scenario

**Client:** James Smith
**Project:** Portfolio Website Deployment
**Role:** Cloud Security Engineer
**Goal:** Deploy a Next.js portfolio website on AWS using Infrastructure as Code.

## Technologies Used

* Next.js
* React
* JavaScript
* Terraform
* AWS S3
* AWS CloudFront
* AWS DynamoDB
* GitHub
* AWS CLI

## Architecture

The Next.js application is built as a static website and uploaded to an S3 bucket. CloudFront is used as the global content delivery network to improve performance and provide HTTPS access.

## Project Structure

```text
terraform-portfolio-project/
├── nextjs-blog/
│   └── out/
├── terraform-nextjs/
│   ├── backend.tf
│   ├── main.tf
│   └── outputs.tf
└── README.md
```

## Terraform Resources Created

* S3 bucket for static website hosting
* S3 bucket website configuration
* S3 bucket policy for public read access
* CloudFront distribution
* S3 backend for Terraform state
* DynamoDB table for Terraform state locking

## One security concern - the bucket policy makes the S3 object public. It works for this project, 
## but the stronger production design is private S3 + CloudFront Origin Access Control

## Deployment Steps

```bash
cd nextjs-blog
npm run build
```

```bash
cd ../terraform-nextjs
terraform init
terraform validate
terraform plan
terraform apply
```

```bash
aws s3 sync ../nextjs-blog/out s3://gloria-portfolio-website-1902
```

## Live Website

S3 Website Endpoint:
http://gloria-portfolio-website-1902.s3-website-us-east-1.amazonaws.com

CloudFront URL:
https://d3u687f2ilseyo.cloudfront.net

## Security and Performance Features

* Infrastructure deployed with Terraform
* Terraform state stored remotely in S3
* DynamoDB used for Terraform state locking
* CloudFront used for global content delivery
* HTTPS enabled through CloudFront
* S3 static hosting used for cost-effective deployment

## Author

Gloria Page
Cloud Security Engineer | AWS | Terraform | Cybersecurity
