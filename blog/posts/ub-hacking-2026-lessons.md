---
title: Simple beats unique: what I learned from not winning UB Hacking 2026
description: A month after my first hackathon win, I lost one. The winning project was simple. That was the point.
date: 2026-11-14
theme: hackathons
---

A month ago, I wrote about [winning AI for Good](/blog/post.html?slug=goingonce-first-place), and how the idea matters more than the code. Then on November 7th and 8th, I participated in UB Hacking 2026 with a team of four, and I learned that same lesson again. This time, the hard way.

## What we built

We built **Ahead of Light**, one space expedition in two acts.

In the first act, Kestrel Recall, you explore a damaged space station and coordinate a rescue. Five crew members have to make it home. You restore power, carry oxygen, make hard decisions, and talk to an AI guide powered by Gemini, which can suggest actions, but the game checks every suggestion against its rules first.

In the second act, Light Delay, you aim a camera on the Moon. Commands take 1.3 seconds to get there, and video takes another 1.3 seconds to come back. So the app predicts where the camera is pointing right now, and when the real frame finally arrives, it checks how good that prediction was.

We built it with React, TypeScript, Python, FastAPI and SQLite, hooked up a webcam, visual markers and an Arduino for a hardware demo, and deployed it on Vultr. I was proud of it. It was ambitious, it was different, and honestly, I thought it had a real shot.

It didn't win.

## The project that did

After the results, I went and looked at the first-place project, **Scorify**. You upload an audio file of a single-note melody, and it gives you back an editable music score that you can open in MuseScore. It's a real problem: musicians who compose spend a lot of time writing their music down by hand.

My first thought was: that's so simple. My second thought, a few minutes later: that's exactly why it won.

One line on their Devpost stuck with me. Their base idea was to get the product to recognize one note. Once that worked, they made it work for a melody. One note. That's it. They picked a small, real problem, solved it clearly, and presented it really well. Ours did a lot more, but it was much harder to explain why anyone needed it.

That stung. But it taught me more than another win would have. Here's what I'm taking with me.

## 1. Don't target too many tracks

We went after nine tracks: Best General Hack, Best AI/ML, Best Hardware Hack, Best UI/UX, Spirit of the Hackathon, Best Use of Gemini API, Best Use of Vultr Cloud, Radial Atoms, and even Failure to Launch. We thought more tracks meant more chances to win.

In reality, it pulled our idea in too many directions. A game, a prediction model, hardware, an AI guide, a cloud deployment. We built something that sort of fit every track, but didn't clearly win any of them.

## 2. Unique is not the same as useful

Even if your idea is very unique, always ask: what is its real and immediate impact? Who uses this tomorrow? Scorify answered that in one sentence. We needed two acts and a 1.3-second delay to explain ours. If it takes you two minutes to explain why your project matters, the judges have already moved on.

## 3. It's okay to build on ideas that already exist

I used to think that if someone had built something similar at another hackathon, the idea was dead. Not true. Turning audio into sheet music isn't a brand new concept. It's a familiar problem, done well. Execution and clarity beat novelty.

## 4. Don't blindly trust "unique" ideas from Claude or GPT

This one is funny coming from someone who works on AI every day. We spent hours brainstorming with GPT and Claude, and they gave us ideas that sounded amazing. But AI is great at coming up with ideas that are new, and bad at telling you whether anyone actually needs them. Sometimes an idea is unique simply because nobody has that problem.

The funny part? Scorify's team used ChatGPT and Claude too. The difference is they used AI to help build a simple idea, not to come up with a complicated one. Next time, I'll use AI to pressure-test an idea, not to pick one.

## The real lesson

A simple, real-life use case with clear impact and a good presentation beats everything. Not the most features. Not the most complex tech. Not the most unique idea.

Funny thing is, I already knew this. I wrote it down a month ago. Knowing a lesson and following it under hackathon pressure are two very different things.

Next time, I'll follow it. And congratulations to the Scorify team, you earned it.
