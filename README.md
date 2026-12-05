# AWS VPC Peering – EWB AWS & DevOps Internship

## Project Overview

This project was completed as part of the **AWS & DevOps Internship** at **EWB EDUTECH PRIVATE LIMITED**, under the EWB Cloud Labs – Project 01 programme.

The project demonstrates how to establish private network connectivity between two Amazon Virtual Private Clouds (VPCs) using VPC Peering.

## Internship Details

- **Organisation:** EWB EDUTECH PRIVATE LIMITED
- **Internship:** AWS & DevOps Internship
- **Role:** AWS with DevOps
- **Batch:** AWS With DevOps Internship B-2
- **Duration:** 1 Month
- **Mode:** Virtual
- **Project Completion:** November 2026

## Project Objectives

- Create and configure two separate AWS VPCs.
- Configure public and private subnets.
- Establish a VPC Peering connection.
- Configure route tables for bidirectional private communication.
- Implement security-group rules for controlled access.
- Verify connectivity using ICMP (ping) tests.
- Access a private EC2 instance through a bastion host using SSH.
- Perform controlled connectivity failure and recovery tests.
- Clean up the AWS resources after completing the project.

## AWS Services and Concepts Used

- Amazon VPC
- VPC Peering
- Amazon EC2
- Subnets and CIDR addressing
- Route Tables
- Internet Gateway
- Security Groups
- SSH and ICMP
- AWS Networking and Connectivity

## Implementation and Testing

Two VPCs were configured with non-overlapping CIDR ranges:

- **VPC A:** `10.10.0.0/16`
- **VPC B:** `10.20.0.0/16`

Private EC2 instances were deployed in both VPCs. After configuring VPC Peering and the required routes, connectivity was successfully verified in both directions.

The project also included:
- Baseline connectivity failure testing.
- Successful ping verification between private instances.
- SSH access through a bastion host.
- Controlled ICMP failure and recovery testing.
- Final AWS resource cleanup.

## Repository Contents

- `Project_Report/` – Final internship project report in PDF format.
- `Screenshots/` – AWS console screenshots and terminal evidence documenting the implementation, testing and cleanup.

## Learning Outcomes

Through this project, I gained practical exposure to AWS networking, VPC configuration, VPC Peering, route-table management, security groups, EC2 instances, bastion-host access, and network troubleshooting.

This hands-on experience helped me understand how private connectivity between isolated cloud networks is established, tested and secured.

---

**Project completed:** November 2026  
**Internship Organisation:** EWB EDUTECH PRIVATE LIMITED

*This repository is maintained for academic, learning and portfolio documentation purposes.*
