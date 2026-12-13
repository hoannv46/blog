+++
title = "365 Days After Commit #1: A Morning at CNCF Ho Chi Minh and What Stayed With Me"
date = 2026-12-13
description = "On December 12, 2025 I pushed my first commit alone at my desk. Exactly 365 days later, on December 12, 2026, I stepped on stage at CNCF Ho Chi Minh. Less about specs and benchmarks, more about the feelings and honest lessons from year one."

[taxonomies]
tags = ["reflection", "lessons-learned", "cncf", "storage", "rust"]

[extra]
toc = true
social_media_card = "cncf-hcm-meetup-4.jpg"
+++

Yesterday morning, December 12, 2026, I walked on stage at **CNCF Cloud Native Ho Chi Minh Meetup #4** (co-organized with **OpenInfra User Group Vietnam** and hosted at LUMI HUB / Cloud Thinker).

It did not actually hit me until earlier in the week, when I opened my git log to double-check a few dates while finishing my slides. The very first commit of RustStor was stamped **December 12, 2025**. Not a day earlier, not a day later. Exactly 365 days from the quiet night I wrote my first broken prototype to the morning I stood in front of local infrastructure engineers holding a microphone.

I am not someone who reads much into coincidences, yet seeing those two dates side by side made me pause for a long moment. Nervousness, quiet relief, and a strange feeling of watching an entire year replay in slow motion all hit at once.

![CNCF Cloud Native Ho Chi Minh Meetup #4 Agenda on December 12, 2026](cncf-hcm-meetup-4.jpg)

## A Year Spent Mostly in Silence

Most of those 365 days were very quiet. There was no team stand-up every morning, no launch calendar, no audience waiting. Just me, noisy servers, terminals full of logs, and an endless loop of asking questions and trying to answer them myself.

There were genuinely great days, when a stubborn idea finally clicked end to end. If I am honest, though, the days filled with self-doubt outnumbered them. More than once, sitting at my desk past midnight staring at a hang I had chased for three days with no clue in sight, I caught myself asking what on earth I was doing. Established projects have dozens of engineers and a decade of battle scars. Sitting there alone rewriting things line by line, it was easy to wonder if I was just wasting a year on something that would go nowhere.

Building low-level systems alone comes with a very real kind of isolation. When a nasty bug shows up, there is nobody next to you to look at the screen and point out the obvious bad assumption. When you finally clear a hard milestone, there is nobody to turn around and celebrate with. Month after month simply passed in that quiet rhythm.

![365-day journey from the first commit on Dec 12, 2025 to the CNCF Ho Chi Minh stage on Dec 12, 2026](one-year-timeline.svg)

## Stepping Out From Behind the Terminal

Right before my slot yesterday morning, I felt far more anxious than confident. I was not worried about stumbling over a sentence or forgetting a slide. I was worried my story was too narrow, too dry, or that the room would see it as just another personal pet project showcase.

What surprised and stayed with me the most was how people actually reacted. While I moved through the high-level framing, the room was polite and quiet. The moment I started talking openly about what went wrong, how the cluster fought itself in endless elections, how upgrading to faster hardware initially made things slower because of one careless line of wait logic, and how I had to admit my original mental model could not carry a different workload cleanly, people leaned forward.

During Q&A and the break afterward, engineers stayed around much longer than I expected. Some asked blunt questions about weak spots, some shared the daily operational headaches they live with, and some pushed back hard on my design choices. Oddly enough, instead of feeling defensive, I felt lighter. After a full year of arguing only with a compiler and a test harness, hearing sharp, honest pushback from practicing engineers gave me a completely different kind of energy.

## Five Lessons From 365 Days

Setting aside the technical details and architecture diagrams, here are the five things this past year actually taught me.

### 1. Stay humble in front of reality; intuition lies
The longer you work on systems, the easier it becomes to guess instead of measure. Reality humbled me more than a few times this year. Whenever I was convinced a bottleneck lived in some deep, exotic layer, opening a proper trace almost always pointed back to a tiny, mundane mistake I had written myself and overlooked. Intuition is great for forming a hypothesis, and terrible for drawing a conclusion.

### 2. Skepticism is a gift if you stay calm enough to listen
As I started sharing my work publicly recently, both online and in person yesterday, I heard everything from encouragement to very blunt criticism, including people saying flat out that they would not touch a solo-built project. The first instinct of the ego is always to explain yourself and prove you are right. Once I stepped back and reread the toughest feedback, though, almost every single harsh comment pointed straight at a real gap I had normalized. Working alone gives you focus, but putting your work in front of skeptical peers is the only way to see your own blind spots.

### 3. Stop comforting yourself with polite tests
There were stretches where I felt great looking at a wall of green unit tests. Then I pulled power, cut real network links, or left chaos loops running for days, and things fell apart fast. Watching something you spent months building break under ugly conditions stings, yet it hurts far less than convincing yourself everything is solid when it is not. Over time, I learned to feel genuinely glad whenever a nasty failure reproduced, because a bug caught today is one less sleepless night down the road.

### 4. Admit a wrong turn early instead of patching around pride
In the first half of the year, I fell straight into sunk-cost thinking: once I had written thousands of lines in one direction, I tried to bolt on workarounds so it could stretch into a different problem. Every patch made the codebase heavier and more fragile. Things only got clearer when I dropped the pride and accepted that two opposing problems should not be forced into one shape. None of that discarded code was wasted; it was the tuition required to understand why the first attempt did not fit.

### 5. Do not wait for perfection before showing up
If I had waited until everything was polished, bug-free, and documented from end to end before agreeing to speak or write, I would still be sitting at home yesterday. Sharing while the work is still messy, still unfinished, and being upfront about what is missing turned out to be the fastest way to learn. People in the room are not looking for someone who has all the answers; they respect someone willing to tell the truth about the road they walked.

## Closing Year One

Walking off stage yesterday afternoon did not feel like crossing a finish line or proving something grand. It felt much more like closing Chapter 1 of a very long book.

Year one was mostly about proving to myself that I was stubborn enough to stay through the hard parts without quietly giving up. Year two will be a very different challenge: talking less on slides, making the work easier for other engineers to actually try on their own machines, fixing the real gaps people pointed out, and continuing to document the journey slowly and honestly in [my ongoing series on this blog](@/blog/building-ruststor-from-scratch/_index.md).

Thank you to the **CNCF Cloud Native Ho Chi Minh**, **OpenInfra User Group Vietnam**, and **Cloud Thinker** teams for giving me an unforgettable one-year milestone, and to everyone who listened, challenged me, and stayed to talk yesterday morning. See you further down the road.
