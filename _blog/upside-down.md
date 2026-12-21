---
title: "What if I flip it upside down?"
date: 2026-12-21
description: "A small question about the Reynolds number that gets surprisingly annoying when you try to write code for it."
---

I called this page a vlog for about five minutes before realizing that would involve making videos. Anyway, hi.

Here’s a question I’ve been thinking about while working on [Dimensional]({{ '/projects/dimensional/' | relative_url }}). Suppose I give a computer four quantities from fluid mechanics and ask it to combine them so the units cancel. I’d be pretty happy if it gave me the Reynolds number, ρUL/μ.

What if it gives me μ/(ρUL) instead?

I can’t really complain. I asked for the units to cancel, and they did. I could square the whole thing and they’d still cancel. I could raise it to the 137th power, for some reason, and that would work too.

I can probably convince the computer to avoid 137 by asking it to keep the exponents small. But that still leaves me with two fractions, each just as simple as the other. One tells me how large inertial effects are compared with viscous ones. The other answers the reverse question.

So now I’m wondering how much physics I’d have to put into the question to get the answer I expected in the first place.
