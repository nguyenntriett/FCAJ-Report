---
title: "Week 3 Worklog"
date: 2026-11-28
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---


### Week 3 Objectives:

* Build a foundational multi-AZ VPC design with public and private subnets.
* Practice routing and traffic controls, including Internet Gateway, NAT Gateway, route tables, NACLs, and Security Groups.
* Explore private connectivity, DNS routing, and content delivery with VPC Peering, Route 53, and CloudFront.

### Period

**28/09/2026 – 04/10/2026** 

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | Planned CIDR blocks and created a custom VPC spanning two Availability Zones, with public and private subnets. | 28/09/2026 | 28/09/2026 | [Amazon VPC user guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) |
| Tue | Attached an Internet Gateway, placed a NAT Gateway in a public subnet, and configured public and private route tables. | 29/09/2026 | 29/09/2026 | [VPC route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html) |
| Wed | Reviewed stateless Network ACLs and stateful Security Groups, then checked how their ingress and egress rules isolate subnet and instance traffic. | 30/09/2026 | 30/09/2026 | [Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html) and [Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html) |
| Thu | Configured VPC Peering between two isolated VPCs, added routes to their route tables, and tested private IP connectivity. | 01/10/2026 | 01/10/2026 | [VPC Peering](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html) |
| Fri | Compared Simple, Weighted, and Latency-based Route 53 routing policies and configured a CloudFront distribution for edge caching. | 02/10/2026 | 02/10/2026 | [Route 53 routing policies](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html) and [CloudFront introduction](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) |

### Week 3 Achievements:

* Designed a VPC layout across two Availability Zones with separate public and private subnets.
* Practiced controlling traffic with gateways, route tables, NACLs, and Security Groups.
* Explored private VPC connectivity, DNS routing choices, and CloudFront edge caching.

