---
title: "Create and manage developer keys"
navTitle: "Developer keys"
description: "Create developer keys in Lumen's Settings, Developer page to call Lumen's models, tools and MagicAF research methods from your own code, Claude Code or Codex."
lead: "Developer keys let your own code and coding assistants call Lumen's hosted models, reference tools and MagicAF research methods. You create them, rotate them and revoke them on one page in Lumen."
weight: 8
icon: key
who: "developers, researchers and team admins"
keywords: ["developer keys", "request developer access", "data policy", "lmk", "magicaf api key", "claude code", "codex", "mcp", "device sign-in", "rotate key", "revoke key"]
glance:
  what: "Developer keys (they start with lmk_) are credentials for Intracav's hosted developer API and MCP server, created on the Developer page of Lumen's Settings."
  who: "Developers and researchers whose account or team Intracav has given developer access, and the team owners and admins who manage shared keys."
  why: "To call Lumen's models, reference tools and MagicAF research methods from your own code, Claude Code or Codex, with keys you can rotate or revoke at any time."
  needs: "A Lumen account with developer access. Intracav grants it to a person or a team; you ask from the Developer page. About 5 minutes to a first key once you have access."
  result: "A key exported as MAGICAF_API_KEY in your shell, and a coding assistant connected to the MagicAF MCP server."
---

Lumen's **Developer** page is where you create the keys that open Intracav's hosted developer API and its MCP server. *MCP* (the Model Context Protocol) is an open standard that lets AI coding assistants such as Claude Code and Codex call outside tools. With a key in your environment, your code or your coding assistant can call Lumen's hosted models, its reference tools (PubMed, openFDA, ICD-10, RxNorm, clinical calculators and others) and the MagicAF research methods. Every key is shown once, and you can rotate or revoke it from the same page.

