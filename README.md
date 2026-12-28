<div align="center">

# rePlay: Playable Information History

A browser game about deciding what to trust during a real crisis.
You guide a family in Cebu through Typhoon Tino, where the flood was real but some of the images were not,
then compare your choices with the documented timeline and its sources.

[![Status](https://img.shields.io/badge/Status-playable_prototype-C4863A?style=flat-square)](https://github.com/kishiagaytano/replay/tree/d6-simulation-engine)
![Next.js 16](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React 19](https://img.shields.io/badge/React-19-087EA4?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4-0891B2?style=flat-square&logo=tailwindcss&logoColor=white)
![Tests](https://img.shields.io/badge/tests-98_passing-16A34A?style=flat-square)
[![Licence: MIT](https://img.shields.io/badge/Licence-MIT-475569?style=flat-square)](LICENSE)

*Built for the UNESCO Youth Hackathon 2026 · AI and MIL · MIL Education*

**History already happened. Your decisions do not have to repeat it.**

</div>

---

## Overview

| | |
|---|---|
| **The problem** | In a disaster, official warnings, real photos, rumours and AI-generated images arrive through the same feeds. Spotting a fake is only half the job. People also have to act in time. |
| **The solution** | A short simulation of a real event. You receive messages, decide what to do, and see how each choice affects your family group. |
| **Case 001** | *The Flood Was Real*: Typhoon Tino (Kalmaegi), Cebu, 3 to 7 November 2025. |
| **The lesson** | Whether an image is authentic and whether its caption is accurate are **two separate questions**. |
| **Evidence** | The timeline cites named sources, including PAGASA, the Philippine Information Agency, DSWD, AFP Fact Check and VERA Files. |
| **Who it is for** | Filipino learners aged 16 to 24, on a phone. |
| **AI in the game** | None. The feedback comes from fixed rules. |

> **Where the code is:** the game is on the [`d6-simulation-engine`](https://github.com/kishiagaytano/replay/tree/d6-simulation-engine) branch. This `main` branch holds the planning documents and the team's task tracker. The game is not hosted online yet, so run it locally with the steps below.

Diagram colours:
![Content](https://img.shields.io/badge/Content-475569?style=flat-square)
![Checks](https://img.shields.io/badge/Checks-2563EB?style=flat-square)
![Play](https://img.shields.io/badge/Play-FF9900?style=flat-square)
![Learn](https://img.shields.io/badge/Learn-16A34A?style=flat-square)

---

## Demo

A full run of Case 001 at phone size, recorded from the working game. Reading time is shortened.

<div align="center">

<img src="docs/demo/replay-demo.gif" alt="A playthrough of The Flood Was Real, from the case brief to the reflection" width="320">

</div>

![Four screens: the case brief, a decision, the historical reveal and the reflection](docs/demo/replay-screens.png)

*From left: the case brief, a decision, the historical reveal, and the reflection.*

---

## How a case plays

```mermaid
flowchart TB
    C["Case content<br/>story, choices, evidence, sources"] --> V["Validator<br/>finds broken paths and missing sources"]
    V --> B["Brief<br/>your role and what you can change"]

    subgraph PLAY["Simulation · 1 opening scene + 7 decision moments"]
        direction LR
        R["Receive<br/>a message"] --> D["Decide<br/>2 to 4 choices"]
        D --> M["See the effect<br/>three meters"]
    end

    B --> PLAY
    PLAY --> H["Historical reveal<br/>what really happened"]
    H --> E["Evidence Explorer<br/>source + verification"]
    E --> F["Reflection + toolkit<br/>your habits and a checklist"]

    classDef con fill:#475569,stroke:#1E293B,color:#FFFFFF
    classDef chk fill:#2563EB,stroke:#1E40AF,color:#FFFFFF
    classDef play fill:#FF9900,stroke:#B36B00,color:#111827
    classDef learn fill:#16A34A,stroke:#166534,color:#FFFFFF

    class C con
    class V chk
    class B,R,D,M play
    class H,E,F learn
    style PLAY fill:none,stroke:#FF9900,stroke-width:2px,stroke-dasharray:6 4
```

### The three meters

| Meter | What it shows |
|---|---|
| **Community Trust** | Whether your family sees you as careful, open and useful |
| **Information Integrity** | Whether what you pass on is accurate, in context and traceable |
| **Public Safety** | Whether your family is prepared and acting on credible warnings |

The meters are teaching signals. They do not measure real-world impact.

### The three profiles

| Profile | Pattern |
|---|---|
| **Responsible Crisis Communicator** | Checks uncertain content and acts on credible warnings |
| **Skeptical but Delayed** | Avoids fakes, but hesitates when real warnings arrive |
| **Emotional Amplifier** | Responds to urgency and dramatic images before checking |

Profiles describe habits. The game never calls a player wrong.

### What's in Case 001

| Item | Count |
|---|:-:|
| Scenes (one opening, seven decision moments) | 8 |
| Choices | 31 |
| Evidence items | 6 |
| Registered sources | 8 |
| Toolkit card: *Verify Before You Share* | 1 |

---

## Keeping history honest

| Rule | How it is applied |
|---|---|
| **One real timeline** | Your choices change your path and profile, never what happened. |
| **No hindsight** | Fact-checks published after a moment are shown as *confirmed later*. |
| **Simulated parts are labelled** | The family chat is reconstructed, and the case says so. |
| **Every reveal has a source** | The case format requires a citation for each part of the timeline, and a test checks it against the source list. |
| **Clear limits on your role** | You can influence your family group. You cannot change the storm. |

The full scope is in the [product definition](docs/product-definition.md), and the sources are in the [research pack](docs/case-001-research-pack.md).

---

## Technology

| Layer | Choice |
|---|---|
| **App** | Next.js 16, React 19, TypeScript |
| **Styling** | Tailwind CSS 4, pixel-art scenes |
| **Case content** | TypeScript files checked with Zod |
| **Game logic** | A separate engine, kept apart from the screens |
| **Progress** | Saved in the player's own browser |
| **Tests** | Vitest |
| **Accounts and database** | None |

---

## Running the project

> **Prerequisites:** git and Node.js 20.9 or newer. No keys or environment variables are needed.

<details open>
<summary><b>1 · Play the game</b></summary>

```bash
git clone -b d6-simulation-engine https://github.com/kishiagaytano/replay.git
cd replay
npm ci
npm run dev
```

Open http://localhost:3000. It is designed for phones, so a narrow window looks best.
</details>

<details>
<summary><b>2 · Check the content and code</b></summary>

```bash
npm run validate:cases     # story paths, evidence links and sources
npm test                   # 98 tests
npm run build              # production build
```
</details>

<details>
<summary><b>3 · Put the game online with Vercel</b></summary>

1. Create a new Vercel project from this repository.
2. Leave **Root Directory** at the top of the repository.
3. Set the production branch to `d6-simulation-engine`.
4. Deploy. No environment variables are needed.

The existing Vercel project builds only `tools/task-tracker`, so it cannot build the game.
</details>

<details>
<summary><b>4 · Run the task tracker</b> (internal tool, <code>main</code> branch)</summary>

```bash
git switch main
cd tools/task-tracker
npm install
npm run dev
```

See the [tracker guide](tools/task-tracker/README.md).
</details>

---

## Design notes

| Decision | Reason |
|---|---|
| **Cases are content, not code** | A new case can be added without changing the game engine. |
| **Content is checked before each build** | A dead end or a missing source is caught before release. |
| **Feedback from fixed rules** | The same choices always give the same reflection, and it can be explained. |
| **No accounts** | A player can start at once, and nothing about them is collected by the game. |
| **Reduced motion is respected** | Animations are switched off for players who ask for that on their device. |

---

## Status and limits

| Item | Where it stands |
|---|---|
| **Case 001** | Playable from start to finish |
| **Hosting** | Not online yet |
| **Main branch** | The game has not been merged into `main` |
| **Learning signals** | First draft. The link between choices and habits still needs a content review. |
| **Countdown numbers** | Shown on each choice, but they do not count down yet. There is no time limit. |
| **Language** | Story messages mix Filipino and English. Choices and menus are in English. |
| **Learning impact** | Not measured yet, so no improvement is claimed |

---

## Project structure

```text
main                              d6-simulation-engine
├── docs/                         ├── content/cases/the-flood-was-real/
│   ├── product-definition.md     │   └── story, choices, evidence
│   ├── case-001-research-pack.md ├── src/
│   └── demo/                     │   ├── app/          screens
├── tools/task-tracker/           │   ├── components/   scenes, meters, reveal
└── LICENSE                       │   └── lib/          engine, rules, checks
                                  ├── public/vn-assets/ pixel art
                                  └── scripts/          art and content tools
```

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| There is no `package.json` | You are on `main`. Run `git switch d6-simulation-engine`. |
| Vercel says the root directory does not exist | The project is set to the tracker's folder. Create a separate project, as in step 3. |
| The reflection says to finish the case | Your profile appears after the last decision. Choose **Continue the simulation**. |
| The game opens partway through | Your last run was saved. Choose **Replay Simulation** on the last screen. |
| Port 3000 is in use | Run `npm run dev -- -p 3001`. |

---

<div align="center">

**Built with** [Next.js](https://nextjs.org/) · [React](https://react.dev/) · [Tailwind CSS](https://tailwindcss.com/) · [Zod](https://zod.dev/) · [Vitest](https://vitest.dev/)

MIT licensed, see [LICENSE](LICENSE)

</div>
