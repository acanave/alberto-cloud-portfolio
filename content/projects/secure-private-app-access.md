+++
title = "Secure Private App Access"
description = "I built an AWS environment for a private Nginx host and explored how to reach it and inspect network traffic without opening inbound SSH."
layout = "workspace-case"
classification = "Independent engineering project"
toc = true

[caseStudy]
kind = "Independent AWS networking project"
related = "/projects/ecs-fargate-terraform"

[[caseStudy.facts]]
label = "Network"
value = "VPC · Public and private subnets · Security groups"

[[caseStudy.facts]]
label = "Host access"
value = "EC2 · Systems Manager"

[[caseStudy.facts]]
label = "Network visibility"
value = "VPC Flow Logs · CloudWatch Logs"
+++

## Private host access

{{< project-flow "Maintenance path" "Authorized operator" "AWS Systems Manager" "Private EC2 host" >}}

Terraform defined a two-Availability-Zone VPC, routing, and security groups. The Nginx host had no public IP. Systems Manager provided maintenance access without an inbound SSH rule.

## Network visibility

VPC Flow Logs sent network flow metadata to CloudWatch Logs. The project included log retention and IAM permissions for that delivery.

## Validation and scope

The project documented a local HTTP smoke test for Nginx through the Systems Manager workflow. The AWS Verified Access work explored identity policy. End-to-end access through the public domain and identity flow remained unverified.
