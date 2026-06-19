# aws-cloudwatch-monitoring-alarm

Implemented AWS CloudWatch monitoring for an Amazon EC2 instance by tracking CPU utilization metrics and configuring automated SNS email notifications for high CPU usage events. This project demonstrates hands-on experience with AWS monitoring, observability, alerting, and proactive infrastructure management.

##  Project Overview

Implemented monitoring for an Amazon EC2 instance using AWS CloudWatch. Created a CloudWatch Alarm to monitor CPU utilization and configured Amazon SNS to send email notifications when the CPU threshold is exceeded.

## AWS Services Used

* Amazon EC2
* Amazon CloudWatch
* Amazon SNS (Simple Notification Service)

## Project Objectives

* Monitor EC2 performance metrics
* Track CPU utilization in real time
* Configure automated alerts
* Understand AWS observability and monitoring

## Steps Followed

1. Launched and connected to an EC2 instance
2. Opened CloudWatch Metrics
3. Viewed EC2 CPUUtilization metric
4. Generated CPU load from the EC2 instance
5. Created a CloudWatch Alarm
6. Configured threshold for CPU utilization
7. Created an SNS topic
8. Subscribed an email endpoint
9. Confirmed SNS subscription
10. Successfully activated monitoring and alerting

## Alarm Configuration

* Metric: CPUUtilization
* Threshold: Greater than 70%
* Evaluation Period: Default
* Notification Service: Amazon SNS

## Outcome

Successfully monitored EC2 performance using CloudWatch and configured automated email notifications for high CPU utilization events.

## Key Learnings

* AWS CloudWatch Metrics
* CloudWatch Alarms
* Amazon SNS Notifications
* EC2 Monitoring
* Performance Observability
* Cloud Operations Fundamentals
