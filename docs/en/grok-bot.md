---
title: "Grok Bot"
subtitle: "Workplace AI agent product that runs routines and skills across Slack, Microsoft Teams, and connected business apps"
canonical_url: https://mimirwiki.com/wiki/grok-bot
language: en
page_class: entity
revision_sha256: a88b034ddbc4ae05d9f33f5a4a4b0b4a46fed81e009bed6d39eb5e922e41d46f
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/wiki/grok-bot.md
  txt: https://mimirwiki.com/wiki/grok-bot.txt
  json: https://mimirwiki.com/wiki/grok-bot.json
  jsonld: https://mimirwiki.com/wiki/grok-bot.jsonld
translations:
  ko: https://mimirwiki.com/ko/wiki/grok-bot
  ja: https://mimirwiki.com/ja/wiki/grok-bot
  zh: https://mimirwiki.com/zh/wiki/grok-bot
  es: https://mimirwiki.com/es/wiki/grok-bot
  de: https://mimirwiki.com/de/wiki/grok-bot
  fr: https://mimirwiki.com/fr/wiki/grok-bot
  pt: https://mimirwiki.com/pt/wiki/grok-bot
  ru: https://mimirwiki.com/ru/wiki/grok-bot
  it: https://mimirwiki.com/it/wiki/grok-bot
  hi: https://mimirwiki.com/hi/wiki/grok-bot
  ar: https://mimirwiki.com/ar/wiki/grok-bot
---

# Grok Bot

> In Grok Bot 1.4.0 (released November 30, 2026), Grok added event triggers and filters so routines can start immediately when an email, Slack message, GitHub update, or webhook arrives instead of polling on a fixed schedule. Version 1.6.0 followed on December 1, 2026, with routine and voice-call refinements, while media coverage noted that event triggers rolled out in stages starting at 10% of users. Official documentation details supported app triggers and notes that Slack direct messages cannot fire instant triggers and instead use interval checks. Full rollout completion and per-plan availability remain unconfirmed.

Grok Bot (also written GrokBot) is a workplace AI agent product that connects with tools such as Slack, Microsoft Teams, Gmail, and GitHub to execute multi-step personal and team workflows using cloud computers, reusable skills, and automated routines.

**Also known as:** GrokBot

## Key facts

- **Product type:** Workplace AI agent for individuals and teams [1]
- **Key update:** v1.4.0 (Nov 30, 2026) added event triggers and filters [2]
- **Latest version noted:** v1.6.0 (December 1, 2026) [2]
- **Supported trigger apps:** Slack, GitHub, Teams, Linear, Sentry, PagerDuty, Gmail, webhooks [3]
- **Notable limitation:** Slack direct messages use interval checks, not instant triggers [3]

## Basic facts

- **Product name:** Grok Bot (GrokBot) [1]
- **Category:** Workplace AI agent / workflow automation [1]
- **Interfaces:** Chat, voice calls, voice notes, Slack, Microsoft Teams [5]
- **Execution model:** Cloud computer per Bot; skills and routines; MCP/API [5]
- **Event triggers release:** v1.4.0 (November 30, 2026) [2]
- **Follow-up release:** v1.6.0 (December 1, 2026) [2]
- **Trigger services:** Slack, GitHub, Teams, Linear, Sentry, PagerDuty, Gmail, Bot email, webhooks [3]
- **Rollout status:** Staged rollout reported (initial 10%, expanding) [7]

## Grok Bot overview and workplace agent design

Grok Bot is a proactive workplace AI agent product designed to operate alongside individuals and teams inside everyday communication and productivity apps such as Slack, Microsoft Teams, Google Drive, Google Calendar, Gmail, and Notion. According to official documentation, each Bot has access to its own cloud computer to operate websites and enterprise applications, supports custom tooling via MCP or APIs, and can collaborate with other Bots in shared channels.[1][5]

Users interact with Grok Bot primarily through chat, voice calls, or voice notes, and can also invite a Bot to Google Meet, Zoom, or Teams meetings. In a November 16, 2026 case study, the vendor described deploying five scoped Team Bots at SpaceXSI to own end-to-end accounting functions (Provisioning, Billing, Billing Support, Cash Applications, and Collections), escalating to humans only when judgment or approval is required.[1][6]

## Grok Bot skills, routines, and demonstration workflows

Grok Bot organizes repeatable work around two core primitives: skills and routines. A skill stores reusable instructions, required inputs, validation steps, output formats, and approval boundaries, and can be kept in a private library shared across a user's Bots or published for teammates once a description is added.[4]

A routine turns a chat request or saved workflow into an automated job that runs on a schedule or in response to an event. Users can also teach browser workflows by demonstration using the Teach a task feature rather than writing every step in text.[1][4]

## Grok Bot 1.4.0 event triggers and technical limits

According to the official Grok Bot changelog, version 1.4.0 (dated November 30, 2026) introduced event-based routine triggers and conditional filters, alongside routine purchase permissions with spending limits. Instead of waking up on a fixed polling interval (such as checking an inbox every 15 minutes), an event-triggered routine runs only when a matching event arrives, reducing latency and avoiding usage credits on empty checks.[2][7]

