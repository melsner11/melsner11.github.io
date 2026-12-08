---
layout: post
title: "Quantum computers against cancer: a straight story, no humbug"
date: 2026-12-08 00:02:00 +0000
categories: [blog]
tags: [quantum-computing, medicine, cancer, mathematics, physics]
type: Inspirational
level: All levels
summary: "Cancer is fought on the scale of molecules, and molecules obey quantum rules our best computers can only fake. Here is why a quantum computer could change that, told plainly, with the hard parts left in."
---

Suppose you are the kind of person who does not take a grown-up's word for anything. Somebody in a good suit stands up and says a new machine will cure every disease on earth, and your first thought is: *how?* Your second thought is: *what is he selling?* Good. Keep both thoughts. You will need them, because the story I am about to tell is a true one, and true stories about the future have more "maybe" in them than the advertisements do.

I have spent my working life between three subjects that usually live in separate buildings: mathematics, quantum physics and computing. Quantum computing sits right where they meet. And the place where it may first do real good for ordinary people is medicine, beginning with cancer.

## Cancer is a problem of tiny machines

Forget the hospital for a moment. Down at the level that matters, your body is a crowd of molecules pushing, pulling and fitting into one another like keys into locks. A protein folds into a shape. A drug is a small molecule built to slip into that shape and jam it, the way you would wedge a stick into a mill wheel.

Cancer starts when some of those tiny machines go wrong. A protein that should tell a cell "stop growing" gets stuck saying "grow". To fight it, chemists hunt for a molecule that fits the broken machine exactly and switches it off without wrecking the healthy ones nearby.

That hunt is slow and very costly. A new medicine typically takes ten years or more and over a billion dollars to reach patients, and roughly nine out of ten candidates that enter human trials fail. Much of that failure comes down to one thing: we cannot predict well enough how a molecule will behave before we build it and try it.

## Why our best computers have to guess

Here is the snag, and it is a deep one. Molecules do not follow the everyday rules you know from throwing stones into a river. Their electrons follow the rules of quantum mechanics. An electron is not simply here or there. It is described by a spread of possibilities, all of which count at once, and the possibilities of different electrons are tangled together.

To write down the state of such a system exactly, an ordinary computer needs one number for every combination. With two particles, that is a handful of numbers. With fifty, it is about a million billion. Each extra particle doubles the list. For a system of 300 two-state particles you would need about 2 to the power 300 numbers:

```
2^300 ≈ 2 × 10^90
```

That is more numbers than there are atoms in the observable universe. No computer that could ever be built would hold them. So chemists do what any sensible person does when the river is too wide to swim: they take shortcuts. They approximate. Often the approximations are good. For the hardest cases, the ones where electrons are most tangled together, they are not good enough, and those cases turn up exactly where many medicines need to work.

## A machine that speaks the river's language

In 1981 the physicist Richard Feynman made a simple suggestion. If nature is quantum, he said, then build the computer out of quantum parts and let it imitate nature directly, instead of trying to fake it with ordinary bits.

An ordinary bit is a light switch: on or off. A quantum bit, or *qubit*, can hold a blend of both, and many qubits can be tangled together just as electrons are. A machine with a few hundred good qubits can carry the same kind of tangled state that would need 10^90 numbers on paper. It does not write the list down. It simply *is* that state, the way the river does not calculate its currents but just flows.

That is the whole promise in one sentence: **a quantum computer can model molecules in their own language.**

## What that could mean for cancer

If we could model molecules faithfully, several stubborn problems would loosen:

1. **Seeing the lock before cutting the key.** Some cancer proteins were called "undruggable" for decades because their surfaces seemed to offer nothing to grip. KRAS, which drives many lung, bowel and pancreatic cancers, was one of them until 2021. Accurate quantum simulation could show where a drug can hold on long before anybody mixes a chemical.
2. **Throwing out the duds early.** If a computer can tell us in a week that a molecule will bind weakly or poison the liver, nobody spends five years and a fortune finding out the hard way.
3. **Searching a bigger haystack.** Chemists estimate there may be around 10^60 small drug-like molecules that could exist. We have made only a tiny fraction of them. Better simulation lets us search the rest with our eyes open.
4. **Medicine cut to fit one person.** Two patients with the "same" cancer often carry different mutations. Fast, accurate modelling could one day match a drug to the exact broken protein in *your* tumour.

Cancer is a fine place to begin because so much of it is a molecular fight. The same tools would serve Alzheimer's, antibiotic resistance and many rare diseases, which share the same root problem: a molecule we cannot yet understand well enough.

## Now the part the salesmen leave out

I promised no humbug, so here it is.

Today's quantum computers are noisy. Qubits are fragile. A stray bit of heat or vibration knocks them over, and errors pile up in moments. To run the large chemistry calculations I have described, we need *error-corrected* qubits, each built from many physical ones working together. Serious estimates for the hardest molecules run into the hundreds of thousands or millions of physical qubits. The machines we have are far smaller than that. The engineering has been moving faster in the last few years than many of us expected, but the distance is still real.

A quantum computer also will not "defeat" disease on its own. It cannot run a clinical trial, care for a patient, or decide what a person can afford. It answers one kind of question, *how does this molecule behave?*, better than anything else could. That question is a bottleneck, not the whole road. Biology is messy. A molecule that works perfectly in a simulation still has to work inside a living human being.

So when somebody tells you quantum computers will cure cancer next year, you have my permission to light out for the territory.

## Why I still believe in it

And yet. Every great tool in medicine began as somebody's long shot. The microscope was a curiosity before it showed us germs. X-rays were a laboratory trick before they saw inside the body. Quantum computing is at that stage now: real, working, small, and growing.

What it offers is not magic. It offers *sight*. For the first time, we may be able to watch the machinery of disease at the level where it actually breaks, and design the repair before we build it. Most of the cost and heartbreak of medicine comes from working half blind. Take that away, and many diseases stop being mysteries and become engineering problems. Engineering problems get solved.

## What you can take from this

You do not need to understand quantum mechanics to follow this story. You need two habits, the same two you started with:

- **Ask how.** Any claim worth believing comes with a mechanism. For quantum computing in medicine, the mechanism is simple: molecules are quantum, so a quantum machine can model them honestly.
- **Ask what is missing.** The missing piece today is reliable qubits at large scale. Watch for news about error correction. That, not the headlines about qubit counts, is the signal that the river is about to widen.

Curiosity and a healthy distrust of grand speeches are not the enemies of science. They *are* science. Bring them along, and you will be ready when the first medicine designed on a quantum computer reaches a patient. I expect to see that day. I hope you do too.
