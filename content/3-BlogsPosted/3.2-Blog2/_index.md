---
title: "Blog 2"
date: 2026-10-15
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

## Why Should a Database Be Placed in a Private Subnet Instead of Exposing Port 5432 to the Internet?

While practicing the deployment of a Microservices system on AWS, I learned how to protect PostgreSQL using **VPC, Private Subnet, and Security Group**.

Previously, I thought placing a database in a Private Subnet was enough to keep it secure. However, Private Subnets and Security Groups serve different purposes.

## 1. What Does a Private Subnet Protect?

A Private Subnet is typically configured without a direct route to an Internet Gateway.

This helps prevent resources inside the subnet from being directly accessible from the Internet.

However, a Private Subnet does not automatically control all connections between resources within a VPC.

## 2. How Does a Security Group Work?

A Security Group acts as a virtual firewall at the resource level, controlling Inbound and Outbound traffic.

For example, PostgreSQL uses TCP port `5432`.

Instead of configuring:

`TCP 5432 → 0.0.0.0/0`

I configured:

`TCP 5432 → Application/Cluster Security Group`

This means the rule only allows connections from resources associated with the specified Security Group, rather than allowing access from any IPv4 address.

## 3. Why Reference a Security Group Instead of an IP Address?

In a Cloud environment, workload IP addresses may change when resources are recreated or scaled.

Referencing a Security Group allows access permissions to be managed based on groups of resources instead of manually updating IP address lists.

This is also a way to apply the **Principle of Least Privilege – granting only the permissions that are truly necessary**.

## Key Takeaways

A Private Subnet provides network isolation, while a Security Group controls which connections are allowed.

Combining both creates multiple layers of protection for the database.

Of course, Security Groups do not replace PostgreSQL authentication, connection encryption, or other essential security measures.

![AWS RDS inside Private Subnet](/fcj-workshop-ridenow/images/3-BlogsPosted/3.2-Blog2/subnet.png)
### Post link
[Why Should Databases Be Placed in Private Subnets and Port 5432 Not Be Exposed to the Internet?](https://www.facebook.com/groups/awsstudygroupfcj/posts/2353494158748876/)
