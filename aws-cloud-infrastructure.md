# Cloud Infrastructure & Security – AWS EC2

## Overview
Deployed and hardened an AWS EC2 Linux instance using both the AWS Console and CLI, implementing IAM roles, security groups, SSH access controls, and CloudWatch monitoring. The project was built on the AWS Free Tier and focused on applying cloud security best practices from initial deployment through to operational monitoring.

## Environment
- **Platform:** AWS Free Tier
- **Instance:** EC2 (Linux)
- **Tools:** AWS Console, AWS CLI, CloudWatch, IAM
- **Access:** SSH via PowerShell/CMD

## Deployment

### Instance Creation
Created an EC2 Linux instance via the AWS Console, generating an RSA key pair for SSH access during setup.

### SSH Connection
```bash
ssh -i "C:\path\to\your-key.pem" ec2-user@<EC2-Public-IP>
```
Replace `ec2-user` with the correct username for the AMI in use, and update the Public IPv4 address accordingly. This connects directly to the EC2 Linux command line.

### AWS CLI Configuration
```bash
aws configure
```
Prompts for: Access Key ID, Secret Access Key, default region, output format.

## Security Hardening

### Security Groups
Security groups act as instance-level firewalls — controlling inbound and outbound traffic.

**Create security group:**
```bash
aws ec2 create-security-group \
  --group-name MySecurityGroup \
  --description "My security group"
```

**Add SSH inbound rule (restricted to specific IP):**
```bash
aws ec2 authorize-security-group-ingress \
  --group-name MySecurityGroup \
  --protocol tcp \
  --port 22 \
  --cidr YOUR_IP/32
```

Restricting SSH access to a specific IP (`/32`) rather than `0.0.0.0/0` is a critical hardening step — open SSH on port 22 to the internet will attract automated brute force attempts within minutes of deployment.

**Attach security group to instance:**
```bash
aws ec2 modify-instance-attribute \
  --instance-id i-1234567890abcdef0 \
  --groups sg-xxxxxxxx
```

**Console path:** EC2 → Security Groups → create/select group → add rules:
- SSH (TCP 22) — restricted to trusted IPs only
- HTTP (TCP 80) / HTTPS (TCP 443) — if web serving
- VNC (TCP 5901) — if GUI required

### IAM Roles & Least Privilege
Created IAM roles with minimal required permissions and attached them to the EC2 instance rather than using root credentials. This ensures that if the instance is compromised, the attacker's access to other AWS services is limited to what the role allows.

Key principle: **never use root AWS credentials for operational tasks.**

### CloudWatch Monitoring
Configured CloudWatch to monitor:
- CPU utilisation — alerts on sustained high usage (potential cryptomining indicator)
- Network traffic — unusual outbound data volumes
- Failed SSH attempts — authentication anomalies

## Key Takeaways
- Open SSH to `0.0.0.0/0` is one of the most common misconfigurations in AWS — it generates constant brute force traffic and is a frequent entry point in cloud breaches
- IAM least privilege is the most important cloud security control — over-permissioned roles are responsible for a significant proportion of cloud security incidents
- CloudWatch provides the visibility needed to detect anomalous activity — without monitoring, a compromised instance may go undetected for weeks
- The AWS CLI is essential for automation and scripting — understanding it at command level makes cloud security tools and CSPM platforms much more intuitive

## Defensive Relevance
Cloud security incidents are increasingly common and are a growing part of SOC workloads:
- **T1078.004 – Valid Accounts: Cloud Accounts** — compromised IAM credentials are used to access cloud environments
- **T1496 – Resource Hijacking** — compromised EC2 instances are commonly used for cryptomining
- **T1190 – Exploit Public-Facing Application** — exposed services (RDP, SSH, web apps) are the primary initial access vector in cloud environments
- CloudWatch alerts map directly to the kind of SIEM alerting done in Microsoft Sentinel — the underlying detection logic is the same
