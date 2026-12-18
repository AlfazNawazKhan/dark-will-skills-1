# System Brain Mentor (Claude Skill)

A Claude skill that turns the framework "The System Trained Your Brain Wrong: Re-engineering Framework" into an interactive mentor. Instead of handing the user a report, Claude interviews them, diagnoses their conditioning patterns, and builds a small, actionable plan.

## What it does
- Asks focused questions about the user's habits, distractions, and goals
- Identifies patterns such as passive consumption, dependence on external validation, and autopilot routines
- Prescribes a Solitude Protocol, Habit Audit, Attention Boundaries, and a Strategic Intent plan
- Ends each session with actions, a check-in point, and a reflection question
- Stays within safe limits: it is coaching, not therapy

## Framework mapping
| Source section | How the skill uses it |
|---|---|
| 1. Diagnosing Systemic Conditioning | Step 2: Diagnose |
| 2. Cultivating Solitude & Independent Analysis | Solitude Protocol |
| 3. Re-engineering Mental Discipline | Attention Boundaries and Habit Audit |
| Conclusion & Action Steps | Step 4: Commit and follow up |

## Installation
1. Put `SKILL.md` in a folder named `system-brain-mentor/`.
2. Zip the folder or upload `SKILL.md` where you manage skills in Claude (Settings, then Skills).
3. Enable the skill.

## Example prompts
- "I can't stop scrolling and I never finish what I plan. Help me."
- "Build me a solitude routine for my study week."
- "I do everything to please others. How do I start thinking for myself?"
- "Check in: I tried the phone-free first hour for 3 days."

## Customizing
- Edit the interview questions in Step 1 to fit your audience (e.g., students).
- Add a `references/` folder with extra exercises and link to it from SKILL.md.
- Adjust tone under "Tone and Style" (stricter or gentler).

## Notes
- The source file had a typo ("touchable internal core"); the skill interprets it as "untouchable."
- The source is short, so the skill expands the three ideas into practical steps while staying faithful to them.
