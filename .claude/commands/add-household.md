You are helping the user document household routines, rules, and preferences that agents need to respect.

## Prerequisites

Check if `wiki/household/` exists. If not, tell the user to run `/setup-wiki` first.

## Process

### Step 1: Choose What to Document

Ask the user what they want to add:
1. **Routines & schedules** — daily/weekly patterns
2. **Rules & hard constraints** — things agents must never violate
3. **Preferences** — softer guidelines for agent behavior
4. **Residents** — who lives here and their roles

Or all of the above.

### Step 2A: Routines (if selected)

Walk through the day:
- **Morning** (wake-up time, what happens — lights, coffee, news, etc.)
- **Workday** (who's home when, office hours, school schedules)
- **Evening** (dinner time, wind-down, dimming)
- **Night** (bedtime, security mode, quiet hours)
- **Weekend** (any differences from weekdays)
- **Special** (Shabbat, holidays, recurring guests, etc.)

Write to `wiki/household/routines.md`:

```markdown
# Routines & Schedules

> Daily and weekly patterns agents should be aware of.
> Last updated: YYYY-MM-DD

## Weekday

### Morning ({time range})
- ...

### Daytime ({time range})
- ...

### Evening ({time range})
- ...

### Night ({time range})
- ...

## Weekend
- ...

## Special Occasions
- ...
```

### Step 2B: Rules (if selected)

Ask for hard constraints. Give examples to prompt:
- "Are there times when certain devices must stay on/off?"
- "Quiet hours or notification blackouts?"
- "Purchase or spending limits?"
- "Privacy rules? (e.g., no cameras in bedrooms)"
- "Energy preferences? (e.g., prefer solar, off-peak charging)"
- "Guest rules? (what gets unlocked/enabled for visitors)"

Write to `wiki/household/rules.md`:

```markdown
# Household Rules

> Hard constraints that agents must always respect. These are non-negotiable.
> Last updated: YYYY-MM-DD

## Always

- ...

## Never

- ...

## Conditional

- ...
```

### Step 2C: Preferences (if selected)

Ask for softer guidelines:
- Preferred temperature ranges
- Lighting preferences by time of day
- Music/audio preferences
- Notification preferences (channels, urgency levels)
- Language preferences for voice/notifications

Append to `wiki/household/rules.md` under a Preferences section, or create a separate `wiki/household/preferences.md` if there's enough content.

### Step 2D: Residents (if selected)

Collect:
- Name and role (admin, user, child, guest)
- Relevant preferences per person
- Devices they carry (for presence detection)

Write to `wiki/household/residents.md`.

### Step 3: Update Index

Add household docs to `wiki/README.md`.

### Step 4: Confirm

Show the user what was generated. Offer to commit and push.
