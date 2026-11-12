<!-- Co-authored-by: Claude Code <noreply@anthropic.com> -->

# User feedback

Notes from people outside the team who try the app for the first time.

## How to add a test

1. After each test with a real user, copy the [Template](#template) below and paste it at the end of this page.
2. Rename it "Tester &lt;next letter&gt;: &lt;profile&gt;" (e.g. "Tester B: caregiver").
3. Write what the tester said or struggled with, not the fix we have in mind.
4. No personal details about the tester: no name, no contact, no health information.
5. When a remark becomes a GitHub issue, add its number after it (e.g. "#450").

## Template

```markdown
### Tester <letter>: <profile>

- **Tester profile:**
- **Date:**
- **Run by:**
- **App version / device:**
- **Issues created:**

#### Profile
- ...

#### Symptoms
- ...

#### Planning
- ...

#### Prescriptions
- ...

#### Events
- ...

#### Other remarks
- ...
```

## Tests

### Tester A: psychologist

- **Tester profile:** psychologist, first time using the app
- **Date:** 12.11.2026
- **Run by:** Balthazar
- **App version / device:** oncompanion-0.2.1 / Redmi Note 9S
- **Issues created:** none yet

#### Profile
- Allow more than one cancer per profile.

#### Symptoms
- It is not clear that you can tap a symptom to edit it.
- It is not clear that you can select several symptoms at once.
- Add more symptoms, especially psychological ones and emotions (e.g. anxiety, sadness).
- Let the user set an intensity for each symptom.
- When "Other" is ticked, show a text field where the user types the symptom directly. This field should be mandatory.
- Show an icon for each symptom in the journal.

#### Planning
- Make the row of days swipeable, with a weekly view.
- Redesign the daily view to look like a classic calendar, so the user can see how long each item lasts.
- When adding an appointment of type "Other", show a text field to describe it.
- Let the user choose when to be reminded of an appointment (for the reminders planned later).
- Let the user print the weekly planning (useful for older users).
- Sync with Google Calendar and other calendar apps (useful for users who work).

#### Prescriptions
- Add a notes field for any extra instructions.
- Let the user mark a medication as optional (e.g. "take medicine X if in pain").
- Add a consent notice saying that the app only helps the patient follow their prescriptions and medication intake, and that the patient must check what was read from a scanned prescription.

#### Events
- Make it clearer that tapping "I'm registered" only shows the event in the planning. It does not register the user on the organizer's website. The current line explaining this is too small, and people don't read it.
