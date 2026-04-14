# AWS Zero Trust Security Architecture

## Project Overview

This project demonstrates a Zero Trust security model using AWS services.

The architecture ensures strict identity verification, least privilege access, and continuous monitoring.

---

## Architecture Diagram

![Architecture Diagram](architecture-diagram.png)

---
## Folder Structure
aws-zero-trust-architecture/
│
├── README.md
├── architecture-diagram.png
├── security-policies/
│   ├── iam-policies.json
│   ├── kms-config.md
│   └── secrets-manager.md
├── auth/
│   └── cognito-setup.md
├── waf/
│   └── waf-rules.md
├── monitoring/
│   ├── guardduty.md
│   └── cloudwatch-alarms.md
├── screenshots/
│   ├── cognito.png
│   ├── waf.png
│   ├── iam.png
│   ├── guardduty.png
│   └── alerts.png
├── deployment-steps.md
├── interview-questions.md
├── resume-points.md
└── cost-estimation.md 
## Project Flow

1. User request passes through CloudFront and WAF
2. API Gateway handles request
3. Cognito authenticates user
4. Only authorized users access application
5. Data is encrypted using KMS
6. Secrets managed securely
7. GuardDuty monitors threats
8. Alerts sent via SNS

---

## Features

- Zero Trust Security Model
- Identity-based Access Control
- Encryption using KMS
- Secure credential storage
- Threat detection and alerting

---

## Resume Points

- Designed Zero Trust architecture using AWS security services
- Implemented authentication using Cognito
- Configured IAM roles and policies
- Integrated GuardDuty for threat detection
- Secured data using KMS and Secrets Manager

---

## Interview Questions

1. What is Zero Trust?
2. What is IAM role vs policy?
3. What is KMS?
4. How Cognito works?
5. What is GuardDuty?
