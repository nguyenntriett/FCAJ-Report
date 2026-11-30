---
title: "Week 4 Worklog"
date: 2026-11-28
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* Launch and secure Linux and Windows EC2 instances, including access controls and IMDSv2.
* Practice persistent storage and image management with EBS volumes, snapshots, and custom AMIs.
* Deploy a load-balanced EC2 web tier and verify Auto Scaling behavior.

### Period

**05/10/2026 – 11/10/2026** · Team **Rito3077** · Project **SecureLearn**

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | Launched Linux and Windows EC2 instances, configured SSH key pairs and Security Group rules, and verified that the instances use IMDSv2. | 05/10/2026 | 05/10/2026 | [EC2 instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Instances.html) and [Instance Metadata Service](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html) |
| Tue | Created and attached EBS volumes, formatted them for use by the instances, took point-in-time snapshots, and created a custom AMI. | 06/10/2026 | 06/10/2026 | [Amazon EBS volumes](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes.html), [snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html), and [AMIs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html) |
| Wed | Deployed an Application Load Balancer with target groups and health checks across multiple Availability Zones. | 07/10/2026 | 07/10/2026 | [Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) and [target group health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html) |
| Thu | Created a Launch Template and Auto Scaling Group, then configured a target-tracking policy based on average CPU utilization. | 08/10/2026 | 08/10/2026 | [EC2 Auto Scaling Launch Templates](https://docs.aws.amazon.com/autoscaling/ec2/userguide/launch-templates.html) and [target tracking](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html) |
| Fri | Stress-tested the EC2 web tier and checked that the Auto Scaling Group scaled out and in as demand changed and replaced an unhealthy instance. | 09/10/2026 | 09/10/2026 | [EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html) |

### Week 4 Achievements:

* Practiced launching and securing Linux and Windows EC2 instances, including verifying IMDSv2.
* Created EBS storage and snapshots, and prepared a reusable custom AMI.
* Configured an ALB and an Auto Scaling Group, then observed health checks and scaling behavior during a load test.

