---
title: "Blog 1"
date: 2026-09-17
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

## Amazon ElastiCache for Valkey - More Than Just a Cache: How to Use It and When

If someone asked you, "What is Redis used for?", most of us would probably answer:

> "For caching."

That answer is correct, but incomplete. While building a ride-hailing system based on microservices on AWS, our team used **Amazon ElastiCache for Valkey** for five different jobs, and caching turned out to be the smallest one.

In this post, I will introduce what ElastiCache for Valkey is, its most common uses, and most importantly, **when to use it and when not to**.

### What is Valkey? What is ElastiCache?

**Valkey** is an open-source, in-memory key-value data store, developed by the community under the Linux Foundation. Valkey was created in 2024 as a fork of Redis, after Redis changed its license.

The most important thing to know: **Valkey is compatible with the Redis protocol**. Redis client libraries and commands such as `SET`, `GET`, `GEOSEARCH`, `XADD`... all work without changing your code.

**Amazon ElastiCache** is a managed AWS service for running in-memory data stores. Instead of installing Valkey on EC2 yourself, patching it, and configuring replication and failover, AWS takes care of that for you. ElastiCache currently supports three engines: Valkey, Redis OSS, and Memcached.

Why choose Valkey over Redis OSS on ElastiCache?

* **Cheaper.** According to AWS, ElastiCache for Valkey is priced lower than Redis OSS (about 20% lower for node-based and 33% lower for serverless).
* **Compatible.** Moving from Redis to Valkey requires almost no code changes. In our project, we only had to change the environment variable that points to the new endpoint.
* **Truly open source**, with contributions from many cloud providers.

### Ways to Use Valkey

Valkey does not just store key-value pairs. It offers many data structures, and each one solves a different problem. Below are the five ways our team used it in the project.

![One Amazon ElastiCache for Valkey cluster, five roles](/fcj-workshop-ridenow/images/3-BlogsPosted/3.1-Blog1/valkey-five-roles.png)

*Figure 1. The five roles of Valkey in our project.*

#### 1. Cache-aside: the most familiar pattern

The application reads data from the cache first. If it is not there (a cache miss), the application reads from the database and then writes the result to the cache with an expiration time (TTL). When the data changes, the key is deleted from the cache.

```
GET driver:profile:42                         # try reading from the cache
SET driver:profile:42 "{...}" EX 300          # cache miss -> write it back, expires after 300 seconds
DEL driver:profile:42                         # data changed -> delete the cache entry
```

Example in the project: driver profiles are read very often but rarely change, so they are cached.

#### 2. Primary store for temporary data

Some data does not need to live in a database, for example the **driver's current location**. This data changes every few seconds and is only valuable for a short time. Writing it to Postgres would create heavy load with no benefit.

The solution is to store it directly in Valkey with a TTL. If the data is lost, the driver app simply sends a new location.

#### 3. GEO: location-based search

Valkey has a built-in spatial index. The problem "find drivers within 3 km of the pickup point" takes just two commands:

```
GEOADD drivers:geo 106.70 10.77 driver:42
GEOSEARCH drivers:geo FROMLONLAT 106.69 10.78 BYRADIUS 3 km ASC COUNT 5
```

Everything stays in memory, so it is very fast, and you do not need a database with spatial support.

#### 4. Pub/Sub: real-time broadcasting

One side `PUBLISH`es a message to a channel, and everyone who `SUBSCRIBE`s to that channel receives it immediately. Our team uses Pub/Sub to push the driver's location to the passenger who is following the trip.

An important note: **Pub/Sub is not a queue**. It is fire-and-forget: if the receiver is down, the message is lost forever. It is not stored and not retried. That is acceptable for GPS positions (a new position replaces the old one), but it must never be used for payments.

#### 5. Streams: a log with consumer groups

A stream is like an append-only log. Unlike Pub/Sub, the data is **kept** until it is acknowledged as processed.

