# CloudLaunch Assignment - AWS Fundamentals

## Overview
This project implements:
- **Task 1:** Static website hosting on S3 with IAM access controls.
- **Task 2:** Secure VPC design for the CloudLaunch environment.

---

## Task 1: Static Website Hosting
- **Buckets created:**
  - `Cloudlaunch-site-bucket` (public, for static website)
  - `Cloudlaunch-private-bucket` (private)
  - `Cloudlaunch-visible-only-bucket` (private, visible-only)
- **IAM User:** `cloudlaunch-user` with restricted permissions.
- **Static Site URL:** 
  - [Add your S3 static website URL here after deployment]

---

## Task 2: VPC Design
- VPC: `cloudlaunch-vpc` (`10.0.0.0/16`)
- Subnets:
  - Public: `10.0.1.0/24`
  - App: `10.0.2.0/24`
  - DB: `10.0.3.0/28`
- Route tables and Security Groups configured per assignment requirements.

---

## Policy JSON
See [cloudlaunch-user-policy.json](./cloudlaunch-user-policy.json)

---

## How to Access
- **AWS Console URL:** [https://225616474746.signin.aws.amazon.com/consolesP9v7+3-]
- **IAM Username:** `cloudlaunch-user`
- **Password:** (sP9v7+3-)
- **Password reset enforced on first login**

---

## Bonus
- Optional CloudFront setup for HTTPS and caching.

---

## Steps to Reproduce
1. Deploy S3 buckets
2. Enable static website hosting
3. Attach IAM policy to `cloudlaunch-user`
4. Deploy CloudFormation stack using `cloudlaunch-vpc.yaml`
5. Verify setup

---

## Notes
- All resources are within the AWS Free Tier.
- IAM credentials **not published publicly** for security.
