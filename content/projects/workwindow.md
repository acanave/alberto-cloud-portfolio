+++
title = "WorkWindow"
date = 2026-04-11T10:00:00-05:00
draft = false
description = "A planning app I built to see when work is due, when I have time to do it, and what’s still in progress."
summary = "Local-first planning workspace for scheduling, execution, and workload visibility."
image = "/images/projects/workwindow-current-board.png"
hideFeaturedImage = true
layout = "workspace-case"
classification = "Independent engineering project"
showInHome = true
toc = true
tags = ["React", "Vite", "Local-First", "Kanban", "Calendar", "Supabase", "Dependencies", "Risk"]
badges = ["React", "Vite", "Local-First", "Kanban", "Calendar", "Supabase"]
[[links]]
icon = "fab fa-github"
url = "https://github.com/acanave/WorkWindow"
[caseStudy]
kind = "Personal tool · Planning application"
related = "/projects/openclaw"
[[caseStudy.facts]]
label = "Application"
value = "React · Vite"
[[caseStudy.facts]]
label = "Hosted workspace"
value = "Vercel · Supabase · Postgres"
[[caseStudy.facts]]
label = "Delivery checks"
value = "GitHub Actions · Browser checks · Gitleaks"
+++
## A deadline and time to do the work {#why-this-matters}

I built WorkWindow to give tasks a deadline, an estimate, and a place on my calendar.

{{< workwindow-planning-example >}}

## One workspace, four views {#core-capabilities}

Open any screenshot for a closer look. All examples use fictional data.

{{< workwindow-case-gallery >}}

## How it’s built {#technical-snapshot}

**Local evaluation** saves to the browser. **Hosted WorkWindow** requires an approved account, uses Supabase email sign-in, and stores each user’s workspace in Postgres. Both run the same React and Vite interface.

## What happens when saves conflict {#optional-cloud-sync}

{{< workwindow-save-flow >}}

## A person approves task changes {#implementation-boundaries}

For one authorized project, the [optional OpenClaw assistant]({{< relref "openclaw.md#workwindow-assistant" >}}) drafts a change. I review the exact proposal in WorkWindow. Approval saves the task change and its receipt together.

## What I verified {#takeaway}

- **CI.** GitHub Actions runs unit, browser, and automated accessibility checks, plus Gitleaks secret scanning.
- **Hosted release.** I checked sign-in, task edits, calendar display, and persistence after a reload. [October 25 release verification](https://github.com/acanave/WorkWindow/blob/main/docs/REDESIGNED-RELEASE.md#release-verification)

## Source and policies {#trust-and-policies}

[GitHub repository](https://github.com/acanave/WorkWindow) · [Security policy](https://github.com/acanave/WorkWindow/blob/main/SECURITY.md) · [Privacy notice](https://github.com/acanave/WorkWindow/blob/main/PRIVACY.md) · [Contribution notes](https://github.com/acanave/WorkWindow/blob/main/CONTRIBUTING.md)
