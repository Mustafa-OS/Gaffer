# Gaffer

A matchday coach for football fans. It follows every player's running minute by minute and tells you who's tiring and who's close to an injury, then rates the changes you make.

I built it solo at kickoff(), the hackathon at Craven Cottage on 17 December 2026, for Temporal's "Build a coach" track. It won 1st place and £700.

Temporal · Claude · ClickHouse · Langfuse · Next.js · deck.gl · TypeScript

[![Gaffer demo video](docs/hero.jpg)](https://youtu.be/5t3GoHaMreI)

**[Watch the demo](https://youtu.be/5t3GoHaMreI)**

## What it does

- Plays a 90-minute match on a 3D model of Craven Cottage, with all 22 players coloured by fatigue and a red ring for injury risk.
- Make a sub or change the shape, and Claude rates it straight away and again ten match-minutes later, once it can see how it played out.
- When a player hits the danger zone, everyone watching gets 20 seconds to vote on their phone.
- Ask the coach anything. An agent writes its own SQL against ClickHouse and shows each step.
- Kill workers mid-match, or all of them at once, and nothing is lost. When one comes back, the match catches up on the minutes it missed.

## How it works

- Each match is one Temporal workflow, run by a pool of three workers. The simulated minutes, Claude calls and ClickHouse writes are activities, so if a worker dies its step is retried on another within seconds.
- Each question is a child workflow running an agent loop. I switched off the Anthropic SDK's own retries so Temporal owns all of them.
- Fans' calls and votes are Workflow Updates with validators, so a bad one never reaches the history. The vote and the hindsight verdict are durable timers.
- Player-minutes go into a ClickHouse ReplacingMergeTree keyed on match, player and minute, so a retry never counts a sprint twice.

## Limits

The match isn't real. It's Fulham v Brighton with made-up players, since putting injury risk against real people would be wrong, and the tracking feed is simulated. Fatigue is a heuristic built from distance, high-speed running and sprints.

## The code

The code is private. If you'd like a walkthrough, message me on [LinkedIn](https://www.linkedin.com/in/mustafaosuleman/).

---

<sub>Built by <b>Mustafa Suleman</b>, MEng Design Engineering, Imperial College London · <a href="https://github.com/Mustafa-OS">More projects</a> · <a href="https://www.linkedin.com/in/mustafaosuleman/">LinkedIn</a></sub>