{{< callout type="important" title="These are not website assistant keys" >}}
Developer keys start with `lmk_`. They work only with the developer API and MCP server described here and on [MagicAF](https://magicaf.intracav.ai/docs/hosted-api/). The `sk_` and `pk_` keys a team admin mints for a website assistant are a different product: they answer from that assistant's documents, and they're covered in [Lumen API v1](/developers/api/) and [Connect an MCP client to your documents](/developers/mcp/). Neither kind of key works on the other's API.
{{< /callout >}}

## Before you start

- **Developer access.** Intracav grants it to a person or to a team (an organization, called a *team* in Lumen). If the Developer page says **No developer access here**, [request access](#how-to-request-access) from that page.
- **The right role for the key you want.** Anyone with access can create a personal key. A project key needs the owner or developer role in that project. A team key needs the team's owner or admin role.
- **No patient data.** Plan to send fictional or de-identified examples only. See [Limits and safety](#limits-and-safety).

## How to request access

{{< steps >}}
{{< step title="Open the Developer page" >}}In Lumen, open {{< ui-path "Settings" "Developer" >}}. Without access, it shows **No developer access here**.{{< /step >}}
{{< step title="Start the request" >}}Click **Request access**. The **Request developer access** form opens.{{< /step >}}
{{< step title="Fill it in" >}}Check **Your name** and **Organization or institution**. Add your **Role (optional)**, and describe your project under **What you want to build (optional)**.{{< /step >}}
{{< step title="Send it" >}}Click **Send request**. The request goes to Intracav under your account's email address, and Intracav replies to that address.{{< /step >}}
{{< /steps >}}

Afterwards the row reads **You asked on** and the date. If it has been a while, click **Ask again**. If the form can't be sent, email support@intracav.ai.

## How to create a key

{{< steps >}}
{{< step title="Open the Developer page" >}}In Lumen, open {{< ui-path "Settings" "Developer" >}}.{{< /step >}}
{{< step title="Pick the workspace" >}}If you belong to a team, choose under **Team**: **Personal** for keys of your own, or a team's name for keys in that team. Each workspace has its own keys, projects and allowance.{{< /step >}}
{{< step title="Start a new key" >}}Under **Keys**, click **Create key**. The **Create a developer key** dialog opens.{{< /step >}}
{{< step title="Name it" >}}In **Name**, say where it will be used, for example "Lab laptop". The name appears in your key list.{{< /step >}}
{{< step title="Choose the kind" >}}Under **Kind**, choose **Personal: for your own machine**, **Project: for one project** (then pick the project), or, in a team, **Team: a shared service**. Team keys are for team owners and admins only. Project keys need a project first.{{< /step >}}
{{< step title="Choose the scopes" >}}Under **Scopes**, untick anything the key doesn't need. Every available scope starts ticked. A key needs at least one. Claude Code and Codex need `mcp:connect`.{{< /step >}}
{{< step title="Choose when it expires" >}}Under **Expires**, choose **In 30 days**, **In 90 days**, **In 180 days** (the default) or **In 365 days**, or **Never (revoke it yourself)**.{{< /step >}}
{{< step title="Create it and copy it" >}}Click **Create key**. In **Copy your key now**, click **Copy key**, or copy the `export` line under the key. Then click **Done**. Lumen keeps only a fingerprint, so it can't show the key again.{{< /step >}}
{{< step title="Put it in your environment" >}}Paste the line into your shell profile or terminal, so tools read it from the environment instead of from your code:

```sh
export MAGICAF_API_KEY='lmk_…'
```
{{< /step >}}
{{< /steps >}}

The scopes, and what each one allows:

| Scope | What the key can do |
|---|---|
| `developer:read` | See your account, capabilities, usage and the developer guides |
| `models:read` | List the models you can use |
| `models:invoke` | Call models (uses your token allowance) |
| `tools:discover` | List the tools you can use |
| `tools:execute` | Call tools |
| `research:execute` | Use the research methods |
| `mcp:connect` | Connect an MCP client (Claude Code, Codex) |

To connect Claude Code or Codex, copy the command or config under **Connect Claude Code or Codex** on the same page. Both read your key from `MAGICAF_API_KEY` each time they connect. The full setup, with troubleshooting, is on MagicAF: [Connect Claude Code and Codex](https://magicaf.intracav.ai/docs/hosted-api/connect-claude-code-codex/).

## How to use projects

A *project* groups keys and usage for one piece of work, such as a study or an app.

{{< steps >}}
{{< step title="Create the project" >}}Under **Projects**, click **New project**. Give it a **Name** and, if you like, a **Description (optional)**.{{< /step >}}
{{< step title="Choose its data policy" >}}Under **Data**, choose **No patient data**, **De-identified data** or **Institutional approval on file**. The line under the choices says what the policy does. Then click **Create project**.{{< /step >}}
{{< step title="Create keys for it" >}}Create a key with the kind **Project: for one project** and pick the project.{{< /step >}}
{{< /steps >}}

### What the data policy does

The API enforces a project's data policy on every request made with the project's keys:

| Data policy | What happens |
|---|---|
| **No patient data** | Requests carrying a patient identifier (SSN, medical record number, email, phone, fax or date of birth) are refused. |
| **De-identified data** | The same: requests carrying one of those identifiers are refused. |
| **Institutional approval on file** | Requests may carry patient identifiers. Model input is still de-identified before the model provider. |

- **What it checks:** model calls (including streamed calls and calls from Claude Code or Codex), tool calls, and research plan reviews and interpretation checks.
- **What a refusal looks like:** the request fails with the code `patient_data_not_allowed` and a sentence naming the kinds of identifier found, never the values. Remove them and send again. In Claude Code or Codex, the tool's answer ends in `(patient_data_not_allowed)`.
- **What doesn't trigger it:** names, plain dates, ages, ZIP codes and web addresses. The check looks for patterns, so it can miss an identifier: it's a safeguard, not a guarantee.
- **Keys outside a project** (personal and team keys) aren't checked this way.

Choosing **Institutional approval on file** doesn't by itself permit patient data: that needs your institution's approval and an agreement with Intracav.

### How to change a project's data policy

{{< steps >}}
{{< step title="Find the project" >}}In {{< ui-path "Settings" "Developer" >}}, find the project under **Projects**. Its row shows its current policy.{{< /step >}}
{{< step title="Open the policy" >}}Click the shield icon (**Change data policy**) on the row. The **Data policy** dialog opens. Only the project's owners, and a team's owners and admins, see this button.{{< /step >}}
{{< step title="Choose and save" >}}Choose the new policy and click **Save**. Choose **Institutional approval on file** only when your institution has approved the project for patient data.{{< /step >}}
{{< /steps >}}

The change applies to the project's keys on their next request.

To retire a project, click **Archive project** on its row. Its keys stop working immediately, and its usage history is kept.

## How to rotate or revoke a key

Open the key's menu (**Key actions**) in the **Keys** list.

- **Rotate** gives you a new secret with the same name, kind, scopes and expiry date. The old secret stops working at once, so update `MAGICAF_API_KEY` to the new one and restart Claude Code or Codex. Use it for routine changes. An expired key can't be rotated: create a new one instead.
- **Revoke** stops the key on its next request, in every tool that uses it, along with any short-lived session tokens made from it. It can't be undone. Use it when a key may have leaked.

Owners and admins of a team can rotate or revoke any of that team's keys, and a project's owners can do the same for the project's keys. Everyone else manages their own.

## How to approve a terminal sign-in

Some tools, such as the MagicAF command-line tool, ask for a key by showing a sign-in code instead of asking you to paste one. Approving the code in Lumen sends a new key straight to that tool.

{{< steps >}}
{{< step title="Open the sign-in page" >}}The tool opens **Sign in a terminal** in Lumen for you, with the code filled in. If it doesn't, open the link the terminal prints, type the code into **Code shown in your terminal** and click **Continue**. If you're signed out, sign in first: Lumen returns you to the page.{{< /step >}}
{{< step title="Check the code" >}}Compare the code under **Check that your terminal shows this code** with the one in your terminal. If they differ, or you didn't start this, click **Deny**.{{< /step >}}
{{< step title="Review what it asks for" >}}**It will be able to** lists the scopes the tool asked for.{{< /step >}}
{{< step title="Choose where the key belongs" >}}Under **Team**, choose **Personal** or a team. If you have projects there, you can pick one, or leave **No project (a personal key)**.{{< /step >}}
{{< step title="Approve" >}}Click **Approve**. The page says **Approved. Return to your terminal: it now has its key.** The key appears in your list, named after the tool, and expires in 180 days.{{< /step >}}
{{< /steps >}}

A code lasts 10 minutes and works once. If it has expired, start the sign-in again in your terminal, then click **Use a different code** and enter the new one.

## What you'll see

At the top of the Developer page, the **Access** group shows your plan, then:

- **Daily allowance**: how many requests and model tokens the workspace may use per UTC day, shared by every key in it, and how many requests each key may make per minute.
- **Last 30 days**: the requests and model tokens used.

Each key in the **Keys** list shows its kind, the first characters of the secret, when it was last used and when it expires. **What your keys can use** lists each capability with one of **Included**, **Not in your plan**, **Not hosted yet** or **Use the SDK locally**.

The key you copy looks like this, and the line you paste into your shell like this:

```sh
export MAGICAF_API_KEY='lmk_AbC123…'
```

Once Claude Code is set up, `claude mcp list` shows the `magicaf` server as Connected.

## Tips

- **One key per machine or service.** Then you can revoke one without breaking the others.
- **Give each key only the scopes it needs.** A script that only reads research methods doesn't need `models:invoke`.
- **Keep keys out of code and out of repositories.** Commit config that names `MAGICAF_API_KEY`, never the key.
- **Watch the active key limit.** Each workspace can hold a limited number of active keys. Revoke keys you no longer use before creating more.

## Limits and safety

- **Send no patient data.** Model calls are de-identified by pattern before they reach the model provider, and identifiers are restored in the answer. That's a safeguard, not a guarantee. Tool and research calls aren't de-identified, though a project's [data policy](#what-the-data-policy-does) can refuse them. Don't send protected health information (PHI) unless your organization has a written agreement with Intracav that covers it.
- **The daily allowance is shared.** Every key in a workspace draws on the same daily requests and model tokens. When they run out, calls are refused until midnight UTC.
- **Keys act as you.** A key stops working if you leave the team, lose your project role, or the workspace's developer access ends.
- **Developer keys work only on the developer API and MCP server.** They can't sign in to Lumen, read your chats or change your team.
- **Reflex and routing aren't hosted.** They run locally with the MagicAF SDK.

Endpoints, error codes and exact limits are on MagicAF: [Hosted API](https://magicaf.intracav.ai/docs/hosted-api/) and [Limits and errors](https://magicaf.intracav.ai/docs/hosted-api/limits-and-errors/).

## FAQ

{{< faq question="How do I get developer access?" >}}
Open {{< ui-path "Settings" "Developer" >}} and click **Request access**. Intracav grants access to a person or a team and replies by email. If the form won't send, email support@intracav.ai.
{{< /faq >}}
{{< faq question="Why was my request refused with patient_data_not_allowed?" >}}
The key belongs to a project set to **No patient data** or **De-identified data**, and the request contained what looks like an SSN, medical record number, email, phone or fax number, or date of birth. Remove it and send again.
{{< /faq >}}
{{< faq question="I lost my key. Can I see it again?" >}}
No. Lumen keeps only a fingerprint. Rotate the key to get a new secret with the same settings, or create a new one.
{{< /faq >}}
{{< faq question="Should I rotate or revoke?" >}}
Rotate for a routine change: you get a new secret with the same settings. Revoke when a key may have leaked: it stops at once and isn't replaced.
{{< /faq >}}
{{< faq question="Can I use a developer key with the website assistant API?" >}}
No. The website assistant API and its MCP server take `sk_` keys from the Admin console. Developer keys (`lmk_`) work only on the developer API.
{{< /faq >}}

## Next steps

- [Connect Claude Code and Codex](https://magicaf.intracav.ai/docs/hosted-api/connect-claude-code-codex/) (MagicAF)
- [Sign in from a terminal](https://magicaf.intracav.ai/docs/hosted-api/cli-sign-in/) (MagicAF)

{{< related "/developers/api/" "/developers/mcp/" "/developers/" >}}
