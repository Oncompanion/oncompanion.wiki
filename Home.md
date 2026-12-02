# Oncompanion wiki

## Figma

[Figma, version M2](https://www.figma.com/design/LoQ2CmgkxNQhODegJmo7wd/oncompanion?version-id=2421064123725736825&node-id=1053-13&p=f): the M2 page groups the screens by patient and caregiver.

Earlier milestones: [Figma, version M1](https://www.figma.com/design/LoQ2CmgkxNQhODegJmo7wd/oncompanion?version-id=2410194097292984318&node-id=0-1&p=f&t=cwiUuLejFAYPKOo7-0)

## Architecture

![Oncompanion architecture overview](https://raw.githubusercontent.com/Oncompanion/Oncompanion/main/docs/architecture-overview.svg)

The overview shows every part of the app in its layer. Each feature then has its own diagram which can be found, along with its explanation, in [docs/architecture.md](https://github.com/Oncompanion/Oncompanion/blob/main/docs/architecture.md).

## Conventions

Our conventions (architecture, code style, tests, branches, commits, pull requests and code reviews) are in [AGENTS.md](https://github.com/Oncompanion/Oncompanion/blob/main/AGENTS.md). They apply to humans and coding agents alike.

## Scrum Master and Product Owner rotation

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
| S9 | Antoine | Alex | 
| S10 | Balthazar | Antoine |

## Scrum documents
All Scrum documents are on [STEVE](https://steve.dslab.org).

## User feedback

What people outside the team said when they tried the app, one entry per test: [User feedback](User-feedback).

## APK

[M2 APK: oncompanion 0.2.4](https://github.com/Oncompanion/Oncompanion/releases/tag/v0.2.4): download `oncompanion-0.2.4.apk` from its *Assets* section. It was built and signed by the CI's [weekly release workflow](https://github.com/Oncompanion/Oncompanion/actions/workflows/release.yml), from a commit of `main` whose CI passed.

Every release, the latest first, is on the [Releases page](https://github.com/Oncompanion/Oncompanion/releases).
