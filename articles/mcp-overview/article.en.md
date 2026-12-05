---
layout: default
title: "The MCP tools I use"
description: "A growing reference to the MCP tools I use for work, side projects, hobbies, and family tasks, with examples and links to open-source repositories."
date: 2026-12-05
lang: en
locale: en_US
translation_key: mcp-overview
permalink: /en/articles/mcp-overview/
nav_exclude: true
---

# The MCP tools I use

I'll keep adding to this reference as I bring new MCP tools into my workflow and find more tasks where they help.

When I give an agent an Android task, it might need to open a Jira issue, read the log from a failed CI job, or see where a button ended up in a screen render. In my writing workspace, I ask different questions. Is the translation ready? Where did the original go live? What does the first frame of the video look like?

I've grouped my MCP tools into three tables based on why I open an agent session. Each row gives a task and the result I can ask the agent for. Some tools come in handy in more than one group.

The Source code column links to open-source MCP repositories. When a row lists several tools, the link names the one it belongs to. A dash means I don't have a confirmed source link.

## Day-to-day work

| What I need to do | MCP | What the agent gets or does | Source code |
| --- | --- | --- | --- |
| Get up to speed on a task | **Jira**, **Confluence**, **DocHub** | Reads the Jira issue and its discussion, finds Confluence pages, and retrieves specifications from DocHub links. | — |
| Work with repositories, merge requests, and CI | **GitLab** | Finds projects and reads files, creates merge requests, retrieves diffs and discussions, checks pipeline status, and reads job logs. | — |
| Prepare a task for a release | **Release / Delivery Manager** | Identifies the release stage and checks whether the base branch for the task exists. [Case study]({{ '/en/articles/hram-git-flow-ai/' | relative_url }}) | — |
| Run a task in steps in Meta-Agent | **Pipeline**, **Dispatch** | Pipeline gives the agent the steps, their statuses, and their results. Dispatch sends a specific piece of work to a project session. | — |
| See how work on a product is progressing | **Project** | Shows tracked Jira status transitions and aggregated product data. Available in a product-level Meta-Agent session. | — |
| Find a test case and check its steps | **Allure TestOps** | Finds test cases, reads their steps and links, and can update the scenario. I use Meta-Agent's built-in `testops` integration for this. | [Allure TestOps MCP (standalone server)](https://github.com/hram/allure-testops-mcp) |
| Check that code follows the project's rules | **Architecture Check** | Runs checks defined in the repository and reports specific violations in the working tree. For example, it can flag disallowed calls in UI test steps. [Case study]({{ '/en/articles/architecture-check-mcp/' | relative_url }}) | [Architecture Check MCP](https://github.com/hram/architecture-check-mcp) |
| See the result of an Android UI change | **Android UI Renderer** | Renders XML layouts with Android Views or Compose UI. Returns an image and the UI tree so the agent can check an individual element's position. [Case study]({{ '/en/articles/android-ui-renderer-mcp/' | relative_url }}) | [Android UI Renderer MCP](https://github.com/hram/android-ui-renderer-mcp) |
| Test how Android and the backend interact | **Android Dev Bridge**, **MockServer** | Bridge helps route device requests to a local backend and verify the route. MockServer lets the agent set the expected response and check what request arrived. | [MockServer](https://github.com/mock-server/mockserver-monorepo) |
| Investigate a crash or a user report | **Firebase Crashlytics**, **Feedback Reports** | Crashlytics returns ranked crash issues, events, and developer notes. Feedback Reports lets the agent read a user report and its available logs and link the report to a Jira issue. | [Firebase Crashlytics MCP (standalone server)](https://github.com/hram/firebase-crashlytics-mcp) |
| Find a request in the logs and check metrics | **Kibana**, **Observability**, **Service Card** | Kibana finds log events, including by `trace_id`. Observability returns a time series for a metrics query. Service Card helps match a URL to a service. | — |
| Count app events from an analytics export | **BigQuery Analytics MCP** | Runs `SELECT` and `WITH` queries in BigQuery, including against Firebase Analytics / GA4 exports. For example, it can count events for a completed day. Each query creates a billable BigQuery job. | [BigQuery Analytics MCP](https://github.com/hram/bigquery-analytics-mcp) |
| Find a build artifact or update a service's configuration | **Nexus**, **Vault** | Nexus finds builds and other artifacts. Vault works with entries the agent is authorized to access in the secrets store. | — |
| Find a discussion or an email | **Mattermost**, **Outlook Mail** | Searches for messages and emails and reads the relevant conversation. Both integrations also support sending messages. | — |

For example, the agent used Android UI Renderer while fixing an item card in the Android shopping cart. That work left us with a PNG and a View tree. Together, they let us check the button's position and find the corresponding element.

## Side projects

| What I need to do | MCP | What the agent gets or does | Source code |
| --- | --- | --- | --- |
| Check a web interface in the browser | **Chrome DevTools** | Inspects the DOM, console, and network requests. I can ask the agent to find which request is breaking a flow on the page. | [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) |
| See what's deployed on my server | **Coolify** | Lists applications and their current status. On request, it can trigger a deployment or restart a service. | — |
| Recall a previous decision | **MCP Memory Service**, **Worklog** | MCP Memory Service searches saved project facts and decisions. Worklog helps find the original session and the relevant part of the conversation with the agent. | [MCP Memory Service](https://github.com/doobidoo/mcp-memory-service) |
| See what still needs doing for an article | **Publishing Hub** | Shows the article's stage, whether the translation is ready, and its publication status on each platform. I can see where the original is already live and what remains to be done for the English version. | — |
| Prepare a post on a publishing platform | **DEV.to**, **VC.ru** | Creates drafts on both platforms. DEV.to also supports reading and updating articles, and VC.ru has a separate publishing operation. | — |
| See how people find and use my site | **Google Search Console**, **Yandex Webmaster**, **Yandex Metrica** | Search Console and Webmaster report on search and indexing. Metrica shows visits, traffic sources, and goals. | [Search Console MCP](https://github.com/AminForou/mcp-gsc), [Yandex Metrica MCP](https://github.com/askads/mcp-yandex-metrica) |
| Gauge interest in a topic | **Google Trends**, **Yandex Wordstat**, **vidIQ** | Trends shows how interest changes over time. Wordstat reports on Yandex search queries. vidIQ estimates demand and competition for topics on YouTube. | — |
| Review how one of my videos performed | **YouTube Analytics** | Returns views, watch time, traffic sources, thumbnail impressions, and click-through rate. | — |
| Create and review a video built in code | **Remotion** | Builds a video from components, returns selected frames for review, and exports an MP4. | [Remotion MCP App fork](https://github.com/hram/remotion-mcp-app) |
| Assemble footage and keep editing it by hand | **Kdenlive** | Arranges media into tracks and clips, prepares previews, and saves an editable `.kdenlive` project. | [Kdenlive MCP](https://github.com/felixkarevo/kdenlive-mcp) |
| Find job openings for my career project | **hh.ru** | Searches for vacancies and retrieves details of individual listings for further analysis. | — |

While reviewing frames from Remotion for one video, the agent spotted that the `FIX APPLIED` caption appeared too early. The elements were still visibly overlapping. It corrected the caption and checked the frames again before exporting. For a task like this, I can specify what should be visible and where in the video to check it.

## Hobbies and family

| What I need to do | MCP | What the agent gets or does | Source code |
| --- | --- | --- | --- |
| Assemble a mechanism from parts and check its geometry | **FreeCAD** | Creates or modifies a CAD model, measures part positions, checks fits and intersections, and saves a FreeCAD document. [Case study]({{ '/en/articles/freecad-mcp/' | relative_url }}) | [FreeCAD MCP](https://github.com/hram/freecad-mcp) |
| Move a model to another CAD system | **SolidCraft** | Helps build an editable model and check how it behaves when parameters change. In my case, the agent recreated the phone stand's two rotation axes and adjustable grip. [Case study and model]({{ '/en/articles/androsaur-stand-solidcraft/' | relative_url }}) | [SolidCraft](https://github.com/tangency-labs/solidcraft) |
| Compare property listings | **Domclick** | Works with a collected set of listings, compares properties against my criteria, and shows what is left after filtering. | — |
| Find an available appointment slot | **Gorzdrav Monitor** | Checks for open slots so I can pick a time. | — |
| Book an appointment I've chosen | **Gorzdrav** | Searches for appointments and books the one I've confirmed. | — |
| Find medical test results | **SMClinic** | Shows available visits and test results, and can download a document I select for review. | — |

## How the agent gets the right tools

In Meta-Agent, I configure the MCP tools for each workspace or product. The portal passes that configuration to the client when it starts a session. The Android workspace has Android UI Renderer. My writing workspace has Publishing Hub and the video tools. The Androsaur workspace has FreeCAD and SolidCraft. A Meta-Agent session and a session for an individual repository can have different sets of tools.

During setup, I check that the server is in the configuration, its tools show up in the session, and a test call returns data from the intended project or service. For GitLab, I might fetch a specific merge request and its pipeline. For Android UI Renderer, I ask for a render of the screen I want to inspect.