```
XADD driver-locations MAXLEN ~ 10000 * driverId 42 lat 10.77 lon 106.70
XREADGROUP GROUP matching worker-1 COUNT 10 STREAMS driver-locations >
XACK driver-locations matching <entry-id>
```

With a **consumer group**, each entry is delivered to only one consumer. If a consumer dies midway, an entry that has not been acknowledged can be picked up by another consumer. In our project, we move an entry to a dead-letter stream after 5 failed processing attempts.

A stream is the middle ground: more durable than Pub/Sub, yet lighter and cheaper than SQS when the data arrives at a very high rate.

### When to Use It and When Not To

This is the part I find most valuable after the project. Valkey is very powerful, but it is not the tool for every problem.

| Need | Use | Do not use |
|---|---|---|
| Reduce read load for data that is read often and rarely changes | Valkey (cache-aside) | Caching everything "just in case" |
| Temporary data that changes constantly and can be lost | Valkey (with TTL) | Postgres / RDS |
| Location search, leaderboards | Valkey (GEO, sorted set) | Scanning the whole table in the database |
| Pushing real-time updates where loss is acceptable | Valkey Pub/Sub | SQS |
| High-rate updates that must not be missed | Valkey Streams | Pub/Sub (messages are lost when the consumer is down) |
| Work that must be processed reliably, with retries | Amazon SQS (+ DLQ) | Valkey Pub/Sub |
| One event, many receivers | Amazon SNS -> SQS | Valkey Pub/Sub |
| Data that must be stored durably for the long term | RDS / Aurora / DynamoDB | Valkey |

For caching, our team set a simple rule. Only cache when **all three** of the following are true:

* The data is read far more often than it changes.
* The application tolerates stale data within the TTL.
* It is a read path that is genuinely slow and has been measured.

Otherwise, the default is **do not cache**. For example, our team does not cache trip status, because reading a stale status could let two drivers accept the same trip.

### Cost and Security Notes

* **Node-based clusters are billed by the hour** from the moment they are created, even when there is no traffic. If you are only practicing, delete the cluster when you are done.
* **Always place it in a private subnet** and restrict the security group to specific sources.

![A dedicated security group for Valkey](/fcj-workshop-ridenow/images/3-BlogsPosted/3.1-Blog1/valkey-security-group.png)

*Figure 2. Attaching a dedicated security group to Valkey (`ridenow-prod-redis-sg`), separate from the EKS cluster's security group.*
* **Think about backups.** If the data is only temporary state that can be recreated, you can turn off automatic backups to save cost. If Valkey holds important data, turn them on.
* **Run it locally first.** Because it is compatible with the Redis protocol, you can develop with a `valkey/valkey` container in Docker, then point to ElastiCache at deployment time without changing your code.

### Conclusion

Before this project, I only knew Redis as a caching layer. After using ElastiCache for Valkey, I realized its real value lies in its data structures: GEO, Pub/Sub, and Streams. They solve many problems without needing additional services.

But the biggest lesson was knowing **when not to use it**. Valkey is for fast, temporary data, SQS and SNS are for events that must not be lost, and databases are for data that needs to be durable. When each tool does exactly one job, the system becomes simpler and easier to operate.

I hope this post gives you one more option when designing systems on AWS.

### References

* [What is Amazon ElastiCache? - AWS Documentation](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html)
* [Amazon ElastiCache Pricing](https://aws.amazon.com/elasticache/pricing/)
* [Valkey](https://valkey.io/)
* [Valkey Pub/Sub](https://valkey.io/topics/pubsub/)
* [Introduction to Valkey Streams](https://valkey.io/topics/streams-intro/)
* [GEOSEARCH - Valkey commands](https://valkey.io/commands/geosearch/)

### Post link

[Amazon ElastiCache for Valkey - More Than Just a Cache: How to Use It and When](https://web.facebook.com/groups/awsstudygroupfcj/permalink/2353377138760578/?rdid=jg1IPNKFI0uo3t6P#)
