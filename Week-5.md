# Week 5: Building a World That Holds Together

*Week of October 19–25, 2026 · Posted Monday, October 26*

## The short version

Week 4 is missing because I was sick for it. Week 5 is back.

Most of this week went into **Absolute Adrenaline**, the car racing game in Ride World. Last time I showed six cars and an early course builder. This week was about making the world those cars drive through hold up on **any** course the builder makes, and then making it feel like a place. It also got a race around it, and it got a voice.

Training was quieter: easy runs every other day, a swim, two gym sessions, and then today a sore knee that sends me back to the pool for a while.

## Refining the world generator

![Driving the aqueduct on Wonder Dust: water on the road, arches on either side, the space sky above](images/week5/aqueduct.jpg)

*Wonder Dust, captured from the browser build this morning. The road runs along the aqueduct here, so the car drives through the water.*

Every course is generated from its pieces: the road, the aqueduct that carries it, the tunnels, the land around it, the trees. The same pieces always build the same world, so a course you share is the course your friend rides.

The hard part is that the builder can make *anything*: hairpins stacked over switchbacks, roads crossing roads, funnels dropping through mountains. So this week started with a stress test: **30 random courses**, each checked for supports going through the road, decks running through hairpins, tunnels too low for the cars, and roads passing too close to each other.

On the first run, **22 of the 30 failed**. After a week of fixes, **all 30 pass**:

- The aqueduct's arches and supports now keep clear of every road above and below them, instead of only the one they hold up.
- Tight hairpins get a ring of supports at every point instead of a deck cutting through the turn.
- Tunnels became proper cut-and-cover tunnels, tall enough for the cars, with headwalls and wing walls at each portal.
- Lanes that run too close together get pushed apart smoothly, without kinking the road.

## Then making it a place

![A tunnel portal cut into the hillside, with grass, shrubs and trees along the road](images/week5/tunnel.jpg)

*A cut-and-cover portal: headwall, wing walls, and the landscape passes around it.*

Once the shapes held, the landscape got its passes, one at a time: smoother edges, better stone, shadows where things touch the ground, grass that moves in the car's slipstream, shaped landforms, flowers, shrubs and stones, groves of up to 5,000 trees with far trees drawn as flat cards so the frame rate holds, birds overhead, and rubble where the old aqueduct has crumbled. The statues are marble now, veined and gold-trimmed. The water in the aqueduct ripples, reflects the sky, and leaves a wake behind the car.

Not everything made it. I tried distant mountains on the horizon twice. In my words at the time:

> *"The distant mountains look like ghosts. Like ghosts of a mountain. Like I'm being haunted by a landscape."*

The second try looked like fake game mountains. So the horizon stays open for now, and honestly, the empty space suits it.

## A race around it

![The road climbing into a loop, with land and trees below](images/week5/loop.jpg)

Absolute Adrenaline now runs a real session: laps, a clock, a finish, and a results card. When the Hub is running a workout, **the Hub owns the clock**: a 45-minute workout ends at 45 minutes, mid-lap or not, and it pauses when the workout pauses. If the bike disconnects, the clock stops and a banner says so. The results card says it plainly: **your training record comes from the Hub; these are game numbers.**

Each car also got its own gearbox: **Rugged has 4 gears, Uncle Sam, Cyberpunk and Ashton have 5, Hypercar has 6, and Speed Demon has 7.**

## And a voice

The game needed sound. It isn't done without it. The first engine I built was synthesised, and it sounded like a Japanese tuner, when our garage is European exotics and American muscle.

Professional engine recordings run $77 to $449 per car, and a lot of them sound like they were recorded from the grandstand. So we went another way: **Stable Audio 3**, an open sound-effects model from Stability AI, running locally on my Mac. It's free under Stability's community license for creators under $1M a year, and it generates a sound in seconds. The first tests (a muscle V8 idling, a V12 at high revs, turbo hiss, tyre squeal, wind) were better than I expected.

The plan from here: a full rev sweep for each engine, deceleration and downshift sounds, braking, skids, nitro, curbs, tunnel echo, and race exhaust on the grid during the countdown, all layered and driven by what the car is actually doing.

## What's real, and what's next

Absolute Adrenaline is still **in development**, not released. Before it ships free with the Hub, it needs:

- **Steering by leaning:** the Hub can already read lean from a tilted tablet or a phone on a rocker plate; the race still has to use it.
- **More ghost cars:** from one to up to five, the rider's choice.
- **The full sound set** and a start-light countdown.
- **A real-world test on my own bike.**
- Finishing the course editor, and a credits page.

## The training week

| Sport | Sessions | Time | Distance |
|---|:---:|:---:|:---:|
| Running | 3 | 1 h 29 min | 8.1 km |
| Swimming | 1 | 41 min | 1.55 km |
| Strength | 2 | 1 h 1 min | — |
| **Total** | **6** | **3 h 11 min** | |

A lighter week than week 3, and on purpose: I've been running every other day for modest distances, 2 to 3.3 km at a time, easy, with the swim and the gym around them. I'd been feeling good. After Saturday's swim I wrote:

> *"My shoulders feel great."*

## Then the knee

This morning I lifted: sled pushes on the M4 Tank, single-arm dumbbell chest presses with pullovers, machine hip thrusts up to 295 lb, and malasana holds to finish. I wrote it all down as I went, and the Hub turned the sled times into weight-equivalents from the manufacturer's chart, about 68 lb on the first push and about 198 lb on the last.

It felt the way I meant it to, about a 6 or 7 out of 10. But partway through the chest presses, bracing with my right leg, my knee got sore again, about a 3 out of 10, behind and just above the kneecap.

It wasn't a run that did it. But running is what it would cost me, so:

> *"My knee is now sore again so going to take off running for awhile and pick up swimming some more."*

The Hub recorded it as a reason to stop progressing anything that loads that knee, and it's careful to say that's not a diagnosis. The pool doesn't mind.

## What the Hub did well this week

- **COROS to the Hub:** the lift synced to my watch, came into the Hub, and got logged against my own written notes, set by set.
- **The sled chart:** times on the M4 Tank became a documented weight-equivalent, not a guess.
- **The report:** effort, discomfort and my own words, kept together, so next week's plan starts from what actually happened.

[S-Bike Training Hub](https://github.com/JHarp199345/S-Bike-Training-Hub) · [Join the Strava community](https://www.strava.com/clubs/s-bike-training-hub) · [Ko-fi](https://ko-fi.com/jharp199345)
