---
title: "Week 3 Worklog"
date: 2026-10-26
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* Contribute to a code structure and workflow that let the team work in parallel.
* Coordinate with teammates on API contracts, events and database ownership.
* Get my service running locally and help validate it as part of the full system.

| Day | Task | Start Date | Completion Date | Reference Material |
| :-: | :--- | :----------: | :-------------: | :--- |
| 2 | - Get familiar with the repository layout and contribute to documenting the branch and pull request workflow. <br> - Add to the short guide on how each service should be structured. | 26/10/2026 | 26/10/2026 | |
| 3 | - Work with teammates to clarify the API contracts between the frontend and services. <br> - Align on event names and the data each event carries. | 27/10/2026 | 27/10/2026 | |
| 4 | - Document the service database schemas in the shared DBML file. <br> - Review data ownership and schema boundaries with teammates. | 28/10/2026 | 28/10/2026 | [DBML](https://dbml.dbdiagram.io/docs/) |
| 5 | - Contribute to the Docker Compose setup for PostgreSQL, Valkey and LocalStack to simulate SNS and SQS. <br> - Test my service in a container and help teammates troubleshoot startup issues. | 29/10/2026 | 29/10/2026 | [Docker Compose](https://docs.docker.com/compose/) <br> [LocalStack](https://docs.localstack.cloud/) |
| 6 | - Review pull requests related to the work I contributed. <br> - Join the first full local run and help note and troubleshoot issues. | 30/10/2026 | 30/10/2026 | |

### Week 3 Achievements:

&emsp;◉ Monday:
<br>&emsp;&emsp;○ I contributed to the branch and pull request workflow. Keeping changes small made collaboration and merging easier.

&emsp;◉ Tuesday:
<br>&emsp;&emsp;○ Clarifying the contracts with the team helped us build connected services in parallel instead of waiting on each other.

&emsp;◉ Wednesday:
<br>&emsp;&emsp;○ We documented the schemas in one shared file and reviewed data ownership together. The review surfaced two services that were planning to read each other's tables.

&emsp;◉ Thursday:
<br>&emsp;&emsp;○ I tested the local setup with LocalStack, which let us check the event flow without using AWS resources.

&emsp;◉ Friday:
<br>&emsp;&emsp;○ During our first full local run, three services failed to start because of incorrect environment variables. I helped check and document the required values so the team could get them running.