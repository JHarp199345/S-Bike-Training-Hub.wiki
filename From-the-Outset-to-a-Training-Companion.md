# From the Outset to a Training Companion

![Morning diagnostic artwork](https://raw.githubusercontent.com/JHarp199345/S-Bike-Training-Hub/main/web/sports/morning-diagnostic-sunrise.jpg)

*New morning diagnostic artwork: a quiet start, a clear horizon, and a reminder that training is a longer journey.*

## The Outset

The first public commit of S-Bike Training Hub was on September 27, 2026. It began with a practical purpose: connect a stationary bike to a computer and make useful training tools available without a subscription to the Hub.

That starting point grew into a broader question: how can swimming, cycling, running, and strength training fit together in a plan that responds to the person doing it?

Over the following week, the Hub gained multisport load tracking, a body map, recovery estimates, daily check-ins, training programs, and a connection that lets an AI assistant work with the app. The work has been driven by using it, finding gaps, and improving the parts that were difficult to understand or operate.

![The Hub program workflow](https://raw.githubusercontent.com/JHarp199345/S-Bike-Training-Hub/main/docs/program-workflow.png)

*The program view brings the goal, supporting priorities and horizontal phase timeline together. Demonstration data.*

## A short walk through the versions

These version numbers identify the **MCP assistant bundle**. The app itself has continued developing alongside them; they are useful milestones rather than a claim that every app change received its own numbered release.

| Milestone | What changed | What it made possible |
| --- | --- | --- |
| September 27: first public release | Stationary-bike training hub | The practical starting point for the project. |
| MCP 1.0, September 30 | First one-file assistant bundle | An assistant could use the running local Hub for coaching, rides, imports, and training load. |
| MCP 1.1, September 30 | Lifting tools and Sunday review | Strength sessions, follow-ups, and weekly reflection joined the routine. |
| MCP 1.2 and 1.2.1, October 2 | Program previews and more compact planning context | Compare three workloads and inspect a proposed program before applying it. |
| MCP 1.3, October 2 | Exact reviewed drafts and deeper evidence | Apply the proposal that was actually reviewed, and inspect calendar context and calculation inputs. |
| MCP 1.4, October 3 | Guided setup and expanded progression | Better bike setup, phase-specific starters, and a simulated training journey. |
| MCP 1.5, October 3 | Whole-sequence forecast and capacity review | Look ahead across sports, repair conflicts, and consider recalibration from saved evidence. |
| MCP 1.6, October 3 | Attention lists and recorded race predictions | Give check-ins a structured follow-through and preserve predictions for later comparison. |
| MCP 1.6.1, October 3 | Lifting holds and failure reports | Record more of what actually happened during a lift. |
| MCP 1.7, October 3 | Reliable effort reports and workout explanations | Report completed lifts, understand tests, and keep workout reasons current during check-ins. |

*Dates above use Pacific time. Several releases were published close together while app and assistant integration were being brought into alignment.*

![The full program calendar](https://raw.githubusercontent.com/JHarp199345/S-Bike-Training-Hub/main/docs/journey/program-calendar.jpg)

*The wider calendar gives the phases a navigable place in time. This screenshot comes from a simulated athlete program; it is not my race calendar.*

## What the latest update fixes

A completed lifting session could appear in the calendar while the effort-report button refused to accept it. The calendar recognized the lifting log; the reporting endpoint was looking for watch or bike activity. They now use the same completion check.

The **Too easy**, **As intended**, and **Too hard** controls show a visible saved state. Failed actions explain the problem instead of appearing to do nothing.

Tests also need more than a title. The Hub now has reusable guides for the FTP ramp test, big-gear test, morning diagnostic, swim CSS test, benchmark run, and running calibration. Each explains the purpose, the existing protocol, and what to record afterward.

![Cycling assessment artwork](https://raw.githubusercontent.com/JHarp199345/S-Bike-Training-Hub/main/web/sports/test-assessment.jpg)

*Assessment artwork accompanies the guides. The images are illustrative; test results come from recorded activity and reports.*

## Knowing what to do—and why

Today presents the saved workout instructions. Plan explains the workout’s place in the program: its phase, purpose, and nearby planned sessions.

The assistant’s check-in routine now includes reviewing these explanations. If the context has changed, or the explanation is misleading, it can update the text. If it remains accurate, it leaves it alone. Updating an explanation does not change sets, targets, dates, or recovery restrictions; those changes still use the planning and review workflow.

## Keeping the history visible

![What’s new inside the Hub](https://raw.githubusercontent.com/JHarp199345/S-Bike-Training-Hub/main/docs/whats-new.jpg)

*The update history in the app, shown with synthetic test data.*

**What’s new** is now available inside the app. It contains dated milestones, release details, and artwork. A manual update check reads the public GitHub update list, and optional automatic checks can notify users when a newer published app update is available. It does not upload athlete records or install updates automatically.

The wiki will hold the longer story: what motivated a change, what it was like to use the app, and what still needs work. Release notes remain available for the exact update details.

## What this work establishes

The latest MCP bundle has been tested against isolated athlete data, including reading a program, previewing and applying a reviewed draft, saving check-ins, and updating workout explanations without changing the training dose. The corresponding GitHub tests passed.

That establishes software behavior. It does not establish that every recovery estimate is biologically correct or that the app will produce better training results than another program. Comparing predictions with actual outcomes remains part of the work.

The Hub is free and keeps its training files locally. When an external AI assistant receives context through MCP, that information is subject to the assistant provider’s policies.

[Explore the app](https://github.com/JHarp199345/S-Bike-Training-Hub) · [Release history](https://github.com/JHarp199345/S-Bike-Training-Hub/releases)
