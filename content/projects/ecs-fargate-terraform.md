+++
title = "ECS/Fargate"
description = "I built, deployed, and tested a containerized Nginx workload on AWS. Terraform defined the infrastructure and GitHub Actions handled change validation and deployment review."
layout = "workspace-case"
classification = "Independent engineering project"
toc = true

[caseStudy]
kind = "Independent infrastructure project"
titleAccent = "with Terraform"
related = "/projects/secure-private-app-access"

[[caseStudy.facts]]
label = "Runtime"
value = "ECS/Fargate · Nginx"

[[caseStudy.facts]]
label = "Infrastructure"
value = "Terraform · VPC · Application Load Balancer"

[[caseStudy.facts]]
label = "Delivery"
value = "Git · GitHub Actions · OIDC"
+++

## Traffic and network design

{{< project-flow "Request path" "HTTPS request" "Public load balancer" "Nginx on private Fargate tasks" >}}

Terraform defined the VPC, public and private subnets across two Availability Zones, and the ECS service. The Application Load Balancer accepted HTTPS using an ACM certificate and forwarded traffic to the private tasks.

## Infrastructure changes

{{< project-flow "Terraform delivery" "GitHub change and validation" "Review the plan and approve" "Apply using an AWS role via OIDC" >}}

I used Git to track Terraform changes. GitHub Actions checked those changes before deployment. OIDC provided temporary AWS credentials for the workflow. This build stored Terraform state in S3 and used DynamoDB for state locking.

## Cost and availability

I used a single NAT gateway for outbound traffic from the private subnets. That reduced the number of gateways to pay for and meant outbound access depended on one gateway rather than one per Availability Zone.

## What I verified

I deployed the stack in AWS and verified that the workload ran at the time of testing.
