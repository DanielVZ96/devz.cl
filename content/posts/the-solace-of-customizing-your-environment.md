---
draft: false
tags:
  - notes
title: The Solace of Human Agency
categories:
  - notes
description: ''
date: 2026-12-28T14:09:38Z
---
![desktop.jpeg](/images/desktop.jpeg)
#### -- my desktop setup

Yesterday, my [IKEA ELLOVEN screen stand](https://www.ikea.com/cl/es/p/elloven-base-para-monitor-con-cajon-gris-oscuro-00485101/#content) was giving me problems with my cable management. For Christmas, I got a Magic Keyboard, so I was now able to leave my laptop closed in a laptop stand, and this gave me access to the screen stand's drawer, which was previously hidden behind my open laptop. I wanted my charging cables to hide inside the drawer so I could charge stuff inside it and, if needed, take a cable out from the drawer hole and charge larger items there. The issue was that if I ran cables through the back, they'd never let the drawer close fully. So I did one of the most satisfying things humans can do. I drilled a hole in its base. Now my cables go through that hole into the drawer and everything is neat.

![cables.jpeg](/images/cables.jpeg)
#### -- i think you can barely see the cable hole I drilled in the back inside the drawer in this picture

Exerting agency over your environment is priceless.

> Note: if you don't have a wireless power drill this is your cue to go get one.

10 years ago, I was a history major playing TIS-100 and learning programming as a hobby. One of my foundational practices was using Arch Linux and Vim. There I coded just for fun. First a calculator, then a Twitch chatbot that interfaced with the speedrun.com API, later small videogames and then a labeling service for scanned documents. But I also took pride in customizing my environment as best I could for my needs. I ran i3wm with my own tiling shortcuts that [I've been using even to this day on other WMs and Operating Systems](https://devz.cl/posts/software-agnostic-window-manager-setup/).
And I spent countless hours learning Vim, tinkering with my config, adding my own shortcuts, installing plugins for Git, ctags, LSPs, and so much more. 

10 years have passed, and if I could somehow go back in time and tell my 20-year-old self how I work these days, I wouldn't believe myself. There's no Vim config anymore. I work on macOS, and I barely code manually anymore. I know I'm not alone in feeling a sense of loss here. Eureka moments that used to fuel my craft are no more. Now everything in my day-to-day is coordinating, verifying, planning, creating constrained API keys and sandboxes, and occasionally manually adjusting some code or configuration through Helix.

The satisfaction of tinkering with my personal dev environment is gone. Or is it? (Cue Vsauce music.)

# Configuring my AI development environment

As an end-of-year project at work, I was working on standardizing my company's Data AI development environment. Our company provides us with a Claude Enterprise subscription, and we can do whatever we want with it. This is a good moment to reflect on how much my AI development environment has changed since ChatGPT came out.

### Early days

I remember being amazed at how much ChatGPT could do code-wise in 2023. It wasn't perfect, but at least it had a junior-level understanding of code and had the superpower of processing text way faster than I could read it. I did some experiments by copying and pasting code, but it just wasn't there yet.

Around this time I was also provided with a GitHub Copilot subscription at work. The autocomplete was impressive. It changed my workflow completely. I'd always start coding by writing the docstrings and comments, let Copilot do its thing, and then adjust whatever came out of it. If I got any errors, I'd copy and paste them into a chatbox and try to debug them.

I knew this process could be streamlined, so for local development I installed an AI coding plugin in my Neovim setup. There I could easily share context with my agent and add keybindings to make completion work way more seamlessly.

### But things moved fast.

I don't want to get into more detail here, but since then I've changed companies, upgraded my laptop a single time, and I've migrated my development setup from Neovim to (in order) Codex, Cursor, Claude Code, cmux, herdr, paseo.sh, orca.dev, and now I'm setting up Claude Code cloud instances for our team. And don't get me started on my agent sandbox homelab.

I've got to admit that this wild ride of discovering new AI capabilities and setups has been fun. The latest bit of fun was creating my own [bot on Orca](https://orca.dev/bots). I handled all my work through it, and my coworkers were able to talk with it through Slack. It managed all my agents and only prompted me for decisions or stuff only I could do (e.g. permissions), and it took my agentic setup from being a 10x multiplier to maybe a 20x one?

Now I'm finishing my (N+1)th migration this year. The last one, only because there are just 2 more days in this year. More migrations will probably come. They're way easier now, though. All the work is comparing alternatives and making a decision. Then I tell whatever new setup I'm moving to to import all the agents, work, and knowledge from the previous one. This last one took maybe 2 days?

> Note: Today, as I said before, we are moving to Claude Code cloud environments and I'm replacing my Orca bot with Claude Duet. It has way less personality and freedom, so I'm considering somehow keeping the Orca bot running locally and making some interface between it and Duet. We mainly chose Claude's native environments because the compute is free and onboarding teammates required just telling them to use the cloud environment. I'm continuing to use Duet as my main bot because it's way more proactive than the Orca bot. The Orca bot is a good interface for my teammates.

The point is, I'm also having fun configuring my bots. It's not the same fun as configuring i3wm, Vim, Arch Linux, etc. And the satisfaction of solving a coding problem by hand is gone. But only for coding. Humans are way more than that.

# Satisfaction doesn't end with the death of coding

There's so much stuff you can "configure" endlessly. And so much satisfaction waiting for us elsewhere. I already mentioned the satisfaction of configuring my AI development environment, but to be honest, that satisfaction is only a shadow of how much I enjoyed coding pre-AI. 

Think of the desk you are(n't) reading this from. Does it really suit your needs? Is it the correct height? Does it have enough space? Maybe you'd prefer to stand while working. A few months ago, I commissioned a custom workspace where I can fit my books, have some dedicated space for writing, and enough space for the rest of my tech: printer, passive speaker setup, laptops, etc.

There's also the homelab I mentioned above. It's just a repurposed 10-year-old ThinkPad with 32 GB of RAM and 2 TB of NVMe storage, running NixOS. It's on my personal tailnet, with some sandboxes on my company's tailnet. I also bought a laptop stand and I joke with myself that this is my personal server rack (it has my work laptop on top, closed, and the ThinkPad below with a frog keeping it open so it doesn't overheat or go to sleep). I enjoy this workspace way more than I enjoyed my stock desk 5 years ago.

![rack.jpeg](/images/rack.jpeg)
#### -- this little frog is keeping all my nixos containers alive

[I also take pride in my handwriting setup](https://devz.cl/posts/i-started-using-pencil-and-paper/). I have a personal pocket notebook for extended personal memory and a larger A5 I use as a tool for thought. I recently lost my pocket notebook, though, and I'm using a spare one I had. I feel like I've been lobotomized out of some of my memories.

And this doesn't end with work or productivity. My wife and I have tailored our living room to our liking in such a way that we love to just BE there. Same with most of our apartment.

Although AI has robbed us of our coding culture, we are still humans and are able to find satisfaction and meaning everywhere around us.

# Epilogue

In the spirit of tinkering and customizing, I'll dump here some stuff I still want to do:
1. Get a USB-C hub so I can connect more than two cables to my laptop
2. Get a Peltier cooling device and stick it to the bottom of the laptop to cool it, maybe add a thermal pad mod that lets the CPU cool from the bottom of the chassis as well
3. Set up a personal Hermes agent on my homelab
4. Improve this blog site's editor even more
5. Get some parallel bars to start doing home calisthenics

And now. Some horses:
![horses.jpeg](/images/horses.jpeg)
