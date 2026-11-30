+++
title = "OpenClaw"
description = "I set up a personal AWS platform for two private Telegram assistants that help me manage my job search and plan work."
layout = "workspace-case"
classification = "Independent engineering project"
toc = true
[caseStudy]
kind = "Personal tool · Platform engineering"
titleAccent = "on AWS"
related = "/projects/workwindow"
[[caseStudy.facts]]
label = "Host"
value = "AWS EC2 · Linux · Docker"
[[caseStudy.facts]]
label = "Infrastructure & maintenance"
value = "CloudFormation · IAM · SSM · MFA"
[[caseStudy.facts]]
label = "Workflows"
value = "Telegram · Google Workspace · WorkWindow"
+++

## The platform problem

I wanted to handle two recurring workflows from Telegram. One assistant helps with job research, résumé drafts, and follow-ups. The other helps me plan work and draft task changes in WorkWindow. I chose one gateway to keep the host footprint small and gave each assistant separate tools and credentials.

{{< assistant-architecture >}}

## AWS infrastructure and runtime

A Linux EC2 host runs a version-pinned OpenClaw image in Docker. Persistent encrypted storage holds the gateway’s operational state across container replacements. CloudFormation records the infrastructure. The container runs as a non-root user with a read-only root filesystem and a memory limit. The gateway listens on loopback. I use AWS Systems Manager for host maintenance with temporary credentials and an MFA-gated IAM role.

The two assistants use separate owner-only Telegram accounts. The Gmail collector has read-only access, and the résumé worker uses separately scoped credentials. WorkWindow’s authenticated review screen controls task writes. Model access is bounded, and routine follow-up checks run without a model call. These boundaries let me review the data access and side effects of each workflow independently.

## Job Applying Aid

Job Applying Aid began as an independent Python prototype for parsing listings, producing reviewable résumé artifacts, and tracking applications in a local SQLite workflow. It also explored an AWS scaffold. The AWS-hosted workflow uses Google Workspace for alerts, versioned drafts, and confirmed application tracking. Systemd timers schedule the routine checks, and Python and Node.js support the workflow tooling.

- **Discovery.** A daily host timer is configured to read a limited set of relevant Gmail alerts and compile a Telegram digest.
- **Research and drafting.** On request, the assistant researches a listing and drafts evidence-based résumé changes. Drive stores versioned drafts for review. Approval creates separate final copies.
- **Tracking.** The owner confirms that an application was submitted before the assistant records it in Sheets.
- **Follow-up.** A separate host timer checks for due actions. Routine checks run without a model call. Delivery receipts help suppress repeat reminders when a previous send has an uncertain outcome.

The résumé pipeline ends with a reviewed document for the owner to use. Application submission remains a manual step.

## WorkWindow assistant

The second Telegram assistant reads the authorized project to suggest priorities and draft time blocks. Planning suggestions stay in chat until the owner decides what to act on. For a supported task change, the assistant opens an exact proposal in WorkWindow.

1. The owner signs in and reviews the project, task, and proposed fields.
2. Approval checks the proposal’s validity and the workspace revision.
3. The task change and its receipt commit together, so retrying the same approval applies the change once.

An expired proposal or an intervening workspace edit requires a fresh proposal. In a recorded check, one owner-approved create request produced one new task and its matching receipt. [Public WorkWindow integration notes](https://github.com/acanave/WorkWindow#optional-telegram-assistant)

## Maintenance and release

Before a gateway change, I check host and runtime state, verify the candidate against the pinned image, and test with isolated fixtures. The maintenance sequence includes preserving configuration and state, preparing rollback, and verifying the existing assistant alongside new behavior.

A memory failure during a digest run exposed a tradeoff of the shared host. I revisited the container’s memory budget and limited the amount of material the scheduled workflow could process at once. A later gateway change restored access to the job workspace.

**Verification through November 24, 2026.** The maintenance notes documented restored workspace access. Post-update delivery of the scheduled digest was still awaiting confirmation. I track the digest and follow-up checks separately so that a configured timer and a verified delivery each have their own evidence.
