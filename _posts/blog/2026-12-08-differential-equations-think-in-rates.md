---
layout: post
title: "Differential equations: why your system lives in its rates"
date: 2026-12-08 00:00:00 +0000
categories: [blog]
tags: [mathematics, systems-thinking, architecture, technical-debt]
type: Educational
level: Principal
summary: "Dashboards show where a system is. Differential equations describe where it is going. Here is the one idea from them that every technical leader can use."
---

Every dashboard we look at shows a state: the error rate right now, the size of the backlog today, the number of open incidents this morning. Most of our decisions, however, do not change states. They change rates. That gap is exactly what differential equations were invented to close, and it is why a little of their thinking goes a long way in leading software teams.

## What a differential equation says

A differential equation does not tell you the value of something. It tells you how fast that value changes, given where it is now. Written down, it looks like this:

```
dy/dt = f(y)
```

Read it as: *the rate of change of y depends on y itself.* The quantity feeds back into its own speed. That is the whole idea, and it is everywhere once you look for it.

Take a cup of coffee. Newton noticed that it cools faster when it is hot and slower as it nears room temperature:

```
dT/dt = −k · (T − T_room)
```

Nobody has to tell the coffee where to stop. The equation contains its own destination: when `T` reaches `T_room`, the rate becomes zero and the change ends. That destination is called an equilibrium, and it is the most useful word in this article.

## Technical debt is a growth equation

Now replace the coffee with technical debt. Debt makes every change slower and riskier, and slow, risky changes leave more debt behind. The more you have, the faster it grows:

```
dD/dt = r · D
```

This is compound interest, and its solution is exponential. With a growth rate `r`, the debt doubles every `ln 2 / r`. At 5 % a month, that is roughly every 14 months. Nothing dramatic happens in any single sprint, which is precisely why it goes unnoticed in sprint reviews.

## The tipping point nobody draws

Most teams respond with a fixed budget: "we spend 20 % of every sprint on clean-up." Call that a constant paydown `c`:

```
dD/dt = r · D − c
```

Set the rate to zero and you find the equilibrium: `D* = c / r`. Here is the uncomfortable part. This equilibrium is unstable. Below `D*`, the fixed budget wins and the debt shrinks to nothing. Above it, growth outruns the budget and the debt runs away, however disciplined the team is about its 20 %.

So the right question for a leader is not "do we spend time on debt?" It is "are we above or below the line?" A fixed effort that was enough two years ago can be hopeless today, not because the team got worse, but because `D` crossed `c / r` while nobody was watching the rate.

## Delay turns control into oscillation

Add one more ingredient: delay. An autoscaler sees high CPU, adds servers, but the servers take three minutes to warm up. By the time they arrive, the load has already moved, so it removes them, and the cycle starts again. In equation form this becomes a second-order system:

```
x'' + 2ζω · x' + ω² · x = 0
```

The damping factor `ζ` decides the behaviour. Below 1, the system overshoots and swings back and forth. At 1 or above, it settles calmly. Long delays and aggressive reactions push `ζ` down.

Organisations behave the same way. A project slips, the reaction is to add people, the new people need months before they help, and in the meantime they slow everyone down. Fred Brooks described the result in 1975: adding people to a late project makes it later. It is not a law of people. It is a law of delayed feedback.

## Three questions to ask instead

We do not need to solve equations in a steering meeting. The value lies in the questions they force us to ask:

1. **What is the rate, not just the level?** A backlog of 200 tickets that is shrinking is healthier than one of 80 that is growing.
2. **What feeds the rate?** If a quantity drives its own growth, small numbers today predict large ones tomorrow. Debt, coupling, onboarding time and alert noise all behave this way.
3. **How long is the delay between action and effect?** The longer it is, the gentler the reaction should be. Measure, wait, then act again.

## Where this leaves us

Differential equations are often taught as a set of tricks for exams. For anyone responsible for a system, they are something simpler: a habit of looking at the slope instead of the point. The coffee knows where it is going. With a little practice, so can we.

In a later article we will look at one of these equations in code and watch the tipping point happen in a simulation.
