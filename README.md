# EC2 Auto Start/Stop Scheduler (AWS Lambda + CloudWatch)

This project demonstrates automatic scheduling of EC2 instances using AWS Lambda and Amazon CloudWatch Events to reduce infrastructure costs.

## Overview
- Developed AWS Lambda functions to start and stop EC2 instances automatically
- Configured CloudWatch Events (EventBridge) rules to trigger Lambda on a defined schedule
- Automated EC2 shutdown during non-working hours and startup during business hours
- Reduced unnecessary EC2 running time and associated costs

## Technologies Used
- AWS EC2
- AWS Lambda
- Amazon CloudWatch (EventBridge)
- AWS Management Console

## Use Case
- Cost optimization by scheduling EC2 uptime
- Eliminating manual instance management
- Suitable for non-production or development environments

## Note
This project was implemented using AWS Console configurations to demonstrate serverless automation and scheduling.
