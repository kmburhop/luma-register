# luma-register

A Muse / Claude Code skill that registers you for a Luma event — without guessing the form.

Point it at a Luma event, and it will verify the event, check for a calendar clash, ask for any required answers it doesn't know, register, and confirm you're in.

## Why this exists

Luma registration forms look simple, and then they ask a question you can't guess — "I am a...?" with four options, "How did you hear about us?" with six.

Guessing gets you registered wrong. Pausing, asking, and then submitting gets you registered right.

This skill was built from a real registration: Tribe Talk, Thu Dec 17, 2026, 6–8pm at Frequency in Rancho Cordova, on the VETS Luma calendar. The form needed two answers beyond name and email, so the registration stopped before anything was submitted, asked for them, and only then finished — with Luma showing "You're In".

## Requirements

- Muse, or Claude Code, with browser access to Luma
- A Luma event URL, or a Luma calendar URL
- Your name and email, and access to your calendar to check for a clash

No API key. No payment setup for free events.

## Install

For Claude Code:

```
git clone https://github.com/kmburhop/luma-register.git ~/.claude/skills/luma-register
```

Restart Claude Code and `/luma-register` is available as a slash command.

For Muse: copy `SKILL.md` into your skills, or just ask Muse to "register me for this Luma event" and paste the Luma link — the skill is the workflow in `SKILL.md`.

## Usage

```
Register me for this Luma event: https://luma.com/VETS
```

The skill will:

1. Open the event and confirm the name, date, time, location, ticket type and price
2. Check your calendar for a clash at that time
3. Open the registration form and read every required field
4. **Stop and ask you** for any required answer it doesn't know — with the exact options Luma shows
5. Submit, then verify Luma shows "You're In"

## What success looks like

- A green checkmark with "You're In"
- "Thank you. We look forward to seeing you!"
- The event page also shows "You're In"

Luma may not show a confirmation number or ticket reference for a free event. That is normal — "You're In" is the confirmation. A confirmation email may follow.

## What it won't do

- Guess a required answer, or reuse one from a different event
- Submit a paid registration without the amount and payment being approved first
- Work around a sign-in, approval, waitlist, or full event — it will report what Luma showed and ask what to do next
- Save or publish your email, answers, or confirmation details

## Worked example

Event: Tribe Talk, Veteran Entrepreneur Tribe of Sacramento
When: Thursday, December 17, 2026, 6:00–8:00 PM PST
Where: Frequency Coworking & Events, Rancho Cordova, CA
Ticket: General Admission, free ($0)

Required form fields: Name, Email, "I am a..." (Veteran / Active Duty, Military Spouse, Supporter, Partnered Org), "How did you hear about this event or VETS" (Personal Invite, LinkedIn, Partner Referral, Meetup, Eventbrite, Other)

Answers given: Supporter, Other
Result: Registered. Luma showed "You're In". No ticket number shown.

## Repo structure

```
luma-register/
├── SKILL.md    # the skill prompt Muse / Claude Code reads
├── README.md
└── LICENSE
```

## License

MIT — see LICENSE.

Built by Kelly Burhop, event technologist at Sound Planning and event director for VETS.
