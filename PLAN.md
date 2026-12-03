# JudgeLens: Build Plan

> **Plans and sketches only.** Per the Metro Hackathon rules, no prototype code exists before 5 December 2026. Every line of JudgeLens code is written and committed on build day.

## Rules compliance

| Item | Status before 5 Dec | Basis |
|---|---|---|
| Idea, README, this plan | Prepared in advance | Rules: "idea, sketches and plans can be ready in advance" |
| Architecture and wireframe sketches | Prepared in advance | Sketches and plans |
| Scorecard schema (below) | Design spec only, no code | Plan |
| Open-source libraries (google-genai SDK, FastAPI, httpx, PyGithub) | Used on build day | Rules: open-source libraries and frameworks are allowed |
| Public GitHub repos used as test submissions | Test data, not project code | They are what JudgeLens evaluates |
| Prototype code | **Written on 5 Dec only** | Rules: prototype built during the Metro Hackathon |

JudgeLens itself checks commit timelines, so this repo holds documentation commits only until build day.

## Architecture

![JudgeLens architecture](architecture.png)

One orchestrator fans out to four evidence agents in parallel. The scoring agent merges their findings into one scorecard for a human judge.

| Agent | Gemini capability | Output |
|---|---|---|
| Video agent | Native video understanding | Shown-working vs only-claimed features, with timestamps |
| Code agent | Long context (whole repo) | Architecture, real Gemini API usage, claims vs code |
| Live-app agent | Function calling (HTTP) | Does the deployed URL respond and work |
| Originality agent | Function calling (GitHub API) | Similar public code, commit timeline vs event window |
| Scoring agent | Schema-constrained JSON output | Evidence-linked rubric scorecard |

## Screens

![JudgeLens wireframes](wireframes.png)

1. **Submit:** paste writeup, demo video, live URL and repo links.
2. **Agents at work:** each agent's status streams in live.
3. **Scorecard:** total, per-criterion bars, and findings. Clicking a finding jumps to its video timestamp or file and line.

## Scorecard design

Every score must point to evidence a judge can verify in under ten seconds.

The weights below are a working assumption; the event's official rubric replaces them if one is announced.

| Criterion | Weight | Evidence used |
|---|---|---|
| Working demo | 30 | Live URL responds; video shows real flows |
| Real Gemini usage | 25 | Actual API calls in code, not hard-coded output |
| Impact and problem fit | 20 | Writeup claims matched against what was built |
| Originality and built on the day | 15 | Commit timeline, GitHub similarity |
| Quality of build | 10 | Structure, error handling, README |

Each finding is typed: **verified** (seen working), **claimed** (said but not shown) or **flag** (needs a human look).

Planned output shape (design spec, implemented on build day):

```json
{
  "submission": {"title": "", "repo": "", "live_url": "", "video": ""},
  "scores": [
    {"criterion": "Working demo", "score": 0, "max": 30,
     "findings": [
       {"type": "verified | claimed | flag",
        "statement": "",
        "evidence": {"kind": "video | code | http | github",
                     "ref": "0:42 | app/main.py:88 | GET / 200 | similar repo URL"}}
     ]}
  ],
  "total": 0,
  "questions_for_team": ["", "", ""],
  "confidence": "high | medium | low"
}
```

## Build-day plan (5 Dec 2026, Pink Line)

Build the spine first, then add agents in order of demo value: Code, Live-app, Video, Scoring, Originality.

1. **11:00–11:15 · Spine:** API that accepts the four links and returns the scorecard shape.
2. **11:15–11:45 · Code agent:** repo via GitHub API, findings from Gemini.
3. **11:45–12:10 · Live-app agent:** call the URL, judge whether it works.
4. **12:10–12:25 · Deploy to Cloud Run:** public URL live before adding more.
5. **12:25–12:45 · Video agent:** Gemini Files API, verified vs claimed with timestamps. Cut if not working by 12:45.
6. **12:45–13:00 · Scoring agent + dashboard.**
7. **13:00–13:15 · Final push and redeploy.**
8. **13:15–14:00 · Originality agent if time allows; demo video and Kaggle Writeup.**

## Guardrails

- JudgeLens flags; a human decides. It never auto-disqualifies.
- Similarity is labelled "needs a human look", never "copied".
- It is only run on submissions with the submitter's or organiser's consent.