Official routine trigger documentation lists instant event support for Slack, GitHub, Microsoft Teams, Linear, Sentry, PagerDuty, Gmail, a Bot's own email inbox, and webhooks, plus scheduled checks and app or web page watches. The documentation specifies key constraints: triggers act only on new activity, a Gmail or app-watch trigger must be a routine's sole trigger, and Slack triggers cannot hear direct messages (DMs), so Bots still check Slack DMs on a periodic interval. Version 1.6.0 on December 1, 2026, added fallback handling when a routine's Gmail trigger cannot read mail.[2][3]

## Grok Bot staged rollout and unconfirmed details

On December 1, 2026, TeslaNorth reported that SpaceX Super Intelligence was rolling out Grok Bot 1.4.0 event triggers progressively, noting release slides that cited an initial 10% rollout and statements from Eric Zakariasson that rollout was expanding quickly and users could ask their Bot to update existing routines.[7]

As of December 2, 2026, the exact completion timeline for 100% account availability and the breakdown of event-trigger access across subscription tiers have not been officially confirmed. Likewise, informal community reports describing manual migration of tasks or skills between Grok Bot and other agent platforms such as OpenBot do not establish official cross-platform compatibility or automated migration support.[7]

## Frequently asked questions

### What changed in Grok Bot 1.4.0?

Released on November 30, 2026, Grok Bot 1.4.0 introduced event triggers and filters so routines can start immediately when an event happens in connected apps instead of running on fixed polling schedules, along with optional routine checkout permissions. [2]

### Which services support instant event triggers in Grok Bot?

Official Grok Bot documentation lists Slack, GitHub, Microsoft Teams, Linear, Sentry, PagerDuty, Gmail, the Bot's own email inbox, and webhooks as event triggers, alongside scheduled triggers and app or web page watches. [3]

### Do Slack direct messages trigger Grok Bot routines instantly?

No. Official documentation states that Slack triggers cannot hear direct messages, so Grok Bot checks Slack direct messages on a periodic interval instead. [3]

### Are Grok Bot event triggers available to every user yet?

Media coverage on December 1, 2026, reported that event triggers began rolling out to 10% of users and were expanding, but a full rollout completion date and per-plan availability remain unconfirmed. [7]

## Quotable sentences

- Grok Bot connects to workplace tools such as Slack, Microsoft Teams, Google Drive, Gmail, and Notion, giving each Bot a cloud computer and MCP/API support. [1][5]
- Grok Bot 1.4.0 (November 30, 2026) introduced event triggers and filters so routines run when events arrive rather than spending usage on scheduled checks. [2][7]
- Official documentation lists Slack, GitHub, Teams, Linear, Sentry, PagerDuty, Gmail, Bot email, and webhooks as triggers, and states Slack triggers cannot hear direct messages. [3]
- Grok Bot organizes reusable instructions as private or team-published skills and automated executions as routines. [4]
- A November 16, 2026 case study described five Team Bots at SpaceXSI handling Provisioning, Billing, Billing Support, Cash Applications, and Collections with human approval checkpoints. [6]
- Grok Bot 1.6.0 (December 1, 2026) added fallback behavior when a Gmail trigger cannot read mail, while media reported 1.4.0 event triggers rolling out from an initial 10% of users. [2][7]

## Timeline

- 2026-11-16: Grok publishes an accounting case study detailing five Team Bots running end-to-end accounting workflows with human approval steps at SpaceXSI. [6]
- 2026-11-30: Grok Bot 1.4.0 launches with event-based routine triggers, conditional filters, and routine purchase permissions. [2]
- 2026-12-01: Grok Bot 1.6.0 releases with Gmail trigger fallback and voice-call fixes as media report staged rollout expansion of event triggers. [2][7]

## Sources

1. Grok Bot: AI teammates that get work done. Grok. https://grok.com/product/bot (checked 2026-12-02; tier 3: official site)
2. Grok Bot Changelog (v1.4.0 and v1.6.0). Grok. published 2026-11-30. https://grok.com/product/bot/changelog#v1.4.0 (checked 2026-12-02; tier 3: official site)
3. Routine Triggers - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/routine-triggers (checked 2026-12-02; tier 3: official site)
4. Skills, Routines, and Automations - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/skills-routines-and-automations (checked 2026-12-02; tier 3: official site)
5. Grok Bot Overview - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/overview (checked 2026-12-02; tier 3: official site)
6. Building an accounting team with Grok Bot. Grok. published 2026-11-16. https://grok.com/news/grok-bot-accounting (checked 2026-12-02; tier 3: official site)
7. Grok Bot Can Now Act When an Email or Slack Message Arrives. TeslaNorth. published 2026-12-01. https://teslanorth.com/2026/12/01/grok-bot-event-triggers-routines/ (checked 2026-12-02; tier 2: academic or news)

## Cite this page

Mimirwiki. "Grok Bot." Version a88b034d, 2026-12-02. https://mimirwiki.com/wiki/grok-bot
