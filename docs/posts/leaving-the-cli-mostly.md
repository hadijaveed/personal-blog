---
authors:
  - hjaveed
hide:
  - toc
date: 2026-12-25
readtime: 4
slug: leaving-the-cli-mostly
comments: true
description: I told everyone not to fear the CLI. Now most of my personal work happens in T3 Code and Claude Projects. What changed, what stays on my own server, and what's still hard.
---

# I'm Leaving the CLI. Mostly.

A few months ago I wrote a post telling you [not to fear the CLI](claude-codex-setup-dont-fear-the-cli.md). I meant it. I ran every agent I had in a terminal, in [Herdr](https://herdr.dev/){:target="\_blank"} panes, on [a server I rent](agent-computer-in-the-cloud.md).

Most of my personal work doesn't happen there anymore. It happens in a UI, and a lot of it happens on my phone.

<!-- more -->

## The phone broke it

Herdr is still great at a desk. But so much of my day now starts on mobile, and a wall of panes on a phone screen is a pain.

So I tried [Rex](https://superlogical.com/rex){:target="\_blank"}, the new terminal from Mitchell Hashimoto and the team behind Ghostty. I like how it's built. A Rex server runs on your machine and keeps the sessions alive, and native apps on the Mac and iPhone attach to it over SSH or Tailscale. You close the laptop, open the phone, and your session is still there.

Rex fixed the connection. It didn't fix my head. I still had a pile of tabs and CLIs, and I was the one remembering which agent was doing what and which one was waiting on me.

It turns out I'm not alone. Boris Cherny, who created Claude Code, [posted this week](https://x.com/bcherny/status/2135821783450460597){:target="\_blank"} that he used to cycle through "a bunch of terminal tabs with many checkouts of the same repo" to keep his Claudes unblocked. Now he does 95% of his work in Claude Projects. If the person who built the CLI has moved on from the tabs, I feel a little better about it.

## T3 Code won me over

I was never a T3 Stack person, and I haven't bought into everything Theo has built. But [T3 Code](https://github.com/pingdotgg/t3code){:target="\_blank"} beat everything else I tried.

It's open source, and it sits on top of the agents you already use. The T3 Code server runs on my machine, and so do Antigravity, Claude Code and Codex. My laptop and phone are just windows into it, showing the same threads. The mobile app is what got me. I open it, I see what needs me, I answer, I close it.

Running on my machine is the key part for me. My agents are only useful if they can reach my databases and the other tools I work with. My server is locked down, with rules about what it can talk to and what can talk to it. An agent running in Claude's cloud sits outside of that, so for this work it's not an option. With T3 Code I get the nice UI, and the agents stay where the connections already are.

It also lets me stop caring which CLI I'm in. This is roughly how I split things today:

- **Gemini** for most of my personal knowledge work: email, research, writing.
- **Claude** for implementation. Mostly Opus 5.5. I use 5.6 too, but I haven't seen a step change.
- **GPT-6.3 Astra** for a few things, like building videos and some knowledge work.

## Claude Projects for the big stuff

For long-horizon work I use the new [Claude Projects](https://claude.com/resources/articles/projects-redesigned){:target="\_blank"}, as long as there's no patient data or anything proprietary involved, and it doesn't need my databases.

The UX is amazing. It feels like starting a persistent agent that just works. You talk to one main conversation, it spins off threads, and it keeps track of the PRs. I don't manage tabs. I ask how it's going.

## What stays on my server

The CLI isn't gone. Anything that touches HIPAA or proprietary work stays on dedicated servers behind Tailscale, and there I still use a terminal.

Connectivity is one reason. Compliance is the other. Anthropic's docs list the new Projects as [not available](https://support.claude.com/en/articles/17318731-unified-claude-coverage-for-hipaa-customers){:target="\_blank"} under their HIPAA setup, and Claude Managed Agents [isn't eligible for a BAA](https://platform.claude.com/docs/en/managed-agents/overview){:target="\_blank"} yet. Both are in beta. I don't think they're enterprise ready, but they're a sneak peek of where we're going.

I'd say the same to anyone, even without patient data. Don't hand your whole life to Claude, or ChatGPT, or any one model. Keep a harness you control. The model call still leaves your machine, but your files, history and skills don't have to live with one vendor. There are plenty of good options now, and T3 Code is one of them.

## Starting is easy. Reviewing is hard.

If an idea comes to me in the shower and my phone is within reach, I whisper it into one of these threads with [Wispr Flow](https://wisprflow.ai/){:target="\_blank"} and it's running before I'm dry. Kicking off work has never been easier.

The cost moved to the other end. I don't mean code review. For me, reading code line by line isn't where the value is anymore. I mean these:

- Is this spec what the client actually wants, and does it solve their problem?
- Does the UI make sense to the person using it?
- Is the architecture right? How is the data processed, and can we trace where it came from?

That's cognitively very tough work. As a CTO I'm doing it in between all the other decisions the team needs from me, and ten agents finishing at once doesn't help.

What I want is something that makes a decision as easy to make as the work was to start. I don't know what that UX looks like. Today it's HTML artifacts and a lot of text, and I still lose track of what I was supposed to look at.

## I'll probably switch again

I think models will eat a lot of these harnesses and tools as they get smarter. Maybe T3 Code too. This is just what I'm using right now.

The part I'd hold on to is owning the server and the context. The app on top can change every few months, and for me it does.

If you've found a good way to review what your agents build, I'd love to hear it. That's the one I haven't figured out.
