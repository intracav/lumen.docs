---
title: "Ask Lumen for help in the app"
navTitle: "Ask Lumen"
description: "Have Lumen show you around the app, or do the clicks for you once you approve its plan."
lead: "Lumen knows its own app. Ask how to do something and it shows you, or let it carry out the steps after you approve its plan."
weight: 15
group: use
icon: navigation
cascade:
  audience: clinician
hideAutoGrid: true
---

**Ask Lumen**, at the bottom of the screen, helps you use the Lumen app. Lumen reads the screen you're on, answers questions about it, points at the right button and opens the right page. If you allow it, Lumen can also do the work in the app for you, such as setting up a Live knowledge check, but only after you've approved its plan.

Lumen works inside the app you have open, with your own permissions. It isn't a background worker here: you watch every step, and you can stop it at any time.

{{< chat-demo title="Ask Lumen" caption="Illustration of asking Lumen about the app, with a fictional request." >}}
{{< user >}}How do I start a knowledge check for my ICU staff?{{< /user >}}
{{< lumen >}}
Open **Live** from the sidebar, under **More**. Start a new session and add a knowledge check. I can point at each control as you go, or set it up for you once you approve the plan.
{{< /lumen >}}
{{< /chat-demo >}}

## What you can do

{{< card-grid cols="2" >}}
{{< card title="Show me and Do it" href="/pilot/show-me-and-do-it/" icon="navigation" tint="accent" >}}Ask Lumen to show you the way, or let it do the clicks once you approve its plan.{{< /card >}}
{{< card title="The feature map" href="/pilot/feature-map/" icon="map" tint="blue" >}}See every part of Lumen, what it's for, and what's open to you, in one place.{{< /card >}}
{{< card title="Your phone as a remote" href="/pilot/satellite/" icon="smartphone" tint="green" >}}Pair your phone to point, tap and approve Lumen's plans on your computer screen.{{< /card >}}
{{< card title="Talk to Lumen" href="/pilot/voice/" icon="mic" tint="plum" badge="experimental" >}}Speak instead of typing, hands-free. This mode is experimental.{{< /card >}}
{{< /card-grid >}}

## How you stay in control

- **Show me never changes anything.** At the **Show me** level, Lumen answers, points and opens screens. That's all.
- **Nothing runs until you say so.** At the **Do it** level, Lumen shows its plan first. You choose **Run** or **Not now**.
- **Some controls are off limits.** Lumen won't press controls that delete, publish, pay, sign, approve or change account ownership, even with your approval. The app and the server both check this.
- **It's your session.** Lumen can only do what you can do in the app, and it works where you can see it. Close the app and it stops.

## FAQ

{{< faq question="Is this the same as asking a question in chat?" >}}
No. Chat answers clinical and work questions. **Ask Lumen** helps you use the app itself: where things are, how they work, and doing steps in the app for you. To find a specialist, skill or tool for a task, start from [Explore](/skills-and-specialists/explore/).
{{< /faq >}}
{{< faq question="Does Lumen keep working in the app if I close it?" >}}
No. Steps in the app run in the app you have open. If you close it, they stop. Long specialist work runs on Lumen's servers instead; see [Working with a specialist](/skills-and-specialists/working-with-a-specialist/).
{{< /faq >}}

## Next steps

{{< related "/pilot/show-me-and-do-it/" "/pilot/feature-map/" "/pilot/satellite/" "/getting-started/first-chat/" >}}
