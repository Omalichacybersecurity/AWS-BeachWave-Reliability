# AWS-BeachWave-Reliability
# Improving Web Reliability with AWS Labs

# Repository Description

This repository documents my hands-on work with AWS SimuLearn, where I tackled a simulated business scenario for the web team managing a "Beach Wave Conditions" page.

The challenge: improve the reliability of the beach conditions website by designing and deploying a fault-tolerant solution on AWS.

This project demonstrates how I:

Designed a highly available and resilient web architecture

Implemented the solution using AWS core services

Gained experience in soft skills (customer interaction, problem-solving) through SimuLearn’s AI-powered conversations

# Scenario

The web team requested a solution to ensure their Beach Wave Conditions Page stays highly available and resilient, even during heavy traffic or outages.

I worked through this challenge in two phases:

Customer Consultation (Simulated with AI) – Designing and justifying the architecture.

Hands-On AWS Lab – Building and validating the solution in the AWS Management Console.

# Step 1: Understanding the Requirements

The fictional customer (web team) explained their problem:

The website often goes down during peak traffic hours.

They want minimal downtime and faster recovery.

They need a cost-effective solution that is also scalable.

✔ My interpretation: The solution must focus on high availability, load distribution, and recovery mechanisms.

# Step 2: Designing the Solution

I proposed the following AWS architecture:

Amazon S3 (Static Website Hosting) → To host static assets (HTML, CSS, images).

Amazon EC2 with Auto Scaling Group → To run dynamic application servers.

Elastic Load Balancer (ELB) → To distribute incoming traffic across healthy EC2 instances.

Amazon CloudFront (CDN) → To cache and serve content globally for better reliability and speed.

Amazon RDS (Multi-AZ) → For a fault-tolerant, relational database backend.

Amazon Route 53 → DNS failover to reroute traffic if primary endpoints fail.

CloudWatch Monitoring & Alarms → To detect downtime and trigger scaling policies.

# Why this design?

Redundancy across multiple AZs improves resilience.

Auto Scaling ensures reliability during traffic spikes.

CDN + Load Balancer ensure faster content delivery and failover.

# Step 3: Building the Solution (Hands-On AWS Lab)

Within the live AWS Console environment provided by SimuLearn, I implemented the solution:

Created S3 Bucket → Enabled static website hosting for content.

Launched EC2 Auto Scaling Group → Configured health checks and scaling policies.

Configured Elastic Load Balancer → Routed HTTP traffic to healthy EC2 instances.

Set up CloudFront → Connected to S3 + ELB for global content delivery.

Deployed Amazon RDS (Multi-AZ) → Set up primary + standby database nodes.

Configured Route 53 → Implemented health checks and failover routing policy.

Enabled CloudWatch Alarms → Auto scale EC2 instances when CPU > 70% for 5 min.

Example CLI Snippet (Create Auto Scaling Group):

aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name beachwave-asg \
  --launch-template LaunchTemplateId=lt-1234567890abcdef \
  --min-size 2 --max-size 6 --desired-capacity 2 \
  --vpc-zone-identifier subnet-123abc,subnet-456def


# Result:
The Beach Wave Conditions page became highly available, fault-tolerant, and globally accessible.

⚙# Step 4: SimuLearn – AI-Powered Consultation

Before implementation, I engaged in a conversation simulation with an AI customer:

Explained trade-offs between cost and redundancy

Justified use of multi-AZ deployments for reliability

Discussed future scaling options for seasonal spikes

An AI Quiz Agent then evaluated my responses, giving feedback on clarity and technical depth.

# Why this matters:
This lab didn’t just test technical ability — it strengthened soft skills like communication, consulting, and real-time problem solving.

# Step 5: Validation

Load test simulation showed successful traffic distribution via ELB + Auto Scaling.

Failover test confirmed Route 53 redirected users when the primary instance failed.

Monitoring alerts triggered scaling as expected.


Extend solution with disaster recovery across regions.
