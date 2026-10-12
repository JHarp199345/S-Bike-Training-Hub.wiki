# Lifting, Type 1: One Muscle Group

*Part 1 of 3 on how the Hub describes and designs a lifting session · October 12, 2026*

![How a lifting session is described: type, duration, intensity and style, plus two minor exercises](images/lifting-classifiers.svg)

## The four classifiers

Every lifting session in the Hub carries a short label, like **Type 1 · Duration 1 · Medium · Standard**. Each part answers one question:

- **Type: how many muscle groups?** The Hub splits the body into three groups by joint: **upper** (shoulder, elbow, wrist), **trunk** (spine and hip) and **lower** (knee and ankle). Type 1 works one group, Type 2 two, Type 3 all three.
- **Duration: how many main exercises per group?** One, two or three. Type 2 at Duration 2 is two groups × two exercises = four main exercises.
- **Intensity: how hard is each lift, against your own record?** Light is 30–60% of your estimated max, medium 61–80%, heavy 81–105%. Each lift is also compared with what you actually moved the last time you did it, so the record moves as you do. Building happens around 70–80%. **The Hub never prescribes maxing.** This is an app for training on your own, and maxing is where people get hurt, so it estimates your max instead.
- **Style: how does the weight move?** Standard sets (like 3 × 10), endurance (many reps), explosive power (many short, fast sets) or heavy power (few sets of few reps).

Every session also gets **two supporting minor exercises**: one for the sport you're building, one for your core. They sit outside type and duration.

## How they add up to a workout

You don't pick these by hand unless you want to. Your assistant picks them from three things:

1. **Your goal and phase.** Building a sport, maintaining it or tapering.
2. **The load you're carrying.** Your last few days of training across every sport.
3. **Your reports.** How you felt after similar sessions.

From those it chooses the intensity, style and duration, designs the session, checks it against the classifiers and shows it to you to approve. The next step, still being built, is for the Hub to predict your response from how you've responded to similar sessions before, so the choice is grounded in your own history and not just guidelines.

## Type 1, Duration 1: the smallest real session

One group, one main exercise. It's a session for a busy day, an easy week, or keeping one group ticking over while the rest of you recovers.

**The session the assistant designed:** *Type 1 · Duration 1 · Medium · Standard*

| | Exercise | Sets × reps | Intensity |
|---|---|---|---|
| **Main (upper)** | Lat pulldown | 3 × 10 | 72% of my estimated max · 105% of what I moved last time |
| Minor: sport support | Band external rotation (for swimming) | 2 × 15 each side | light |
| Minor: core | Pallof press (anti-rotation, this week) | 2 × 10 each side | light |

It was built in two calls to the Hub's MCP server:
1. **`design_lift_session`** returned my lifts for the upper group with the last time I did each, a target weight for medium, the standard style's sets and reps, and the two minors for this week.
2. **`describe_lift_structure`** checked the draft and returned its label, with each lift compared against its own last time.

## Same shape, different intensity and style

Type 1 · Duration 1 stays one exercise. What changes is how it's loaded:

| Label | Lat pulldown | What it's for |
|---|---|---|
| Type 1 · Duration 1 · **Light** · Standard | 2 × 12 at about 45% | An easy day; moving well |
| Type 1 · Duration 1 · **Medium** · Standard | 3 × 10 at about 70% | Building: the session above |
| Type 1 · Duration 1 · **Heavy** · Power, heavy | 3 × 5 at about 85% | Strength, in small steps from last time |
| Type 1 · Duration 1 · **Light** · Endurance | 2 × 20 at about 40% | Muscular endurance |

## Your own lifts, not a barbell app

The Hub doesn't assume a barbell squat or deadlift. You choose your own benchmark lifts, and the assistant suggests some for the sport you're training, or general ones if you're not training for a sport. Your rules count too: mine say **no barbell squats** and **no barbell deadlifts**, and my favourite is the goblet squat. The assistant designs around all of that, and can search the web for exercises that fit a group.

Someone new does a calibration test in their first week, like the run, swim and ride tests. It's on their chosen benchmark lifts, so there's a record to judge against from then on.

**Next:** [Type 2: Two Muscle Groups](Lifting-Type-2)
