+++
title = "WorkWindow"
date = 2026-04-11T10:00:00-05:00
draft = false
description = "A planning workspace built around the time a task actually takes, with local storage and a revision-checked hosted workspace."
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
+++
WorkWindow brings the deadline, the time reserved to do the work, and the current task state into one workflow. For example, a task due Friday can have an hour booked on Wednesday without moving the Friday commitment.

## Why this matters

The dashboard, calendar, board, and projects views share one workspace. Changes to tasks and bookings show up in the views where they matter. These genuine WorkWindow screenshots use fictional example data.

{{< workspace-image "dashboard" >}}

{{< workspace-image "board" >}}

## Core capabilities

- Use the dashboard to capture work and see what is booked.
- Track tasks on the board from backlog through completion.
- Reserve time on the calendar while keeping the task’s deadline distinct.
- Review blockers, dependencies, and next actions in the project view.

## Technical snapshot

React and Vite provide the application shell. A local build without Supabase settings opens directly into a browser-backed workspace. The Vercel-hosted app uses Supabase email authentication and stores owner-scoped workspaces in Postgres. GitHub Actions runs automated checks, including tests and secret scanning.

## Optional cloud sync

The local build and the hosted app are both available paths. A configured cloud app keeps a device cache for unsynced edits. Its saves are serialized and checked against a workspace revision. A conflict pauses the save so the user can export their local draft and then load the saved workspace. Local evaluation data stays in the browser until the user explicitly exports it.

## Implementation boundaries

The hosted workspace requires an approved account. The optional OpenClaw assistant is owner-only and scoped to one project. It can draft a proposal, while WorkWindow handles the signed-in review and commits the exact approved change with a receipt.

## Trust and Policies

[Source and setup guide](https://github.com/acanave/WorkWindow) · [Security policy](https://github.com/acanave/WorkWindow/blob/main/SECURITY.md) · [Privacy notice](https://github.com/acanave/WorkWindow/blob/main/PRIVACY.md) · [Contribution notes](https://github.com/acanave/WorkWindow/blob/main/CONTRIBUTING.md)

## Takeaway

The main design choice was to keep the planning workflow coherent across views and preserve a person’s local work when a cloud save conflicts.
