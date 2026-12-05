---
layout: default
title: Articles
description: "Real-world case studies on building software with coding agents: what I delegate, where agents fail, how I verify the work. Android and beyond."
lang: en
locale: en_US
translation_key: articles
permalink: /en/articles/
nav_order: 1
---

# Articles

Real-world engineering case studies about building software with coding agents: what I delegate, where agents fail, how I verify their work, and what remains the engineer's responsibility.

Original articles in Russian: [Статьи]({{ '/articles/' | relative_url }}).

## Agents Can Lie. Checks Don’t.

How I turn architecture review feedback into executable rules that a coding agent can run through MCP and CI can enforce with the same CLI.

[Read the article]({{ '/en/articles/architecture-check-mcp/' | relative_url }}){: .btn .btn-blue }

[architecture-check-mcp on GitHub](https://github.com/hram/architecture-check-mcp)

## The MCP tools I use

A growing reference for work, side projects, hobbies, and family tasks, with examples and links to open-source repositories.

[Read the article]({{ '/en/articles/mcp-overview/' | relative_url }}){: .btn .btn-blue }

## How I stopped reviewing every draft of a Remotion video

How I use my Remotion MCP App fork to let the agent spot and fix visual issues frame by frame before handing me the MP4 it has reviewed.

[Read the article]({{ '/en/articles/remotion-mcp-app/' | relative_url }}){: .btn .btn-blue }

[Remotion MCP App fork](https://github.com/hram/remotion-mcp-app)

## I wanted to try SolidCraft. I ended up porting my CAD project in nine minutes

How Codex built a second CAD version of the Androsaur motorized phone stand in SolidCraft and checked it against the original build123d model.

[Read the article]({{ '/en/articles/androsaur-stand-solidcraft/' | relative_url }}){: .btn .btn-blue }

[Androsaur Stand project](https://github.com/androsaurs/androsaur-stand)

## From STL to BREP: How an AI Agent Learned to Recover Geometry, Not Just Stitch Triangles

The `convert_mesh_to_brep` tool for FreeCAD MCP recovers planes and cylinders from STL instead of leaving faceted surfaces: 2884 triangles → 31 faces. Results on six parts, the limits, and a request for an STL that breaks it.

[Read the article]({{ '/en/articles/freecad-mcp-mesh-to-brep/' | relative_url }}){: .btn .btn-blue }

[freecad-mcp project](https://github.com/hram/freecad-mcp)

## When an AI Agent Stopped Just Writing Code and Started Testing the Whole System

ESP32, an Android tablet and a Kotlin BFF became a single test bench:
controlled Bluetooth failures, recording recovery and uploads to the server.
Long runs, discovered bugs and the limits of the results.

[Read the article]({{ '/en/articles/esp32-android-audio-badge/' | relative_url }}){: .btn .btn-blue }

## The agent could move parts but couldn't assemble a mechanism

How I extended FreeCAD MCP after an hour and a half of assembling through chat:
Claude and Codex each assembled the pan-tilt on their own, yet the geometry
checks missed the swapped side plates. An analysis based on logs, models and
measurements.

[Read the article]({{ '/en/articles/freecad-mcp/' | relative_url }}){: .btn .btn-blue }

[freecad-mcp project](https://github.com/hram/freecad-mcp)

## Don't write the prompt. Get interviewed.

I asked Codex to interview me instead of writing a spec: an hour of questions about a phone-based document camera, then the agent built the app and wired it into PaperLedger.

[Read the article]({{ '/en/articles/mobile-ledger/' | relative_url }}){: .btn .btn-blue }

## My Git Flow, Part 3: I Stopped Painting Cells in Confluence, the Release Stage Is Now Computed by a Portal and an MCP

How a release stage is computed from merged merge requests: a portal instead of
a Confluence table, and an MCP tool that tells a coding agent which branch to
start a task from. And where this algorithm can be wrong.

[Read the article]({{ '/en/articles/hram-git-flow-ai/' | relative_url }}){: .btn .btn-blue }

## My Git Flow, Part 2: I Got Tired of Policing the Process and Handed It to GitLab

How a versioned `stage/version` branch name became the basis for merge request
checks, build and environment selection, delivery, release notes,
notifications and Jira statuses, and what still stays with people.

[Read the article]({{ '/en/articles/hram-git-flow-ci/' | relative_url }}){: .btn .btn-blue }

## GitFlow as Cement Between Planning and Development

The GitFlow variant I have used for more than ten years: every release has its
own chain of `stage/version` branches, a new version starts from the current
stage of the newest one, and fixes move forward. Branches mirror the delivery
plan, so release scope is not reassembled with cherry-pick and revert.

[Read the article]({{ '/en/articles/hram-git-flow-base/' | relative_url }}){: .btn .btn-blue }

## I Wanted to Read Three Columns of an Invoice

OCR turned out to be the easy part: PaddleOCR running out of memory on a real
phone photo, aligning by the table grid instead of the sheet of paper (a hint
from an old Sudoku project), and a tight crop instead of a new model.

[Read the article]({{ '/en/articles/paper-ledger/' | relative_url }}){: .btn .btn-blue }

## The Feature I Wouldn't Have Touched Myself

How a coding agent added Jetpack Compose to Android UI Renderer MCP: it parsed
Kotlin signatures itself, built a Compose probe and a semantics tree, while I
set the boundaries of the solution and caught errors a single PNG couldn't show.

[Read the article]({{ '/en/articles/android-ui-renderer-compose/' | relative_url }}){: .btn .btn-blue }

[The android-ui-renderer-mcp project](https://github.com/hram/android-ui-renderer-mcp)

## One Layout Wasn't Enough: Rendering a Whole Android Screen Without Running the App

How a coding agent got a composed Android screen — an Activity with a toolbar, a Fragment, RecyclerView rows and a loading overlay — rendered from real XML with explicit data, plus a replay recipe for every render.

[Read the article]({{ '/en/articles/android-ui-renderer-composed-screens/' | relative_url }}){: .btn .btn-blue }

[The android-ui-renderer-mcp project](https://github.com/hram/android-ui-renderer-mcp)

## What a Coding Agent Taught Me About A/B Test Telemetry

How a coding agent designed the analytics for an A/B/C experiment with a new Android price-tag scanner: a scan-session event model, the Firebase to BigQuery export, and a one-row-per-session layer it queries for me.

[Read the article]({{ '/en/articles/price-tag-scanner-ab/' | relative_url }}){: .btn .btn-blue }

## One Master Prompt, Five Steps: How a Coding Agent Built a 4-Platform Kotlin App

The real prompts behind a self-hosted Kotlin Multiplatform messenger: an architecture-contract master prompt and five sequential steps, from the shared contract to a self-review. All of them are public.

[Read the article]({{ '/en/articles/family-messenger/' | relative_url }}){: .btn .btn-blue }

[The family-messenger project](https://github.com/hram/family-messenger)

## From a Paper Map to a Problem Split

How I combined a scan of an orienteering map, a GPS track, and an official race
protocol to find recurring mistakes on specific legs of a course.

[Read the article]({{ '/en/articles/orienteering/' | relative_url }}){: .btn .btn-blue }

[The orienteering project](https://github.com/hram/orienteering)

## I Gave a Coding Agent Eyes for Android UI — but an Image Was Not Enough

Why a screenshot of an Android interface was only the first step for a coding agent. And how a View tree made it possible to check layout geometry without manually reviewing every result.

[Read the article]({{ '/en/articles/android-ui-renderer-mcp/' | relative_url }}){: .btn .btn-blue }

## A Coding Agent Almost Fixed My CameraX Bug with a Delay. Why I Stopped It

How we investigated a rotation mismatch between Preview and ImageAnalysis on an Android tablet. And why we stopped the first, seemingly workable fix that relied on a delay.

[Read the article]({{ '/en/articles/camerax-agent/' | relative_url }}){: .btn .btn-blue }

## I Sped Up Development with AI Agents. Testing Became the Bottleneck

Why an AI agent needs an MCP for Allure TestOps when a human can just open a browser — and how the agent started carrying meaning between code, the TMS, and MockServer.

[Read the article]({{ '/en/articles/allure-testops-mcp/' | relative_url }}){: .btn .btn-blue }

[The allure-testops-mcp project](https://github.com/hram/allure-testops-mcp)

## I Didn't Need Another Gas Station Tracker

How a personal family portal stopped being a fuel monitor and became an assistant that decides "go for 95-octane or wait" — and stays quiet until it matters.

[Read the article]({{ '/en/articles/gdebenz/' | relative_url }}){: .btn .btn-blue }

## I Wanted AI to Improve My Resume

Why "update my resume with AI" turned into a private fact base about my own career — and how the agent became more useful once it stopped writing text and started asking questions about metrics.

[Read the article]({{ '/en/articles/career-portal/' | relative_url }}){: .btn .btn-blue }

## How I Turned AI into a Personal Coach

Why screenshots from Mi Fitness stopped being enough after a run — and how a personal portal gave an AI coach the training history, recovery metrics, and how-I-feel context it needed.

[Read the article]({{ '/en/articles/running-portal/' | relative_url }}){: .btn .btn-blue }

[The running-portal project](https://github.com/hram/running-portal)
