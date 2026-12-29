<div align="center">

<img src="docs/img/icon-256.png" width="128" alt="Moonstone icon">

# Moonstone

**A local voice control panel for your Claude Code sessions, across every machine you own.**

[![License: MIT](https://img.shields.io/badge/license-MIT-9b7bff.svg)](LICENSE)
![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows-2ee6d2.svg)
![Node](https://img.shields.io/badge/node-%E2%89%A518-ffb547.svg)
![Dependencies](https://img.shields.io/badge/npm%20dependencies-0-5aa2ff.svg)
[![OpenSSF Scorecard](https://img.shields.io/ossf-scorecard/github.com/nicedreamzapp/moonstone?label=OpenSSF%20Scorecard)](https://scorecard.dev/viewer/?uri=github.com/nicedreamzapp/moonstone)

[Website](https://nicedreamzapp.github.io/moonstone/) · [What's new](#whats-new) · [Where it's going](#where-its-going) · [Quick start](#quick-start) · [Configuration](#configuration) · [Security](#security-model)

<a href="https://www.youtube.com/watch?v=EuB1J7-q_CU"><img src="docs/img/video-thumb.jpg" width="640" alt="Watch the 30 second Moonstone video on YouTube"></a>

<sub>Watch the 30 second tour on YouTube</sub>

<img src="docs/img/hero.png" alt="Moonstone: the session list across three machines next to an open conversation" width="100%">

</div>

<a id="why"></a>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s01-banner-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s01-banner-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s01-banner.svg" width="100%" alt="01. Why we built it. One window for every Claude Code session"></picture>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s01-r1-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s01-r1-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s01-r1.svg" width="100%" alt="One window. Every session on every machine, the ones that need you on top. Hands-free. Send the next instruction by voice and hear the answer read back. Nothing to install. One Node file, one HTML file. No npm packages, no build, no cloud."></picture>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s01-r2-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s01-r2-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s01-r2.svg" width="100%" alt="The problem. Too many terminals on too many machines. Which one is waiting? Which one finished? Local models too. Models on your own GPU sit in the same list as Claude. Private by design. Binds to 127.0.0.1. Machines talk over SSH tunnels you already trust."></picture>

<img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s01-rule.svg" width="100%" alt="">


<a id="whats-new"></a>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s02-banner-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s02-banner-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s02-banner.svg" width="100%" alt="02. What&#x27;s new in the console. Accounts, a model picker, live ETAs and the iPhone"></picture>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s02-r1-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s02-r1-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s02-r1.svg" width="100%" alt="Model picker. Claude, free cloud models and models on your own Mac, with the allowance left on each. Two accounts, one Auto. New chats go to the least-used Claude account and move over at 90%. Usage at a glance. 5-hour and weekly % left for every account, with time to reset."></picture>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s02-r2-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s02-r2-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s02-r2.svg" width="100%" alt="Finish times. Working cards say &quot;done ~5:46 PM&quot; with a progress bar, not how long ago. Tap answers. The options in Claude&#x27;s question become buttons. Typing always wins. Stall watch. A STALLED or LONG TOOL badge when a chat goes quiet too long."></picture>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/main/assets/readme/s02-r3-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/main/assets/readme/s02-r3-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/main/assets/readme/s02-r3.svg" width="100%" alt="Auto, free and fast. Free cloud models are re-timed every 6 hours. The fastest one that can see and use tools gets picked, new free promos included. Slow models hand off: no first word in 10 seconds and Claude takes over."></picture>

<table><tr><td width="50%"><img src="docs/img/picker.png" alt="The Choose a model pop-up with Auto, one card per account and a local model"></td><td width="50%"><img src="docs/img/requests.png" alt="The Requests list with four done requests and the subjects the chat covered"></td></tr><tr><td width="50%"><img src="docs/img/background-work.png" alt="A working chat with an agent card and a build task card, each with a progress bar and finish time"></td><td width="50%" align="center"><img src="docs/img/phone.png" alt="Moonstone on an iPhone: a YOUR TURN card with tap answers" width="70%"></td></tr></table>

<img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s02-rule.svg" width="100%" alt="">


<a id="where-its-going"></a>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s03-banner-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s03-banner-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s03-banner.svg" width="100%" alt="03. Where Moonstone is going. Your own HQ in your pocket"></picture>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s03-r1-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s03-r1-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s03-r1.svg" width="100%" alt="Think it, say it, done. You talk, the work runs on the best machine, the answer comes back out loud. HQ in your pocket. Moonstone for iPhone runs its engine on the phone, no terminal anywhere. Any brain for the job. Claude, local models, Grok and free hosted models in one list, with an auto picker coming."></picture>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s03-r2-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s03-r2-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s03-r2.svg" width="100%" alt="Every device is yours. Phones, a TV, a spare old iPhone: all part of your own computer. Built for what&#x27;s coming. Made for the day today&#x27;s best model runs small on a phone. Depend on no one. Open parts, our own keys, our own machines. Outside pieces are named with a plan to replace them."></picture>

<details>
<summary><b>The departments and the family of tools</b></summary>

🧩 **The departments** · Moonstone grows from several angles at once, and each one is live or underway:
- **Every machine:** the All screen covers every machine.
- **Voice:** push to talk with spoken answers.
- **Answers:** tap buttons for answers, with typing always winning.
- **Jobs:** live cards with an ETA for every background job.
- **Limits:** keep-going when Claude hits its limit, plus a fresh-chat handoff.
- **Models:** local and hosted models side by side.
- **Phone:** guarded control of the phone itself.

🔗 **One family** · Moonstone is the control room for a set of local-first tools:
- [claude-code-local](https://github.com/nicedreamzapp/claude-code-local): the brain on your own machine.
- [NarrateClaude](https://github.com/nicedreamzapp/NarrateClaude): ears and a voice.
- [browser-agent](https://github.com/nicedreamzapp/browser-agent) and [browser-broker](https://github.com/nicedreamzapp/browser-agent/tree/main/broker): hands in your real browser.
- [FiaOS](https://github.com/nicedreamzapp/FiaOS): any of your machines from a browser tab.
- [claude-screen-to-phone](https://github.com/nicedreamzapp/claude-screen-to-phone): your sessions over iMessage.
- [claude-failover](https://github.com/nicedreamzapp/claude-failover): keeps the work going when Claude runs out.

🛡️ **Depend on no one** · If we can build a piece on open parts with our own keys and our own machines, we build it. Every outside piece we still use is named, with a plan to replace it.

</details>

<img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s03-rule.svg" width="100%" alt="">


<a id="sessions"></a>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s04-banner-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s04-banner-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s04-banner.svg" width="100%" alt="04. Every session, every machine, one list. Grouped by machine, sorted by what needs you"></picture>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s04-r1-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s04-r1-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s04-r1.svg" width="100%" alt="Sorted by need. Permission prompts first, then errors, new answers, working, idle. Grouped by machine. Live GPU gauge and RAM bar on every machine, measured like Activity Monitor. Model colours. Each card wears its model&#x27;s colour and tag, the machine colour as its ring."></picture>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s04-r2-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s04-r2-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s04-r2.svg" width="100%" alt="Two kinds of sessions. Headless ones Moonstone owns, and terminal ones it reads and can take over. Smart launchers. A star marks the least busy machine. Tap a chip to pin one. Warm spares. One idle claude per launcher, so a new chat skips the startup wait."></picture>

<p align="center"><img src="docs/img/sessions.png" alt="Session list grouped by machine with GPU and RAM gauges" width="420"></p>

<details>
<summary><b>How the list works</b></summary>

🖥️ **Grouped by machine** · Each machine has a live GPU gauge (macOS) and a RAM bar. RAM is measured the way Activity Monitor counts "Memory Used", so a model that is loaded but idle still shows up.

🔀 **Two kinds of sessions** · *Dock* sessions are headless `claude -p` processes that Moonstone starts and owns. *Terminal* sessions are Claude Code processes already running in a terminal; Moonstone reads their transcripts, and typing into one stops the terminal copy and resumes the same conversation inside Moonstone with its full history.

🚀 **Launchers** · Launchers start new sessions. A launcher that exists on several machines gets machine chips; the starred chip is the least busy machine (fewest sessions working, then lowest GPU, then your preferred order). Tap a chip to pin a launcher to a machine.

⚡ **Why warm spares** · Loading MCP servers can take a while, so Moonstone keeps the spare ready.

</details>

<img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s04-rule.svg" width="100%" alt="">


<a id="conversations"></a>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s05-banner-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s05-banner-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s05-banner.svg" width="100%" alt="05. Conversations and approvals. Answers up front, approvals in one tap"></picture>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s05-r1-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s05-r1-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s05-r1.svg" width="100%" alt="Real approvals. Permission prompts arrive as Allow / Don&#x27;t cards. Nothing is auto-approved. Your turn. A pulsing blue badge and a banner quoting the question when Claude needs you. Background work. Live cards for agents and jobs, with the latest step, a progress bar and an ETA."></picture>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s05-r2-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s05-r2-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s05-r2.svg" width="100%" alt="Requests checklist. Every chat tracks what you asked for, like 3/4 done. Safe to close. A green pill when every request is done and nothing is running. When Claude runs out. A chat that hits the limit keeps going on a local model, then hands back."></picture>

<p align="center"><img src="docs/img/conversation.png" alt="A conversation with folded work, the model pill, a background job card and the Requests pill" width="100%"></p>

<p align="center"><img src="docs/img/permission.png" alt="A session asking permission to run a command, with Allow and Don't buttons" width="100%"></p>

<details>
<summary><b>Everything a conversation does</b></summary>

🔐 **Permission prompts** · Permission prompts arrive as an Allow / Don't card. Moonstone runs Claude Code with `--permission-prompt-tool stdio`, so it answers the real prompt; nothing is auto-approved. Questions Claude asks with options (`AskUserQuestion`) show up as buttons.

🔵 **Your turn** · When the latest answer ends by asking you something, the session gets a pulsing blue YOUR TURN badge in the list, sorted right under NEEDS YOU, with "Waiting on you:" and the question as its last line. Inside the chat, a banner quoting the question sits above the message box, and the tab title starts with "● Your turn", so you can tell from another window. The question is cut at a real sentence end, so a version number or "e.g." inside it no longer chops it short.

⏳ **Background work stays visible** · When Claude starts a background agent, a `run_in_background` command or a monitor, a card pinned to the bottom of the chat shows it until it finishes. The card has a pulsing dot, its latest step ("Reading huggingface.co/...", or the last line of the command's output) with how long ago that changed, a progress bar, and an ETA with a finish time that ticks every second. Moonstone reads all of this from the session transcript, so nothing has to be registered. The ETA comes from a `~5m` hint in the task description if there is one, otherwise from the median time of past tasks of the same kind (kept in `bg-history.json`). A long script running outside a session can report its own progress with `tools/job start <id> "what it's doing" --total N`, `tools/job tick <id> <done>` and `tools/job done <id>`. The cards fold into one small "● 2 working" pill until you tap it, and each agent card carries a badge for the model doing the work (Opus, Sonnet, Haiku). A card only stays while its work is provably alive: the chat's Claude process is running and was already running when the work started, an agent has written something in the last 20 minutes and did not stop on a usage limit, and it is younger than a few hours. Work that died quietly stops pulsing on its own. When the turn has ended but its agents or tasks are still going, the chat says so in violet: a pulsing badge in the list with the time left and a progress bar, a violet dot on its chip in the chat switcher, and a violet "still working in the background" pill in the chat. A chat that is waiting on you while its agents run keeps its YOUR TURN or NEEDS YOU badge and gets the violet dot beside it. Such a chat is never Safe to close and never moves to the Done list until the work reports back.

🔢 **Live token count** · The Working line counts tokens as they stream and ticks the seconds, with a pill for the model doing the work beside them (the same pill sits in the chat header), and every finished answer shows what it cost.

🏷️ **Subjects and requests** · Every chat gets a short subject from your first real message, refined once by Haiku (rename it with a tap, and your name wins). Next to it, a Requests pill keeps a checklist of what you asked for in that chat, with "3/4" done. Haiku reads only when you said something new, and a short "ok" or "continue" never counts as a request. Long chats change their mind, so a request a later one replaced shows as replaced, one you called off as cancelled, one whose only remaining step is someone else's (a store review, a delivery) as waiting, and one handed to another chat as sent. None of those count against the total. A Subjects panel lists what the chat covered, in order; tap one to jump there.

🟢 **Safe to close** · If you ask Claude (in your `CLAUDE.md`) to end status messages with a line like `CLOSE: safe` or `CLOSE: not yet - waiting on the deploy`, Moonstone reads it: a green "Safe to close" pill in the list and the chat, or the reason it is still open. Tap the pill in the chat to close it. A message that still asks you something is never safe.

🗂️ **Done list** · A chat you close moves into a small Done list under its machine, history intact, with a Reopen button. Chats are never closed for you by default; set `done.autoClose` to `true` and a chat whose requests all read done and that has sat idle for an hour moves there by itself. Nothing is ever tidied away while it is working, waiting on you, has open requests, background work or messages waiting, and anything new in a closed chat brings it straight back. Each Sunday the Done list drops chats closed more than a week ago; transcripts stay on disk.

🔁 **One tap between chats** · Inside a chat, every open chat on every machine sits in a row under the header, coloured by machine, with dots for the ones that need you. Switching is one tap instead of going back to the list.

🧹 **Fresh chat** · When a chat's memory passes 25% and nothing runs in the background, it offers one "Fresh chat" pill. Tap it and the chat writes a short handoff note, then a new chat in the same folder starts from that note.

🛟 **When Claude runs out** · Point `fallback` at one of your local pipe launchers and a chat that hits the usage limit keeps going in the same card on that model, which is told which transcript to pick up from. Its replies sit under a banner with a "Back to Claude" button, and once the limit resets (or any chat on the machine gets a real Claude answer) the next message goes back to Claude.

📎 **Photos and files** · The + next to the message box attaches photos or files. They are saved on the machine running that chat, wait as thumbnails until you send, and reach Claude as file paths it can open. Drop or paste a picture anywhere on the window to attach it, and tap one to see it full size. Drop any other file, folder or app and its full path lands in the box, the way a terminal does it. A message you send while Claude is still working stays on screen, marked "waiting", until the transcript holds it, even across a page reload.

</details>

<img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s05-rule.svg" width="100%" alt="">


<a id="voice"></a>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s06-banner-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s06-banner-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s06-banner.svg" width="100%" alt="06. Voice in, voice out. Push to talk, and answers read back"></picture>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s06-r1-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s06-r1-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s06-r1.svg" width="100%" alt="Push to talk. Tap the mic, talk, tap again to send. Enter does the same. Narration. Tap the speaker and every finished answer is read aloud. Stays local. Whisper and Kokoro run on your own machines."></picture>

<details>
<summary><b>How the mic and narration work</b></summary>

**Push to talk.** Tap the mic, talk, then tap it again and it stops listening and sends. Pressing Enter while the mic is listening does exactly the same thing. Tapping the mic also silences narration right away, and nothing is read aloud while the mic is on. While you dictate, the conversation holds still instead of redrawing under your words, then catches up a moment later. Moonstone tries three paths, best first:

1. **Your OS's own dictation.** On macOS a small signed helper app opens the focused app's *Edit* menu and clicks *Start Dictation* or *Stop Dictation*, then checks that it really changed: a microphone running in CoreAudio counts as on, otherwise a freshly opened menu decides (the menu label can lag a moment, so it is read again after it settles). It presses only once, because a second press would toggle dictation back. If the stop cannot be confirmed you get a note to tap the mic again. On Windows it presses Win+H. Words type straight into the message box at native speed.
2. **The browser's speech recognition**, where the browser can actually run it. On a phone this is the first choice, started inside the tap itself because iOS only lets a page use the mic in direct response to one. If it fails once, Moonstone remembers and stops trying it.
3. **Local Whisper.** The browser records, posts the audio to `/api/stt`, and the server runs `ffmpeg` and `mlx_whisper` (`mlx-community/whisper-large-v3-turbo` by default) on the same machine. While you talk it keeps re-transcribing what you have said so far, one request at a time, so the words trail your voice instead of arriving at the end. Recordings are capped at two minutes.

**Narration.** Tap the speaker in a conversation and every answer that finishes from then on is read aloud. The server sends the text, split into sentences, to a local TTS server (Kokoro, voice `af_heart` by default) and plays the WAVs back in order. Code blocks are skipped and links become "a link". With Moonstone open on several machines, only the window you touched last speaks. Tap the mic to cut it off mid sentence. Local-model chats get one more step first: their answers tend to read like a log file, so the server has a small local model (`speak` in config.json) rewrite each one as a few plain spoken sentences, then strips any file paths, ports, ids and long numbers that are left. With no `speak` model set, the strip step runs alone. Missed an answer? **Hear again** reads the last one from the top.

<img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/5c77882590db9d36e33f75775f3816a4e3b4aaf5/assets/readme/s04-rule.svg" width="100%" alt="">

</details>

<img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s06-rule.svg" width="100%" alt="">


<a id="local-models"></a>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s07-banner-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s07-banner-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s07-banner.svg" width="100%" alt="07. Local models and how it fits together. Same list as Claude, one server per machine"></picture>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s07-r1-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s07-r1-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s07-r1.svg" width="100%" alt="Any local server. llama.cpp, Ollama, LM Studio, MLX chat loops or any OpenAI-style endpoint. Idle unload. Idle models unload after 15 minutes. The chat stays, the next message reloads. Frozen model watch. A model that goes quiet gets flagged, and a stuck hosted one is stopped."></picture>

<details>
<summary><b>Launcher kinds, keys and model details</b></summary>

💤 **Idle unload** · Local models are memory hungry, so a local pipe chat's model is unloaded after 15 idle minutes (`localIdleMinutes`) and a server Moonstone started is stopped after 30. The chat itself stays open with its history and a small "unloaded" tag; the next message loads the model again and goes in once it is ready (the launcher gets `MOONSTONE_CHAT_ID`, so it can pick its own conversation back up). If a model quits while loading, the chat says so instead of waiting forever.

🧊 **Frozen model watch** · A busy chat's Working line says "no reply for 40s" once it has been quiet for 30 seconds (an open tool step counts as work). A pipe chat on a hosted model (group `cloud` or `free`, or any launcher with `"watch": true`) is stopped after 3 minutes of silence or 150 seconds of failed retries, and the chat says which model froze and which other model on that computer is ready. Tune it with `freeze`.

🎨 **Model colours** · Every card on the list is filled with its model's colour and a short tag (CL, GEM, QWN, LLA...), with the machine's colour as the ring, and models that sat idle show "unloaded". Inside a chat, a small tag names the machine, the model and whether it is working, and a × closes the chat in two taps. Every answer has a copy button, the chat holds still while you select text in it, and on a phone the voice stops the moment you tap into the box to dictate or type. A chat started from a page stays on that page's computer.

🧩 **Same server everywhere** · Every machine runs the same server.js.


| Launcher kind | What it runs |
|---|---|
| `claude` | A headless Claude Code session (`claude -p --input-format stream-json --output-format stream-json`) |
| `pipe` | A script that reads one line on stdin and prints `›` when it is ready for the next. Good for a llama.cpp or MLX chat loop. |
| `api` | Any OpenAI-style `/v1/chat/completions` server (llama.cpp `llama-server`, Ollama, LM Studio). With a `serve` command, Moonstone starts the server on the first message. |
| `open` | Opens an app on that machine. |

🔑 **Keys and hosted models** · A `claude` launcher with `keyEnv` runs Claude Code on that API key instead of your plan, and the chat keeps it across restarts. An `api` launcher can also point at a hosted `https` endpoint with `keyEnv`. Keys come from the environment or from an `envFile` (`KEY=value` lines) you keep outside any synced folder; they never go in `config.json`.

📟 **Pipe scripts can report back** · A pipe script can print two invisible codes the window never shows: `ESC ] 7717 ; tok=N BEL` for the live token count, and `ESC ] 7717 ; ctx=used/limit BEL` for the memory meter. Progress bars from model libraries are filtered out.

</details>

<details>
<summary><b>Architecture</b></summary>

```mermaid
flowchart LR
  subgraph You
    B[Browser window<br/>public/index.html]
  end
  subgraph M1["Machine 1 (the one you open)"]
    D1[Moonstone server<br/>server.js :8899<br/>127.0.0.1 only]
    C1[claude -p<br/>stream-json]
    L1[Local models<br/>pipe scripts / llama-server / Ollama]
    S1[mlx_whisper + ffmpeg]
    T1[Kokoro TTS]
    H1[Moonstone Dictate.app<br/>clicks the Edit menu dictation item]
  end
  subgraph M2["Machine 2"]
    D2[Moonstone server :8899]
    C2[claude -p]
  end
  subgraph PC["Windows PC"]
    D3[Moonstone server :8899]
    C3[claude.exe -p]
  end
  B <-- "HTTP + SSE" --> D1
  D1 <--> C1
  D1 <--> L1
  D1 --> S1
  D1 --> T1
  D1 --> H1
  D1 <-- "SSH reverse tunnel<br/>127.0.0.1:18899" --> D2
  D1 <-- "SSH reverse tunnel<br/>127.0.0.1:18898" --> D3
  D2 <--> C2
  D3 <--> C3
```

Every machine runs the same `server.js`. The one you open in the browser lists its peers in `config.json`, polls each peer's `/api/local`, relays their change events, and forwards any request for a session named `<peer>~<id>` to that peer. Transcripts are read from `~/.claude/projects/**/<session>.jsonl` incrementally, so a dock session and a terminal session look the same.

<img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/5c77882590db9d36e33f75775f3816a4e3b4aaf5/assets/readme/s05-rule.svg" width="100%" alt="">

</details>

<img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s07-rule.svg" width="100%" alt="">


<a id="quick-start"></a>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s08-banner-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s08-banner-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s08-banner.svg" width="100%" alt="08. Quick start. One line on a Mac or Windows PC"></picture>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s08-r1-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s08-r1-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s08-r1.svg" width="100%" alt="Node 18+. Plus Claude Code installed. That&#x27;s it. localhost:8899. One command installs it and keeps it running. Try the demo. node tools/demo-server.js shows the real UI with made-up sessions."></picture>

You need Node 18 or newer and [Claude Code](https://docs.claude.com/en/docs/claude-code) installed.

**One line on a Mac** (clones to `~/moonstone`, writes a starter `config.json`, puts `chat-send` in `~/.local/bin`, runs it as a LaunchAgent on port 8899):

```bash
curl -fsSL https://raw.githubusercontent.com/nicedreamzapp/moonstone/main/install.sh | bash
```

Uninstall: `curl -fsSL https://raw.githubusercontent.com/nicedreamzapp/moonstone/main/uninstall.sh | bash` (add `-s -- --purge` to also delete the folder with its config and state). `DOCK_PORT`, `MOONSTONE_DIR` and `MOONSTONE_AUTOUPDATE=1` (runs `updater.js` every 5 minutes) are listed at the top of [`install.sh`](install.sh). By hand:

```bash
git clone https://github.com/nicedreamzapp/moonstone.git
cd moonstone
cp config.example.json config.json   # edit launchers and peers, or start with {}
node server.js
```

Open **http://localhost:8899**. Set `DOCK_PORT` to use another port.

**Windows, one line in PowerShell.** It checks for Node 18+, clones Moonstone to `%USERPROFILE%\moonstone`, writes a starter `config.json`, and adds two hidden Task Scheduler tasks: one runs the server at logon, one runs `updater.js` every 5 minutes.

```powershell
irm https://raw.githubusercontent.com/nicedreamzapp/moonstone/main/install.ps1 | iex
```

Uninstall (keeps your folder, config and history unless you add `-Purge`): `powershell -ExecutionPolicy Bypass -File $HOME\moonstone\uninstall.ps1`

Want to look around first? `node tools/demo-server.js` serves the real UI on http://localhost:8890 with made-up sessions. That is what the screenshots here were taken from.

<details>
<summary><b>Linking machines, chat messages, updates, the dictation helper and Windows notes</b></summary>

#### Linking machines

Run `node server.js` on each machine. On the machine you will open in the browser, give each peer a local port and forward it over SSH. From the peer:

```bash
ssh -N -R 18899:127.0.0.1:8899 you@main-machine
```

or from the main machine:

```bash
ssh -N -L 18899:127.0.0.1:8899 you@peer-machine
```

Then list it in `config.json` as `{"id": "m2", "name": "M2", "url": "http://127.0.0.1:18899"}`. A peer that does not answer shows as offline; its sessions come back when the tunnel does. Run the tunnel under `launchd`, `systemd` or `autossh` if you want it to survive reboots.

#### Messages between chats

Every chat has an id that works from any machine, like `m1~c84627d9` (a Moonstone chat) or `m1~t:05785fee` (a terminal one). From inside a chat, Claude can hand another chat a result with `chat-send <id> "text"`. The server delivers it locally or carries it to the other machine over the tunnel it already has. An idle chat gets it as a new turn, clearly marked as coming from another chat and not from you; a busy or terminal chat gets it on its next turn. `chat-send status` shows receipts (queued, delivered, read), `chat-send list` shows every live chat and its id.

A few guards keep this sane: a chat you are typing in is never woken, nor one waiting on you, a sender gets a few wakes per 10 minutes, and a back-and-forth stops after three hops. A chat acts on a message only if it is about the job it was started for; anything else it ignores without mentioning it, so a message never pulls a chat off your task. Set `chatMail.repliesOnly` if you want a chat to accept messages only from a chat it messaged first.

To set it up, put `chat-send` on your PATH and add the hook:

```bash
mkdir -p ~/.local/bin ~/.claude/hooks
printf '#!/bin/sh\nexec node "%s" "$@"\n' "$PWD/tools/chat-send.js" > ~/.local/bin/chat-send && chmod +x ~/.local/bin/chat-send
cp tools/moonstone-peers.py ~/.claude/hooks/
```

Then add `python3 ~/.claude/hooks/moonstone-peers.py` as a `UserPromptSubmit` hook in `~/.claude/settings.json`. Before each prompt the hook tells the chat which other chats are live, what they were last asked and which files they wrote recently, so two chats don't edit the same file blind. It also hands over any waiting messages. It is plain code with no model calls and gives up after about a second.

#### Keeping it up to date

`updater.js` keeps a git-clone install current. Run `node updater.js` every few minutes (launchd, cron or Task Scheduler). It fetches the branch, checks the new `server.js` with `node --check`, and asks the running server whether anything is working that a restart would kill: a busy chat, a permission prompt, background work, or anything you did in the last 3 minutes. When it is quiet it fast-forwards and runs `autoupdate.restart`. If the new server does not come up, the previous commit goes back and the bad one is skipped. A folder with local edits is never touched, and an `update.hold` file pauses it. Open windows reload the page by themselves.

#### macOS dictation helper

The mic's best path on a Mac needs a tiny helper app, because clicking a menu item in another app requires the Accessibility permission, and that permission belongs to a signed app, not to Node.

```bash
cd mac
./build.sh "Apple Development: Your Name (XXXXXXXXXX)"   # any stable codesign identity
open -g ~/Applications/"Moonstone Dictate.app" --args check
```

Then allow **Moonstone Dictate** under System Settings > Privacy & Security > Accessibility. Find your identity with `security find-identity -v -p codesigning`. Without one, `./build.sh` signs ad-hoc (`codesign -s -`), which works but loses the permission on every rebuild.

Dictation itself must be turned on in System Settings > Keyboard. The helper accepts `start`, `stop`, `status` and `check`. `mac/micon.swift` is a small companion that prints `1` when any microphone is in use, handy for checking the helper's work by hand.

#### Windows notes

- Moonstone looks for `claude.exe` in `%USERPROFILE%\.local\bin` and `claude.cmd` in `%APPDATA%\npm`. Set `"claude"` in `config.json` if yours lives elsewhere.
- The mic presses **Win+H** for Windows voice typing.
- There is no MLX on Windows, so for the Whisper fallback set `stt.cmd` to your own transcriber, or `stt.forward` to a Mac running Moonstone.
- `pipe` launchers are started with `/bin/bash`, so on Windows use `api` launchers (llama-server, Ollama) for local models.
- The GPU gauge is macOS only; RAM works everywhere.

</details>

<a id="configuration"></a>

<details>
<summary><b>Configuration (config.json)</b></summary>

Everything lives in `config.json` next to `server.js`. All keys are optional. See [`config.example.json`](config.example.json).

| Key | What it does |
|---|---|
| `machine`, `name`, `color` | This machine's id, display name and accent color. |
| `peers` | `[{id, name, url, color}]`, other Moonstone servers reached through `127.0.0.1` tunnels. |
| `prefer` | Machine ids in order of preference when picking the best machine for a launcher. Defaults to this machine, then peers. |
| `launchers` | `[{label, group, kind, cwd, mode, color, note, ...}]`. `group` is `main` (first on each machine's +), `all` (a paid API chat offered on every machine), `free` (the Free dropdown), `cloud`, `local` or `tasks`. `mode` is a Claude Code permission mode. `pipe` needs `cmd`; `api` needs `url` and takes `serve: {cmd, args}`, `system`, `model`, `ctxLimit` and `health` (default `/health`, use `/` for Ollama); `open` needs `path`. A `claude` launcher can take `opening`, a shell command whose output becomes the new chat's first message. `keyEnv` (and optionally `envFile`) names an API key: on a `claude` launcher Claude Code runs on that key, on an `api` launcher it is sent as a bearer token. Changes are picked up without a restart. Without this key, Moonstone looks for Ghostty launcher apps (`*.app/Contents/Resources/launch.ghostty`) in `~/Desktop/Launchers` and `~/Desktop`. |
| `warm` | Launcher labels that get a warm spare. Without it every `claude` launcher does; `[]` turns spares off. |
| `accounts` | `[{label, plan}]`, your Claude accounts in order, like `work` and `personal`. Account 1 uses `~/.claude/moonstone-oauth-token` (from `claude setup-token`), account N the same file with `-N` on the end. A pill at the top picks one, or Auto puts new chats on the account with the least 5-hour usage. With no key file, chats use your normal Claude Code login. |
| `claude` | Path to the `claude` binary. |
| `stt` | `{python, model, ffmpeg}` for mlx_whisper, or `{cmd, args}` with `{file}` standing in for a 16 kHz WAV, or `{forward: "http://127.0.0.1:PORT/api/stt"}` to hand audio to another machine. |
| `tts` | `{url, voice, speed}`. Moonstone POSTs `{text, voice, speed}` and expects WAV back. Default `http://127.0.0.1:7864/tts`, voice `af_heart`. The TTS server is not part of this repo. |
| `dictate` | `{app}` to point at the helper app, `{off: true}` to disable OS dictation on this machine. `{method: "ctrl"}` presses Control twice instead of clicking the menu, checked with `micon` (default `mac/micon`; `verify: false` presses once without checking). |
| `speak` | `{url, model}`: any OpenAI-style server whose small model rewrites local-model answers into plain spoken sentences before narration. Unset = only the strip step runs. |
| `remoteOrigins` | Origins allowed to call `/api/dictate` cross-origin, for when you serve the page from somewhere else. Empty by default. |
| `oneWindowTerminals` | Terminal app names that run one process per window; their window is closed when a session moves into Moonstone. |
| `envFile` | A `KEY=value` file the `keyEnv` keys are read from when they are not in the environment. Keep it out of synced folders. |
| `fallback` | `{launcher}`: the label of a `pipe` launcher that carries a chat when Claude runs out of usage. It gets `MOONSTONE_TRANSCRIPT` and `MOONSTONE_RESET_AT`. Unset = no fallback. |
| `fresh` | `{pct}`: memory level that offers the Fresh chat pill (default 25), or `false`. |
| `done` | `{idleMinutes, keepDays, autoClose}` for the Done list (defaults 60, 7 and `false`), or `false` to turn it off. `autoClose: true` (or `DONE_SWEEP=1`) moves idle, finished chats there by itself. |
| `localIdleMinutes` | Minutes before an idle local pipe model is unloaded (default 15). The chat stays open. |
| `freeze` | `{warn, stop, tool, retry, hard}` in milliseconds: when the Working line says "no reply" (30000), when a hosted pipe chat is stopped (180000), the quiet allowed while a tool step runs (300000), how long it may keep retrying (150000), and the limit while a bridge still holds its request open (480000). |
| `chatMail` | `{repliesOnly}`: a chat accepts messages only from a chat it messaged first. |
| `uploads` | Folder for attached photos and files. Default `uploads/` next to `server.js`. |
| `apiBalance` | `{usd, at}`: a starting reading for the API pill's balance. Spending by `keyEnv` chats counts down from it on every machine. You can also POST a new reading to `/api/balances/anchor`. Unset = no number. |
| `guest` | `{dir, label}`: a separate folder for someone else's chats. They are tagged `guest` and kept out of your own list. Off by default. |
| `localOne` | One local model server shared by every machine: `{url}` on the machine that runs it, `{peer}` on the others. It is reached through `/api/localone/`. Off by default. |
| `stallwatch` | `{port}` of an optional local watchdog that labels each chat as thinking, running a tool or stalled. Off by default. |
| `freeBuild` | `{cmd}`: your own build script. A message starting with `/ci ` tells Claude to run the compile, test or upload step through it. Off by default. |
| `auto` | `{on, agent, keysFile, backends, appleFm, promptFiles}` for the Auto model picker. Off by default. It picks a model for each message: the shared local model or a free cloud model for quick, routine and simple work, Claude for builds, outward writing and photos. `auto-pick.js` and `auto-rules.json` (next to `server.js`) hold the picker and its rules. Free cloud models are re-timed every 6 hours by `free-check.py` (run it from cron or a scheduler: `python3 free-check.py <folder holding server.js>`), which writes `free-check.json` and picks the fastest free OpenRouter model that reads images and calls tools. Keys come from `keysFile` (default `~/.config/free-api/keys.env`). `agent` is `{python, script}`: your own tool-using agent script that runs the free and local turns (needs `script`; `python` defaults to `/usr/bin/python3`). `backends` maps a model id from the rules to `[provider, model, context]`, for example `{"nemotron-vl": ["openrouter", "nvidia/nemotron-3.5-super-vl:free", 128000]}`. `appleFm` is the path of an optional on-device model bridge, and `promptFiles` is a list of extra instruction files given to the agent. In `auto-rules.json`, `firstTokenSecs` (10) is how long a free cloud model gets to show its first token, longer for a model the check timed slower (1.5x + 3 seconds, at most 25), `stallSecs` (45) is how much silence is allowed and `maxSecs` (90) is the cap on a whole turn; past any of them Claude takes the turn. `slowSecs` (20) skips a free model the check timed slower than that, and `slowAnswerSecs` (60) lets a faster model beat one whose median answer over the last week took longer. Each Auto turn shows the model that ran it and a light: amber while it waits, green while it answers, red when it was handed to Claude. |
| `autoupdate` | `{remote, branch, restart, port}` for `updater.js`. `restart` is a command as an array, such as `["launchctl", "kickstart", "-k", "gui/501/com.example.moonstone"]`. |

<img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/5c77882590db9d36e33f75775f3816a4e3b4aaf5/assets/readme/s06-rule.svg" width="100%" alt="">

</details>

<img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s08-rule.svg" width="100%" alt="">


<a id="security-model"></a>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s09-banner-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s09-banner-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s09-banner.svg" width="100%" alt="09. Security, layout and license. Deliberately boring about access"></picture>
<picture><source media="(max-width: 610px), (min-width: 768px) and (max-width: 895px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s09-r1-m.svg"><source media="(max-width: 1149px)" srcset="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s09-r1-mid.svg"><img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s09-r1.svg" width="100%" alt="Loopback only. The server listens on 127.0.0.1. Other machines use SSH tunnels. Approvals stay with you. Prompts come to the window instead of being auto-accepted. Audio stays local. Audio files are deleted after each transcription."></picture>

<details>
<summary><b>The full security model</b></summary>

Moonstone can run commands on your machines, so it is deliberately boring about access:

- **Loopback only.** The server listens on `127.0.0.1`. Other machines reach it through SSH tunnels, never an open port.
- **Host check.** Any request whose `Host` header is not `127.0.0.1` or `localhost` gets a 403, which blocks DNS rebinding.
- **CSRF guard.** Every POST must carry an `X-Dock: 1` header. A page on another site can only send a custom header after a CORS preflight, and Moonstone grants none, except for `/api/dictate` to origins you list in `remoteOrigins`.
- **Origin check.** A page open in your browser can send a POST to `127.0.0.1` and pass the Host check, so any state-changing request that carries an `Origin` must come from Moonstone's own page or an origin you list in `remoteOrigins`. Peer servers and scripts send no Origin.
- **Approvals stay with you.** Sessions run in the permission mode you configure, and prompts come to the window instead of being auto-accepted.
- **Audio stays local.** Transcription and speech run on your own machines. Temporary audio files are deleted after each transcription.
- If you put Moonstone behind a reverse proxy, have the proxy add `X-Via-Proxy: 1`. Moonstone then treats those windows as remote: they will not press dictation keys on a screen you are not sitting at, and they will not be pulled to sessions started from local launchers.

</details>

<details>
<summary><b>macOS app</b></summary>

`mac/app` builds `Moonstone.app`, a plain window around the page with its own Dock icon. It takes Finder drops itself, so a dropped picture attaches and any other file, folder or app drops its real path without the Spotlight lookup a browser needs. The window title follows the page, so "● Your turn" shows in the Dock and Mission Control.

```bash
mac/app/build.sh                     # builds ~/Applications/Moonstone.app
open ~/Applications/Moonstone.app    # opens http://127.0.0.1:8899/ (or $DOCK_PORT)
open ~/Applications/Moonstone.app --args http://127.0.0.1:8899/   # or any Moonstone URL
```

Add `--background` to open it behind whatever you are using.

</details>

<details>
<summary><b>Project layout</b></summary>

```
server.js              the whole backend: sessions, peers, voice, HTTP + SSE
public/index.html      the whole frontend: no framework, no build
config.example.json    a starting config
tools/demo-server.js   the UI with invented data, for trying it out and screenshots
tools/job              lets a long-running script show its progress on the background-jobs card
tools/chat-send.js     one chat sends another a message (put a chat-send wrapper on your PATH)
tools/moonstone-peers.py  the UserPromptSubmit hook: other live chats, their files, waiting messages
tools/claude-usage/    reads your plan's 5-hour and weekly usage for the bar at the top
test/                  unit tests for the account picker (node test/acct-pick.test.js)
updater.js             keeps a git-clone install current, restarting only when nothing is working
mac/                   Moonstone Dictate helper and micon (Swift) and build script
mac/app/               Moonstone.app, a native window that takes Finder drops
icon/                  app icons and the Python scripts that draw them
docs/                  the project website (GitHub Pages)
```

</details>

### License

[MIT](LICENSE)

<img src="https://raw.githubusercontent.com/nicedreamzapp/moonstone/dcf0c5f22173dc426f307d17ead8179a477726d0/assets/readme/s09-rule.svg" width="100%" alt="">

<!-- ND-MORE:START -->

---

### More from Nice Dreamz LLC

This project is one of many open source tools, apps and hardware builds from Nice Dreamz LLC.

**[See every project and app →](https://nicedreamzwholesale.com/software/)** · [This project's page](https://nicedreamzwholesale.com/software/moonstone/) · [Local AI models](https://nicedreamzwholesale.com/software/local-ai-models/) · [Work with me](https://nicedreamzwholesale.com/software/work-with-me/) · [claude-code-local](https://github.com/nicedreamzapp/claude-code-local)

<!-- ND-MORE:END -->
