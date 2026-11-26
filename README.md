# Scalable-Web-Application-with-ALB-and-Auto-Scaling

## Table of Contents

1. [Overview](#overview)
2. [Architecture Diagram](#architecture-diagram)
3. [AWS Services](#aws-services)
4. [Network Design](#network-design)
5. [High Availability and Scalability](#high-availability-and-scalability)
6. [Security Groups](#security-groups)
7. [IAM Roles and Permissions](#iam-roles-and-permissions)
8. [Application Request Flow](#application-request-flow)
9. [Deployment Guide](#deployment-guide)

---

## Overview

This project presents a highly available and scalable web application architecture hosted on AWS. The infrastructure is distributed across two Availability Zones (AZs) to ensure service continuity in the event of an infrastructure or Availability Zone failure.

The architecture combines an Application Load Balancer (ALB), an EC2 Auto Scaling Group, and an Amazon RDS Multi-AZ deployment to provide reliable application delivery, automatic scaling, and database availability.

Amazon CloudFront is also integrated to improve content delivery by caching static assets closer to end users.

### Design Objectives

- **High Availability:** Distribute application resources across two Availability Zones, use an ALB across both zones, and configure Amazon RDS for Multi-AZ failover.
- **Scalability:** Use an EC2 Auto Scaling Group to dynamically adjust compute capacity according to application demand.
- **Performance:** Leverage CloudFront to cache static content at edge locations, reducing latency and minimizing requests to the origin.
- **Security:** Isolate application and database resources in private subnets and enforce access restrictions through Security Groups and IAM roles.
- **Operational Efficiency:** Use AWS Systems Manager for secure instance management and CloudWatch for centralized monitoring and alerting.

---

## Architecture Diagram

![Solution Architecture](AWS%20project%20diagram.png)

The architecture follows a three-tier design consisting of an edge delivery layer, a web and application layer, and a database layer.

These components are distributed across two Availability Zones to improve fault tolerance and service availability. Compute resources operate within private subnets, while shared services provide traffic management, monitoring, security, and administrative access.

---

## AWS Services

| AWS Service | Purpose and Responsibilities |
|---|---|
| **Amazon VPC** | Provides an isolated network environment containing public and private subnets across two Availability Zones, along with route tables, an Internet Gateway, NAT Gateways, Security Groups, and Network ACLs. |
| **Amazon EC2** | Provides the compute capacity required to host the web and application workloads. |
| **EC2 Auto Scaling** | Automatically adjusts the number of EC2 instances based on demand, using a Launch Template and target-tracking scaling policies. It also replaces unhealthy instances. |
| **Elastic Load Balancing (ALB)** | Distributes incoming HTTP/HTTPS traffic across healthy application targets in both Availability Zones using Layer 7 routing and health checks. |
| **AWS WAF** | Protects the application by filtering malicious HTTP requests through managed security rules and rate-based rules. |
| **Amazon CloudFront** | Acts as a content delivery network, caching static resources at edge locations to improve performance and reduce origin traffic. |
| **Amazon RDS (Multi-AZ)** | Hosts the PostgreSQL database with synchronous standby replication and automatic failover. |
| **Amazon Route 53** | Provides DNS resolution through an alias record pointing to the application's entry point, with optional health checks. |
| **AWS Systems Manager** | Enables secure and auditable instance administration through Session Manager without requiring a bastion host or SSH access. |
| **Amazon CloudWatch** | Collects infrastructure metrics and application logs, provides dashboards, and triggers alarms based on defined thresholds. |
| **Amazon SNS** | Delivers notifications through email, SMS, and other supported endpoints when CloudWatch alarms are triggered. |
| **AWS IAM** | Manages permissions through instance profiles, service-linked roles, and least-privilege access policies. |

---

## Network Design

The infrastructure uses a single Amazon VPC with the CIDR range `10.0.0.0/16`.

The VPC is divided into six subnets distributed across two Availability Zones. Each AZ contains one public subnet, one private application subnet, and one private database subnet.

### Subnet Allocation

| Subnet | Availability Zone | CIDR Block | Resources | Internet Connectivity |
|---|---|---|---|---|
| Public A | AZ-A | `10.0.1.0/24` | EC2 web instance, NAT Gateway A | Internet Gateway |
| Public B | AZ-B | `10.0.2.0/24` | EC2 web instance, NAT Gateway B | Internet Gateway |
| Private App A | AZ-A | `10.0.11.0/24` | EC2 application instance | NAT Gateway A |
| Private App B | AZ-B | `10.0.12.0/24` | EC2 application instance | NAT Gateway B |
| Private DB A | AZ-A | `10.0.21.0/24` | RDS primary database | No direct internet access |
| Private DB B | AZ-B | `10.0.22.0/24` | RDS standby database | No direct internet access |

### Network Components

**Internet Gateway (IGW)**

Provides internet connectivity to resources in public subnets. It serves as the internet gateway for the public-facing Application Load Balancer and NAT Gateways.

**NAT Gateways**

A dedicated NAT Gateway is deployed in each Availability Zone. This allows instances in private application subnets to initiate outbound connections for software updates, package installations, and external API access without exposing them to inbound internet traffic.

Deploying one NAT Gateway per AZ also avoids cross-AZ dependencies and improves network availability.

**Route Tables**

Routing is configured according to the role of each subnet:

- Public subnets route internet-bound traffic (`0.0.0.0/0`) through the Internet Gateway.
- Private application subnets route outbound internet traffic through the NAT Gateway located in the same Availability Zone.
- Database subnets do not have a default internet route.

**Security Groups**

Security Groups enforce traffic restrictions between the different application tiers:

- **ALB Security Group:** Allows inbound HTTP and HTTPS traffic on ports 80 and 443 from the internet.
- **Application Security Group:** Accepts application traffic on port 8080 exclusively from the ALB Security Group.
- **Database Security Group:** Allows PostgreSQL connections on port 5432 exclusively from the application Security Group.

Security Groups are stateful, meaning response traffic is automatically permitted for established connections.

**Network ACLs**

Network ACLs provide an additional security layer at the subnet level. Unlike Security Groups, they are stateless and require explicit inbound and outbound rules.

---

## High Availability and Scalability

The architecture is designed to maintain application availability while dynamically adapting to changes in workload demand.

### Multi-AZ Deployment

Application resources are distributed across two Availability Zones to reduce the impact of infrastructure failures.

- The Application Load Balancer operates across both AZs.
- The Auto Scaling Group distributes EC2 instances across the configured application subnets.
- Amazon RDS maintains a synchronous standby database in a separate Availability Zone.

If one Availability Zone becomes unavailable, the remaining infrastructure can continue serving application requests.

### Automatic Scaling

The EC2 Auto Scaling Group manages the application's compute capacity.

A Launch Template defines the configuration used to provision EC2 instances, including:

- Amazon Machine Image (AMI).
- EC2 instance type.
- Security Group configuration.
- IAM instance profile.
- User data scripts for application initialization.

A target-tracking scaling policy monitors a selected CloudWatch metric and adjusts the number of running instances to maintain the configured target value.

This allows the infrastructure to scale out when demand increases and scale in when demand decreases.

### Instance Health Monitoring and Recovery

The Auto Scaling Group integrates with Elastic Load Balancing health checks to monitor the condition of application instances.

When an instance becomes unhealthy, it can be terminated and automatically replaced to maintain the desired capacity.

### Database Failover

Amazon RDS Multi-AZ provides database availability through synchronous replication to a standby instance in another Availability Zone.

If the primary database becomes unavailable, RDS automatically promotes the standby instance and updates the database endpoint.

The application can reconnect using the same database endpoint without requiring changes to its database configuration.

---

## Security Groups

The following Security Groups control communication between the different infrastructure components.

| Security Group | Direction | Source / Destination | Port | Description |
|---|---|---|---|---|
| **ALB-SG** | Inbound | `0.0.0.0/0` | 80, 443 | Accepts public HTTP and HTTPS traffic. |
| **ALB-SG** | Outbound | App-SG | 8080 | Forwards application requests to EC2 instances. |
| **App-SG** | Inbound | ALB-SG | 8080 | Accepts application traffic exclusively from the ALB. |
| **App-SG** | Outbound | RDS-SG | 5432 | Allows PostgreSQL database connections. |
| **App-SG** | Outbound | `0.0.0.0/0` | 443 | Allows HTTPS access to external services and AWS APIs through the NAT Gateway. |
| **RDS-SG** | Inbound | App-SG | 5432 | Accepts PostgreSQL connections exclusively from the application tier. |
| **RDS-SG** | Outbound | None | None | No additional outbound rules are required for the described workload. |

This configuration follows a layered security approach in which each component communicates only with the resources required to perform its function.

---

## IAM Roles and Permissions

IAM provides controlled access to AWS resources and services through dedicated roles and policies.

The architecture uses the following roles and permissions:

1. **EC2 Systems Manager Role**
   - Policy: `AmazonSSMManagedInstanceCore`
   - Allows administrators to establish secure shell sessions through Systems Manager Session Manager without requiring SSH keys or a bastion host.

2. **EC2 Instance Role**
   - Policy: `CloudWatchAgentServerPolicy`
   - Allows EC2 instances to publish application logs and system metrics to Amazon CloudWatch through the CloudWatch Agent.

3. **Elastic Load Balancing Service-Linked Role**
   - Policy: `AWSElasticLoadBalancingServiceRolePolicy`
   - Allows the Elastic Load Balancing service to manage the resources and networking required for load balancing operations.

4. **Auto Scaling Service-Linked Role**
   - Role: `AWSServiceRoleForAutoScaling`
   - Allows EC2 Auto Scaling to launch and terminate instances and manage the associated resources.

5. **CloudWatch Administrative Access**
   - Policy: `CloudWatchReadOnlyAccess`
   - Provides read-only access to CloudWatch dashboards, metrics, and alarms for monitoring purposes.

---

## Application Request Flow

The following sequence describes how a request travels through the infrastructure, from the end user to the application and database.

1. **DNS Resolution:** A user accesses the application through its domain name. Amazon Route 53 resolves the domain using an alias record pointing to the application's entry point.

2. **Content Delivery:** Amazon CloudFront receives the request and serves cached static assets from the nearest edge location. Dynamic requests are forwarded to the configured origin.

3. **Web Application Protection:** AWS WAF inspects incoming HTTP requests and applies security rules to identify and block malicious traffic, including common SQL injection and cross-site scripting attempts, as well as abusive request patterns.

4. **Traffic Distribution:** The Application Load Balancer performs Layer 7 routing and distributes incoming requests across healthy EC2 instances in both Availability Zones. Target group health checks help prevent traffic from being forwarded to unhealthy instances.

5. **Application Processing:** EC2 instances belonging to the Auto Scaling Group process incoming requests within the private application subnets.

6. **Database Communication:** Application instances connect to the RDS primary database to perform read and write operations. Amazon RDS synchronously replicates database changes to the standby instance in the second Availability Zone.

7. **Outbound Connectivity:** When application instances require external connectivity for package updates, software downloads, or external API calls, traffic is routed through the NAT Gateway in their respective Availability Zone.

### Supporting Infrastructure Operations

Several AWS services operate alongside the main request flow:

- **AWS Systems Manager Session Manager:** Provides administrators with secure, auditable access to EC2 instances without exposing SSH or maintaining a bastion host.
- **Amazon CloudWatch:** Collects infrastructure metrics and application logs, monitors resource health, and triggers alarms when configured thresholds are exceeded.
- **Amazon SNS:** Distributes CloudWatch alarm notifications to subscribed endpoints, such as email addresses or phone numbers.
- **AWS IAM:** Controls access to AWS resources through dedicated roles and least-privilege permissions.

---

## Deployment Guide

The infrastructure can be deployed through the following sequence.

### 1. Build the VPC

Create an Amazon VPC across two Availability Zones with:

- Two public subnets.
- Two private application subnets.
- Two private database subnets.
- An Internet Gateway.
- One NAT Gateway per Availability Zone.
- The corresponding route tables and subnet associations.

### 2. Configure Security Groups

Create the Security Groups required by the ALB, EC2 instances, and RDS database.

Apply the inbound and outbound rules described in the Security Groups section to enforce communication restrictions between the infrastructure tiers.

### 3. Provision Amazon RDS

Deploy a PostgreSQL database using the Multi-AZ configuration.

Configure the database subnet group using the private database subnets and enable encryption and automated backups.

### 4. Create the EC2 Launch Template

Define the EC2 instance configuration through a Launch Template, including:

- AMI and instance type.
- Application Security Group.
- IAM instance profile with the required Systems Manager permissions.
- User data scripts to install and initialize the application.

### 5. Configure the Auto Scaling Group

Create an Auto Scaling Group using the Launch Template.

Configure it to distribute instances across the private application subnets in both Availability Zones.

Attach the ASG to the ALB target group and configure a target-tracking scaling policy.

### 6. Deploy the Application Load Balancer

Create an internet-facing Application Load Balancer across the two public subnets.

Configure its listeners, target group, and health checks, then associate the appropriate AWS WAF Web ACL.

### 7. Configure Amazon CloudFront

Create a CloudFront distribution and configure the Application Load Balancer as its origin.

Define the appropriate cache behaviors for static and dynamic content.

### 8. Configure Amazon Route 53

Create the required DNS record using an alias target pointing to the CloudFront distribution or the ALB, depending on the selected entry point.

### 9. Configure Monitoring and Notifications

Set up Amazon CloudWatch dashboards and alarms to monitor:

- EC2 CPU utilization.
- ALB request count.
- Unhealthy target instances.
- RDS performance and database metrics.

Create an Amazon SNS topic and configure the required notification subscriptions.

### 10. Validate Instance Administration

Verify that EC2 instances are registered with AWS Systems Manager and can be accessed through Session Manager.

Confirm that administrative access works without requiring SSH keys, an exposed port 22, or a dedicated bastion host.
