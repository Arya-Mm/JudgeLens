# JudgeLens

**An AI co-judge that evaluates software submissions end to end: the demo video, the code, the live app and its originality.**

Built with Google Gemini · Pre DevFest Pune 2026 Metro Hackathon · Track 03: Everyday productivity and developer tools

> **Status: idea and plan only.** Per the hackathon rules, the prototype is built on board the Pune Metro Pink Line on **5 December 2026**. This repository contains no code yet. The code, the live Cloud Run URL and the demo video will be added on build day.

---

## The problem

Every software submission is really four artefacts:

| Artefact | What a reviewer should do | What actually happens |
|---|---|---|
| Writeup | Check the claims | Skimmed |
| Demo video | Watch what really works | Watched at 2x, or skipped |
| Live app | Actually try it | Rarely opened |
| Code repository | Read it, check originality | Almost never read |

Reviewers never have the time to do all four. This is true at hackathons, in university project evaluations, and in company hiring, where engineers grade developer take-home assignments.

The result is the same everywhere:

- **Polished pitches beat working software.**
- **Broken deployments go unnoticed.**
- **Plagiarism and pre-built projects slip through.**
- **Teams get a bare score with no evidence or feedback.**

At this very hackathon, judges have about two hours to evaluate every team's Kaggle Writeup, demo video, Cloud Run app and GitHub repo, while also enforcing the rule that copied projects are disqualified.

## The solution

Paste in a submission's links. A team of Gemini agents evaluates it the way an ideal judge would, if that judge had unlimited time:

1. **Video agent:** watches the demo video and separates what is *shown working* from what is only *claimed*, with timestamps.
2. **Code agent:** reads the entire repository using Gemini's long context. It checks the architecture, real Gemini API usage versus hard-coded output, code quality, and whether the code matches the writeup's claims.
3. **Live-app agent:** calls the deployed URL and confirms the app actually responds and works.
4. **Originality agent:** compares the code against public GitHub and checks the commit timeline against the event window.
5. **Scoring agent:** scores against the event's rubric. Every score is backed by evidence (a video timestamp, a file and line, a live response), plus three sharp questions for judges to ask the team.

**Humans make the final call. JudgeLens makes sure that call is informed. It flags; it never decides.**

**Full plan, scorecard design and screen sketches: [docs/PLAN.md](docs/PLAN.md)**

![Screen sketches](docs/wireframes.png)

## Architecture (planned)

```mermaid
flowchart LR
    A[Submission links<br/>writeup · video · live URL · repo] --> O[Orchestrator<br/>Gemini]
    O --> V[Video agent<br/>video understanding]
    O --> C[Code agent<br/>long-context repo read]
    O --> L[Live-app agent<br/>function calling → HTTP checks]
    O --> P[Originality agent<br/>GitHub search + commit timeline]
    V --> S[Scoring agent<br/>rubric + structured JSON]
    C --> S
    L --> S
    P --> S
    S --> D[Review dashboard<br/>evidence-linked scorecard]
    D --> H[Human judge<br/>final decision]
```

## Gemini capabilities used

- **Native video understanding:** analyse demo videos with timestamped evidence
- **Long context:** read an entire code repository in one pass
- **Function calling:** test live endpoints and query GitHub
- **Structured output (JSON schema):** a machine-readable, evidence-linked scorecard

## Tech stack (planned)

- Gemini API via Google AI Studio
- FastAPI backend on Google Cloud Run
- Firestore for stored evaluations
- Single-page review dashboard

## Build-day plan: 5 Dec 2026, on the Pink Line

| Time | Milestone |
|---|---|
| 11:00–11:40 | Orchestrator, plus code agent that reads a repo and returns structured findings |
| 11:40–12:15 | Video agent and live-app agent |
| 12:15–12:40 | Scoring agent, dashboard, and deploy to Cloud Run |
| 12:40–13:00 | Originality agent, then test on public sample submissions |
| 13:15–14:00 | Demo video, Kaggle Writeup, final push |

**Live demo:** JudgeLens evaluates its own submission in front of the judges.

## Ethics and guardrails

- JudgeLens **assists**, it never replaces human judges. Every flag comes with evidence a human can verify.
- It is only run on submissions with the submitter's or organiser's consent.
- It flags *possible* similarity for human review. It never auto-disqualifies.

## Impact

- **Fairer judging:** working software beats slideware, and every team gets evidence-based feedback.
- **First users:** hackathons and university project evaluations.
- **Larger market:** grading developer take-home assignments in hiring, where reviewer hours are expensive.

## Links

- Live Cloud Run URL: *added on 5 Dec 2026*
- Demo video: *added on 5 Dec 2026*
- Kaggle Writeup: *added on 5 Dec 2026*

## Team

- **Arya** ([@Arya-Mm](https://github.com/Arya-Mm)): final-year B.Tech Computer Engineering (AI minor), G.H. Raisoni College of Engineering and Management, Pune
