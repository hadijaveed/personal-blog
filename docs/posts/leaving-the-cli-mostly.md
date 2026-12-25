---
authors:
  - hjaveed
hide:
  - toc
date: 2026-12-25
readtime: 7
slug: leaving-the-cli-mostly
comments: true
description: Six months after telling everyone not to fear the CLI, most of my personal agent work has moved to T3 Code and Claude Projects. Why the tab model broke, what stays on my own servers, and why reviewing decisions is now the hard part.
---

# Why I'm Mostly Leaving the CLI

Six months ago I wrote a post telling people [not to fear the CLI](claude-codex-setup-dont-fear-the-cli.md). I was all in on the terminal back then, running coding agents in split panes inside Ghostty and later in [Herdr](https://herdr.dev/){:target="\_blank"} on [my Linux box in Virginia](agent-computer-in-the-cloud.md). Today, most of my personal and day-to-day agent work doesn't happen in a terminal anymore. It happens in a UI, and a lot of it starts on my phone.

<!-- more -->

## Why the tab model stopped working

Herdr is still great at a desk with a wide monitor and a keyboard. The problem is that a big chunk of my day now starts on mobile, and opening a terminal multiplexer full of panes on a small screen wears you down fast.

So I gave [Rex](https://superlogical.com/rex){:target="\_blank"} a serious shot. Mitchell Hashimoto and his team at Superlogical built it on `libghostty` with a client-server architecture that I really admire. A server runs on your machine and keeps your shells alive, while native Mac and iPhone apps attach over Tailscale or SSH. You close the laptop, open your phone, and your sessions are still right there.

Rex solved the connection and rendering problem, and I still felt worn out using it. Even with built-in status indicators telling you which pane is running or blocked, juggling six or eight CLIs across tabs and repos on a phone still makes you the scheduler. You're the one holding the map in your head of which branch belongs to which task, which thread is safe to ignore, and what actually needs a decision right now.

I don't think it's just me. Boris Cherny, who created Claude Code, [posted this week](https://x.com/bcherny/status/2135821783450460597){:target="\_blank"} that he used to cycle through terminal tabs and multiple checkouts of the same repo to keep his sessions unblocked, and now does 95% of his work in Claude Projects (with the rest through Slack tags, keeping the local terminal for work that has to happen locally). When the person who built the CLI stops juggling terminal tabs, that tells you the tab model ran out of road.

## T3 Code won me over

I'll admit I didn't see this one coming. I was never a T3 Stack person, and I haven't bought into everything Theo has shipped over the years. Still, [T3 Code](https://github.com/pingdotgg/t3code){:target="\_blank"} beat every other interface I tried.

It's open source, it doesn't resell tokens, and it sits on top of the agent CLIs you already pay for. In my setup, the T3 Code server runs directly on my own Linux machine alongside Antigravity, Claude Code, and Codex. My laptop and phone are just windows into that same server over Tailscale, showing the exact same threads. The mobile app is what got me: I open it, see which thread needs me, reply, and put the phone away without fighting terminal panes.

Running on my own machine is the non-negotiable part. My agents are only useful if they can reach my dev databases, internal tools, and local services. That box sits behind strict rules about what it can talk to and what can talk to it, so an agent running in Claude's cloud is on the wrong side of the wall and can't do half the work I need. With T3 Code I get a good mobile and desktop UI while the agents stay right where the connections already live.

It also stops me from hopping between CLIs all day. Everything lives in one surface, and I can switch models inside the same thread depending on the job. Right now I mostly use Gemini for personal knowledge work (email, research, writing), Claude for implementation (mostly Opus 5.5, since I've been trying Opus 5.6 since it dropped this week and haven't felt a real step change yet), and GPT-6.3 Astra for video tasks and a slice of knowledge work.

## Where Claude Projects fits, and where it doesn't

For bigger, long-horizon work that doesn't touch patient data, proprietary systems, or my local databases, I've been using the redesigned [Claude Projects](https://claude.com/resources/articles/projects-redesigned){:target="\_blank"}.

The UX is genuinely impressive. Anthropic turned Projects from a folder of chats into a persistent coordinator. You talk to one main thread, give it a larger goal, and it scopes the work, spins off parallel cloud threads on their own branches, and keeps track of the pull requests for you. Instead of babysitting eight tabs, it feels like spinning up a persistent agent that handles its own coordination and checks in when it needs a call from you.

Still, I can't put everything there. Connectivity is one blocker. Compliance is the other. Under Anthropic's [HIPAA coverage docs](https://support.claude.com/en/articles/17318731-unified-claude-coverage-for-hipaa-customers){:target="\_blank"}, classic Projects inside chat can be covered under an Enterprise BAA, while the newer redesigned Projects beta is excluded, and [Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview){:target="\_blank"} isn't eligible for a BAA at all. Both are still early. They aren't enterprise-ready for healthcare yet, though they're a pretty clear sneak peek of where this whole category is heading.

That's the "mostly" in the title. Anything touching HIPAA or sensitive production healthcare infrastructure stays on dedicated, locked-down servers, and there I still stick to the CLI without wiring up extra UI harnesses.

Even if you never touch patient data, I'd give the same advice I gave when I wrote about [personal agent harnesses](personal-agents-are-a-ux-innovation.md): don't hand your entire working life to Claude, ChatGPT, or any single vendor. Keep a harness running on a machine you control. Yes, the model call still leaves your server, and self-hosting means you own the maintenance and security yourself. In return, your files, credentials, history, and skills don't live inside one company's cloud, and you can swap models whenever the leaderboard shifts.

## The bottleneck moved past code review

Back in June, I wrote that since you're no longer typing most of the code, your job is to review diffs as fast as you can with tools like LazyGit, `hunk`, and `lumen`. Six months later, even that framing feels behind where my day actually goes.

Starting work has gotten almost too easy. If an idea hits me in the shower and my phone is nearby, I'll dictate it into a thread with [Wispr Flow](https://wisprflow.ai/){:target="\_blank"} and an agent is already building before I'm dry.

The friction moved to the other end, and I don't mean reading every line of diff. To be clear, in healthcare you can't ship unverified code, and agent-on-agent review has real blind spots when one model writes a subtle bug and another rubber-stamps it. High-stakes boundaries like auth, billing logic, and data security still get real human eyes alongside automated tests and CI. What changed is where my own scarce hours as a CTO actually create value. Most of the time, the hard work isn't reading syntax. It's making judgment calls across three things:

- **Spec review:** Does what we're building actually solve the client's problem, or did it just satisfy the literal prompt?
- **UI and UX review:** Does this flow make sense to a real person using it on a busy day, or does it only look plausible in a demo?
- **Architecture and data provenance:** How is data moving through the pipeline, where did each number come from, and can we trace it cleanly when something looks wrong?

That kind of review is cognitively exhausting, especially while making dozens of other decisions for the team every day. And if I'm honest with myself, part of the pain is self-inflicted. Making it effortless to kick off tasks from my phone means I can easily end up with six or ten agents finishing at once, dumping all those decisions on my desk at the same time. The ceiling here might not even be CLI versus GUI. It might be human work-in-progress limits.

I want an interface where reviewing and deciding feels as fast as kicking off a thread, and I honestly don't know what that UX looks like yet. Right now we're using rendered HTML artifacts, preview links, and walls of markdown text, and I still lose track of what I'm supposed to inspect next.

## Where I land

There's a decent chance my setup looks completely different six months from now. As models get smarter, I expect them to eat a lot of the harnesses and wrapper tools we rely on today, maybe T3 Code included. The interface on top is temporary.

The part worth holding onto is owning the server, the connections, and the context underneath. You can swap the app on top every few months, and for me that's basically been the cadence.

If you've found a workflow or UI that actually lowers the cognitive load of reviewing specs, UX, and architecture across parallel agents, I'd love to compare notes. That's the one piece I still haven't figured out.
