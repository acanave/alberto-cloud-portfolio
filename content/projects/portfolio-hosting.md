+++
title = "Portfolio hosting"
description = "A reproducible static delivery path using GitHub, Hugo, AWS Amplify, and Route 53."
layout = "workspace-case"
classification = "Independent engineering project"
+++

## Source to site

{{< portfolio-delivery >}}

Amplify pulls the production branch from GitHub and runs the documented Hugo build. Hugo generates the static HTML, styles, and assets that Amplify publishes to the existing domain.

The portfolio has no application server or database of its own. That keeps the delivery path short and makes it possible to inspect the generated files before a release.

## Change the presentation while keeping URLs stable

The Engineering Workspace homepage uses a site-level layout and stylesheet. The vendored Hugo theme still supports the other site pages. Existing project URLs and the static Canave Assistant information, privacy, and terms routes are part of the delivery contract. Keeping those routes intact lets the homepage evolve without breaking links already shared elsewhere.

## Review before release

A local Hugo build exercises the same source-to-static-output path. I use that output to check route continuity, asset references, and desktop and mobile behavior before any production change.

[View the portfolio source and build notes](https://github.com/acanave/alberto-cloud-portfolio)
