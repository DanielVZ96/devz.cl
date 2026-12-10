---
draft: false
tags:
  - notes
title: Clean Code is Dead and We Killed It
categories:
  - notes
description: ''
date: 2026-12-10T15:32:56Z
---
With the proliferation of AI I've seen fewer discussions online about code structure and architecture. I think it's because we are less involved in writing code now and the costs of messy code, while still present and caustic, are less catastrophic when using AI; it has never been easier to refactor and test code.

In the end discussions about what is clean or not tend to miss the point now and for me what's most important is if the code is correct or not. It doesn't matter if a function is duplicated until we find a better abstraction for it, because folding it into a single better abstraction is WAAY easier now than a year ago. But only we humans can decide if the code is actually doing what we and the client wants to achieve. That has always been the foundational problem of coding for me: we translate human needs and wants into code so they can be automated. There's a KEY human aspect for it.

Of course code structure is still important, but "readability" not so much for me. For starters that has always been a heavily subjective target, but Clean Code makes it pretty much the whole point. But now it's not read as often as before. And machines can understand it way faster than humans, so there's no bottleneck there.

Nowadays I'd argue that performance, testing and composability are paramount. For example in a godot game I've been working on, I implemented a State Machine solution for player states and movement. Now with AI I can add near inifite player states and movement options. A few weeks ago I was able to add a sky dive state in less than a minute, because the state machine provided all the interfaces the new state needed. I also have a headless system that let me test that the player states behaved like they should (eg. skydiving should make the player reach land at x seconds from y height with a z max speed). This stuff would have taken me weeks or even months depending on time commitment, but now it's just minutes and none of them were spent thinking of clean code.

So yeah I think clean code is dead. If you are starting to program learn design patterns and make sure you are very knowledgeable in the technical aspect of code (networking, memory management, database design, cloud architecture, etc.), because you won't be writing much spaghetti code now.
