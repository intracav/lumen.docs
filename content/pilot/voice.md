---
title: "Talk to Lumen hands-free"
navTitle: "Talk to Lumen"
description: "Talk to Lumen instead of typing, and approve its plans by voice. Hands-free listening is experimental."
lead: "Speak instead of typing, and say \"run it\" when you approve a plan. Hands-free listening is an experiment."
weight: 4
icon: mic
status: experimental
glance:
  what: "You can talk to Lumen instead of typing. With hands-free on, Lumen keeps listening while you use the app and acts on what you ask it."
  who: "Anyone who prefers speaking, or whose hands are busy while they use Lumen, and who is willing to try an experiment."
  why: "To ask for help in the app and approve plans without stopping to type."
  needs: "Lumen open on a computer, in a browser or the macOS app, and permission for Lumen to use your microphone. Hands-free may not be on for your account."
  result: "Lumen acting on what you say, with the same approvals as typing."
---

Typing isn't always convenient. You can talk to Lumen instead: ask where something is, have it open a screen, or have it do steps in the app after you approve its plan. This is **hands-free** listening. Lumen moves to its small on-screen character, stays with you from page to page, and shows its answers at the bottom of the screen.

{{< callout type="warning" title="Hands-free is experimental" >}}
Hands-free is an early experiment, not a finished feature. It keeps your microphone open while it's on. It may misunderstand you, act on something you didn't mean as an instruction, or do nothing when you expected it to. It may be off for your account, and it may change or be removed. Don't use it for anything you can't check yourself afterward, and turn it off when you're done.
{{< /callout >}}

## Before you start

- **Allow the microphone.** Your browser or computer asks for permission the first time. If you refuse, voice won't work until you allow it in your browser or system settings.
- **Pick a quiet place** if you can. Background talk can be picked up.
- **Use a computer:** a desktop web browser or the macOS app. In a phone's browser, the same button starts a voice conversation instead.

## How to talk to Lumen

{{< steps >}}
{{< step title="Open Ask Lumen" >}}Click **Ask Lumen** at the bottom of the screen, or press {{< kbd "⌘" "/" >}} (Ctrl + / on Windows) or {{< kbd "F1" >}}.{{< /step >}}
{{< step title="Turn on listening" >}}Select **Talk to Lumen**. Lumen's character appears and tells you it's listening.{{< /step >}}
{{< step title="Say what you need" >}}Start with its name: "Lumen, open my workflows." You can also hold {{< kbd "Control" >}} while you speak.{{< /step >}}
{{< step title="Approve a plan by voice" >}}If Lumen shows a plan, read it first. Then say "run it" or "go ahead" to approve. You can still use the buttons.{{< /step >}}
{{< step title="Turn it off" >}}Select **Stop listening** in **Ask Lumen**, or select Lumen's character and choose **Turn off hands-free**.{{< /step >}}
{{< /steps >}}

In an ordinary chat, the **Voice conversation** button in the message box starts a spoken conversation: Lumen listens, then answers aloud.

## What you'll see

{{< chat-demo title="Ask Lumen" caption="Illustration of approving a plan by voice, with a fictional request." >}}
{{< user >}}Lumen, set up a knowledge check on CLABSI prevention for the Harbor Valley ICU.{{< /user >}}
{{< lumen >}}
{{< lui-block title="Go ahead with this?" >}}
{{< lui-rows >}}
{{< lui-row title="Open Live" >}}
{{< lui-row title="Start a new session" body="CLABSI prevention, ICU" >}}
{{< lui-row title="Add a knowledge check" >}}
{{< /lui-rows >}}
{{< lui-actions "Run" "Not now" >}}
{{< /lui-block >}}
{{< /lumen >}}
{{< /chat-demo >}}

## Tips

Select Lumen's character to open its menu. From there you can:

- choose **Pause listening** when you need privacy, and **Resume listening** after;
- choose **Only when I hold Control**, so Lumen doesn't listen all the time;
- choose **Speak short replies** to hear a short version of each answer. This is off to begin with, and the full answer stays on screen;
- choose **Hide for now** to put the character away.

## Limits and safety

- **Approvals work the same by voice.** Lumen still shows its plan first, and controls it never presses, such as delete, publish or sign, stay blocked.
- **Your microphone stays open.** Turn hands-free off when you don't need it, and don't leave it on near private conversations.
- **Its own conversations stay out of History.** Background tasks you ask it to start are ordinary chats and do appear there.
- **It works in the open app.** If you close the app, it stops.
- **Speech recognition can be wrong.** Check what Lumen heard before you approve a plan.
- Don't say information you aren't permitted to share. See [Privacy and data](/trust/privacy/).

## FAQ

{{< faq question="Does Lumen talk back?" >}}
In a voice conversation, yes. In hands-free, Lumen shows its answers on screen, and speaks only if you choose **Speak short replies**.
{{< /faq >}}
{{< faq question="Can I use hands-free in my phone's browser?" >}}
No. There, **Talk to Lumen** starts a voice conversation instead. To control your computer from your phone, pair it with [Satellite](/pilot/satellite/).
{{< /faq >}}
{{< faq question="Is voice the same as dictation?" >}}
No. Dictation types your words into the message box for you to send. When you talk to Lumen, it acts on what you say, with the same approvals as typing. See [Dictation](/chat/dictation/).
{{< /faq >}}

## Next steps

{{< related "/pilot/show-me-and-do-it/" "/pilot/satellite/" "/chat/dictation/" "/trust/privacy/" >}}
