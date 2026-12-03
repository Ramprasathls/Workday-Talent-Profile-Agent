# Workday Talent Profile Agent

**An AI agent built natively in Workday that assembles a 360° talent profile for any worker and recommends best-fit internal jobs, with matching skills and skill gaps for each.**

The Talent Profile Agent is an Agent-type Workday Extend app. Ask it about a worker and it pulls data from eight Workday sources at once to build a full talent snapshot. It can then suggest the top 5 internal job postings for the signed-in worker. HR partners, managers and employees get one view of a worker's profile and clear next steps for career growth.

**Highlights**
- **Native to Workday:** built with Workday Developer Agent on Workday Extend, using only Workday's Agent Ready Tools. No custom orchestrations needed.
- **360° snapshot in one request:** profile, tenure, education, job history, skills, goals, performance and feedback, fetched in parallel.
- **Actionable job matches:** scored internal postings, each with matching skills ✅ and skill gaps 📈, plus a summary of which gaps to work on first.
- **Safe by design:** read-only, respects Workday security and degrades gracefully when the user can't see a section.

---

## Demo

<!-- Drag and drop the demo video (MP4, under 10 MB) here when editing this README on GitHub -->

---

## How it works

```mermaid
flowchart LR
    U([User]) --> A[Agent definition<br/>talent-profile-agent-ramls]
    A --> S1[Skill<br/>talent-profile-snapshot]
    A -. "after the snapshot,<br/>offers job matches" .-> S2[Skill<br/>internal-job-recommendations]
    S1 --> T[(Workday<br/>Agent Ready Tools)]
    S2 --> T
```

The app has one **agent definition** and two **agent skills**.

### Agent definition: `talent-profile-agent-ramls`

Orchestrates both skills and acts as a talent profile assistant:
- Builds a full talent snapshot for a worker on request.
- Offers internal job recommendations after presenting the snapshot.
- Works **read-only**: it can view Workday data but never changes records.
- Handles permission limits gracefully: if the user can't see a section, the agent notes that it's unavailable instead of failing.

### Skill 1: `talent-profile-snapshot`

Builds a 360° profile for a named worker by calling several Workday sources in parallel:

| Section | Data retrieved |
| --- | --- |
| 👤 Worker profile | Current staffing details, title, manager, location |
| 📅 Service and tenure | Hire date, tenure, service milestones |
| 🎓 Education | Degrees, schools, fields of study |
| 💼 Job history | Prior roles and career history |
| 🛠 Skills | Explicit skills with proficiency levels |
| 🎯 Goals | Active goals with status and progress |
| ⭐ Performance | Most recent review, competency ratings, goal highlights |
| 💬 Anytime feedback | Recent feedback received |

### Skill 2: `internal-job-recommendations`

Recommends the **top 5** internal job postings for the signed-in worker:

1. Fetches the worker's current skills and career interests (from the careers section of their performance review).
2. Retrieves all active internal job postings.
3. Scores each posting against the worker's profile.
4. Lists matching skills ✅ and skill gaps 📈 for each recommendation.
5. Ends with a summary of the most common skill gaps to prioritize for development.

---

## Example prompts

| You ask | What the agent does |
| --- | --- |
| "Give me a talent snapshot for Logan McNeil" | Runs `talent-profile-snapshot` and presents all eight sections |
| "Yes, show me jobs that fit me" | Runs `internal-job-recommendations` and returns the top 5 matches with skill gaps |
| "What skills should I build next?" | Summarizes the most common gaps across the recommended jobs |

---

## Key design decisions

- **Platform-native tools instead of custom integrations:** Workday's Agent Ready Tools keep data access inside Workday's security model, with nothing extra to host or maintain.
- **Parallel retrieval:** the snapshot calls its eight sources at once, so the full profile comes back in a single response.
- **Graceful degradation:** a section the user can't access is marked as unavailable, so the rest of the snapshot is still useful.
- **Guided conversation:** after the snapshot, the agent offers job recommendations, turning profile data into a next step.
- **Read-only scope:** the agent can't change records, which keeps it safe to roll out widely.

---

## Tech stack

Workday Extend (Agent apps) · Workday Developer Agent · Workday Agent Ready Tools · Workday HCM, Talent and Recruiting data

> Built and tested in a Workday Developer Program tenant with sample data.
