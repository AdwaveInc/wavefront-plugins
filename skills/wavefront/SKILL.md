---
name: wavefront
description: Plan, draft, review and publish a website's content with Wavefront, and read its Search Console, Bing and AI-answer data. Use it when the user asks about their content calendar, content plan or strategy, blog posts or articles to write or refresh, drafts waiting for review, publishing or scheduling a post, how their pages rank or get cited in AI answers, or what Wavefront suggests doing next.
license: MIT
compatibility: Needs Wavefront's MCP server (https://getwavefront.com/mcp, OAuth sign-in) or a Wavefront workspace API key.
metadata:
  version: "1.1.0"
  homepage: "https://getwavefront.com"
  mcp-server: "https://getwavefront.com/mcp"
  openclaw: "{\"homepage\":\"https://getwavefront.com\",\"requires\":{\"mcp\":[\"wavefront\"]}}"
  hermes: "{\"category\":\"productivity\",\"mcp_server\":\"wavefront\"}"
---

# Wavefront

## Connecting

Wavefront is a remote MCP server at `https://getwavefront.com/mcp` (Streamable HTTP). Sign-in
is OAuth: the client opens a browser page where the user signs in and approves access. Never
ask the user to paste a key into the chat. A host without OAuth can use a workspace API key
from the Wavefront web app (an owner creates it in Settings → API and MCP) as `Authorization: Bearer <key>`, kept in
the host's secret store.

If the Wavefront tools are missing, tell the user how to connect (see
https://getwavefront.com/docs/mcp) instead of guessing at results.

## Using the tools

Wavefront's tools start with `wavefront_`, except `search` and `fetch`. Use them for anything about the user's content: the
plan, drafts, reviews, publishing, search data and AI visibility.

Which workspace: if the user hasn't named one, `wavefront_list_workspaces` lists the workspaces
they belong to; ask which to use. `wavefront_whoami` says what this connection may do and how
to fix a missing permission.

What the tools cover (each tool's description says when to use it and what it returns):

- **Where things stand:** `wavefront_get_overview` shows what is waiting and recent work,
  `wavefront_get_calendar` the planned posts and their drafts, and `wavefront_list_generations`
  and `wavefront_get_generation` each draft's status, questions and versions.
- **Finding something already made:** `search` lists a workspace's articles, documents and planned
  posts that match, and `fetch` reads one.
- **The plan:** `wavefront_get_strategy` reads a strategy section by section.
  `wavefront_message_strategist` asks the strategist to research and change the plan, and
  `wavefront_get_strategist_reply` reads its answer. `wavefront_edit_plan` makes exact changes
  with item operations and `base_plan_version`. `wavefront_save_plan` saves the plan as the
  documents drafts read, and `wavefront_apply_strategist_proposal` applies moves the strategist
  held for confirmation.
- **Drafting:** `wavefront_draft_calendar` drafts posts on the calendar, and
  `wavefront_generate` starts a one-off article or copy, and on some connections an image
  (`wavefront_get_kinds` lists the kinds this connection can start and each one's input).
  Claude connections can't start an image on its own; an article still gets its images. Drafts run in the background. `wavefront_provide_input` answers a draft's
  questions, and `wavefront_request_revision` asks for a new version from feedback.
- **Review and publishing:** `wavefront_get_version` reads a version and its checks,
  `wavefront_approve_version` records a decision (only when the person checked **Approve
  content** at sign-in; it is off by default), and `wavefront_publish` and
  `wavefront_schedule_publish` send approved work to a destination from
  `wavefront_list_destinations`.
- **Search and AI data:** `wavefront_get_search_performance`, `wavefront_get_pages_report`,
  `wavefront_get_ai_visibility` and `wavefront_list_suggestions`.

## Rules

- Ask the user before anything that spends credits (drafts, revisions, filling the calendar
  from the backlog, AI visibility checks), publishes or schedules, withdraws something
  published, approves a draft or a suggestion, turns autopilot on, or adds or changes a
  destination or webhook.
- Approve a draft only when the user asks you to. Never say a draft is approved or published
  unless a tool says so.
- To change a draft, ask for a revision with clear feedback. Never rewrite a draft yourself and
  present it as Wavefront's.
- Improving a page that already exists is a refresh of that page, not a new article. Say which
  URL it is and keep it.
- After a plan change, tell the user what changed (posts added, moved or removed) before
  saving it.
- Pass an `idempotency_key` wherever a tool takes one, so a retry never does the work twice.
- Never invent facts, sources, quotes or search volumes. When a tool returns an error, read
  its Fix line and tell the user what happened instead of retrying blindly.
- Creating API keys, changing who the owners are, billing and connecting accounts stay with a
  person in the web app. `wavefront_get_setup_link` gives the page; if that tool isn't listed,
  send them to Settings in the web app.
- Never ask for, print or store an API key or token in the chat or in files.

## Try

- "What's on the content calendar for the next two weeks, and what's already drafted?"
- "Which drafts are waiting for my review? Give me the links."
- "Revise the latest draft: shorter intro, and add a section on pricing."
- "What did Search Console and Bing show this month, and what does Wavefront suggest we do
  about it?"
