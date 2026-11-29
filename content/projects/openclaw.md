+++
title = "OpenClaw"
description = "A personal platform for running two owner-only Telegram assistants on AWS, with scoped tools, scheduled jobs, and a review step before task changes."
layout = "workspace-case"
classification = "Independent engineering project"
toc = true
+++

## The platform problem

I wanted a single environment for two everyday workflows. One assistant helps with job research, résumé preparation, and follow-up. The other helps me plan work and propose task changes in WorkWindow. Sharing a gateway keeps the operational footprint small. Giving each assistant its own tools and credentials keeps their responsibilities clear.

{{< assistant-architecture >}}

## AWS infrastructure and runtime

A Linux EC2 host runs a version-pinned OpenClaw image in Docker. Persistent encrypted storage holds the gateway’s operational state across container replacements. CloudFormation records the infrastructure. The container runs as a non-root user with a read-only root filesystem and a memory limit. The gateway listens on loopback. Administrative maintenance uses temporary AWS credentials and an MFA-gated role.

The two assistants use separate owner-only Telegram accounts. The Gmail collector has read-only access, and the résumé worker uses separately scoped credentials. WorkWindow’s authenticated review screen controls task writes. Model access uses an existing ChatGPT subscription without a paid API fallback. These boundaries let me review the data access and side effects of each workflow independently.

## Job Applying Aid

Job Applying Aid began as an independent Python prototype for parsing listings, producing reviewable résumé artifacts, and tracking applications in a local SQLite workflow. It also explored an AWS scaffold. The workflow I operate through OpenClaw uses Google Workspace for alerts, versioned drafts, and confirmed application tracking.

- **Discovery.** A daily host timer reads a bounded set of relevant Gmail alerts and sends a digest to the owner in Telegram.
- **Research and drafting.** On request, the assistant researches a listing and drafts evidence-based résumé changes. Drive stores versioned drafts for review. Approval creates separate final copies.
- **Tracking.** The owner confirms that an application was submitted before the assistant records it in Sheets.
- **Follow-up.** A separate host timer checks for due actions. Routine checks run without a model call. Delivery receipts help suppress repeat reminders when a previous send has an uncertain outcome.

The résumé pipeline ends with a reviewed document for the owner to use. Application submission remains a manual step.

## WorkWindow assistant

The second Telegram assistant reads the authorized project to suggest priorities and draft time blocks. Planning suggestions stay in chat until the owner decides what to act on. For a supported task change, the assistant opens an exact proposal in WorkWindow.

1. The owner signs in and reviews the project, task, and proposed fields.
2. Approval checks the proposal’s validity and the workspace revision.
3. The task change and its receipt commit together, so retrying the same approval applies the change once.

An expired proposal or an intervening workspace edit requires a fresh proposal. This workflow was exercised with an owner-approved create request that recorded one new task and its matching receipt. [Public WorkWindow integration notes](https://github.com/acanave/WorkWindow#optional-telegram-assistant)

## Maintenance and release

Before a gateway change, I check host and runtime state, verify the candidate against the pinned image, and test with isolated fixtures. The maintenance sequence includes preserving configuration and state, preparing rollback, and verifying the existing assistant alongside new behavior.

A digest-time memory failure exposed the risk of putting two assistants on a single host. The response was to revisit the container’s memory budget and keep scheduled inputs bounded. A later gateway change restored job workspace resolution. Scheduled digest delivery after that change was still awaiting confirmation in the recorded November 24 maintenance notes. The daily digest and due-action check are configured schedules, with separate acceptance checks for their outcomes.
