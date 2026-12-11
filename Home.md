<!-- Co-authored-by: Claude Code <noreply@anthropic.com> -->

# Oncompanion wiki

## Figma

[Figma, version M3](https://www.figma.com/design/LoQ2CmgkxNQhODegJmo7wd/oncompanion?version-id=2431392565534554803&node-id=1034-2&p=f): the M3 page groups every screen by feature, with its states (loading, empty, error, landscape, large text). New screens are drawn there before they are coded.

Earlier milestones: [Figma, version M2](https://www.figma.com/design/LoQ2CmgkxNQhODegJmo7wd/oncompanion?version-id=2421064123725736825&node-id=1053-13&p=f) · [Figma, version M1](https://www.figma.com/design/LoQ2CmgkxNQhODegJmo7wd/oncompanion?version-id=2410194097292984318&node-id=0-1&p=f&t=cwiUuLejFAYPKOo7-0)

## Architecture

![Oncompanion architecture overview](https://raw.githubusercontent.com/Oncompanion/Oncompanion/main/docs/architecture-overview.svg)

The overview shows every part of the app in its layer, and the two core flows: how a write works offline, and what a caregiver may see. Each feature then has its own diagram, with its explanation, in [docs/architecture.md](https://github.com/Oncompanion/Oncompanion/blob/main/docs/architecture.md).

### The hard parts

The [agent reference](https://github.com/Oncompanion/Oncompanion/blob/main/docs/architecture-agent-reference.md) explains the parts that are hard to follow from the code alone. Start with:

- [Offline mode](https://github.com/Oncompanion/Oncompanion/blob/main/docs/architecture-agent-reference.md#offline-mode): what is saved on the phone, and what happens on reconnect.
- [Care-circle access resolution](https://github.com/Oncompanion/Oncompanion/blob/main/docs/architecture-agent-reference.md#care-circle-access-resolution): what a caregiver may see and change, checked by the app and by the Firestore rules.
- [Firestore layout](https://github.com/Oncompanion/Oncompanion/blob/main/docs/architecture-agent-reference.md#firestore-layout): where each piece of data lives.
- [Caregiver notifications](https://github.com/Oncompanion/Oncompanion/blob/main/docs/architecture-agent-reference.md#caregiver-notifications) and [Medication reminders](https://github.com/Oncompanion/Oncompanion/blob/main/docs/architecture-agent-reference.md#medication-reminders).
- [Prescription scan](https://github.com/Oncompanion/Oncompanion/blob/main/docs/architecture-agent-reference.md#prescription-scan): from the camera to a prescription the patient checks.
- [Shared hospital search proxy](https://github.com/Oncompanion/Oncompanion/blob/main/docs/architecture-agent-reference.md#shared-hospital-search-proxy) and its [client side](https://github.com/Oncompanion/Oncompanion/blob/main/docs/hospital-proxy-client.md).

### Why it's built this way

Choices that can surprise a newcomer, each with its reasons in the agent reference:

- **No local database**: Firestore's own cache is the offline store, so every write is saved on the phone first and synced when the connection returns ([Offline mode](https://github.com/Oncompanion/Oncompanion/blob/main/docs/architecture-agent-reference.md#offline-mode)).
- **A prescription is one document** that holds its medications, so it is saved, replaced or deleted in a single write and never half known on an offline phone ([Firestore layout](https://github.com/Oncompanion/Oncompanion/blob/main/docs/architecture-agent-reference.md#firestore-layout)).
- **The app never guesses a role**: if the profile can't be read, it asks the user to check their account instead of opening a patient's screens ([Account startup](https://github.com/Oncompanion/Oncompanion/blob/main/docs/architecture-agent-reference.md#account-startup)).
- **A caregiver's forms follow the patient's permissions live**, and drop their draft when access is taken away ([Caregiver edit sessions](https://github.com/Oncompanion/Oncompanion/blob/main/docs/architecture-agent-reference.md#caregiver-edit-sessions)).
- **Hospital search goes through our own Cloud Function**, which checks sign-in and App Check before calling the search provider ([Shared hospital search proxy](https://github.com/Oncompanion/Oncompanion/blob/main/docs/architecture-agent-reference.md#shared-hospital-search-proxy)).
- **Not a medical device**: the app organizes care and never diagnoses or changes a treatment, and anything it drafts is saved only once the user has checked it ([AGENTS.md, Project context](https://github.com/Oncompanion/Oncompanion/blob/main/AGENTS.md#project-context)).

## How to contribute

How to get from an idea to a merged pull request (setup, issues, branches, commits, checks, pull requests and reviews) is in [CONTRIBUTING.md](https://github.com/Oncompanion/Oncompanion/blob/main/CONTRIBUTING.md). Every rule behind it is in [AGENTS.md](https://github.com/Oncompanion/Oncompanion/blob/main/AGENTS.md), for humans and coding agents alike, and the design rules are in [DESIGN.md](https://github.com/Oncompanion/Oncompanion/blob/main/DESIGN.md).

## Agentic workflow

How we work with AI agents, from an issue to a merged pull request: [docs/ai-workflow.md](https://github.com/Oncompanion/Oncompanion/blob/main/docs/ai-workflow.md). It covers the tools we use, what the agent reads, each step of the workflow, how AI is credited, what an agent must not do, and prompts that work.

## How the team works

Work is planned on the [Scrum board](https://github.com/orgs/Oncompanion/projects/1). Each user story is a sub-issue of its epic, and a story's tasks are sub-issues of the story. A task moves through the columns as the work does: Product Backlog → Sprint Backlog → In Development → In review (once its pull request is open) → Done. Each item has its board fields (nature, priority, area, and for a task an estimate, an assignee and, once closed, the time it took). The rules are in AGENTS.md: [Issues and the Scrum board](https://github.com/Oncompanion/Oncompanion/blob/main/AGENTS.md#issues-and-the-scrum-board), [Commits](https://github.com/Oncompanion/Oncompanion/blob/main/AGENTS.md#commits), [Pull requests](https://github.com/Oncompanion/Oncompanion/blob/main/AGENTS.md#pull-requests) and [Reviews](https://github.com/Oncompanion/Oncompanion/blob/main/AGENTS.md#reviews).

### Scrum Master and Product Owner rotation

| Sprint | Scrum Master | Product Owner |
|:---:|:---:|:---:|
| S1 | Balthazar | Antoine |
| S2 | Joe | Alexandre |
| S3 | Antoine | Maxim |
| S4 | Marya | Vladislav |
| S5 | Alexandre | Joe |
| S6 | Vladislav | Marya |
| S7 | Maxim | Balthazar |
| S8 | Joe | Vladislav |
| S9 | Antoine | Alexandre |
| S10 | Balthazar | Antoine |

### Scrum documents
All Scrum documents are on [STEVE](https://steve.dslab.org).

## User feedback

What people outside the team said when they tried the app, one entry per test, with the issues each remark became: [User feedback](User-feedback).

## APK

[M3 APK: oncompanion 0.3.10](https://github.com/Oncompanion/Oncompanion/releases/tag/v0.3.10): download `oncompanion-0.3.10.apk` from its *Assets* section. It was built and signed by the CI's [weekly release workflow](https://github.com/Oncompanion/Oncompanion/actions/workflows/release.yml), from a commit of `main` whose CI passed.

[Download the newest APK](https://github.com/Oncompanion/oncompanion/releases/latest/download/oncompanion.apk): this link always gives the latest release.

Earlier milestones: [M2 APK: oncompanion 0.2.4](https://github.com/Oncompanion/Oncompanion/releases/tag/v0.2.4). Every release, the latest first, is on the [Releases page](https://github.com/Oncompanion/Oncompanion/releases).
