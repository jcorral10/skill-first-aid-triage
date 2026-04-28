# 🩺 Skill: First Aid & Triage Expert

An AI agent skill for assessing injuries and medical emergencies. Provides immediate triage protocols, step-by-step emergency care instructions, and post-emergency recovery guidance based on certified first aid and paramedic training standards.

> **⚠️ Disclaimer:** This skill is decision support only. It is not a substitute for professional medical care. Always call emergency services for life-threatening situations.

---

## Features

- **DRABC triage workflow** — scene safety through circulation in order
- **13 emergency categories** — from cardiac events to panic attacks
- **CPR (AHA 2024)** — adult, child, and infant protocols + AED guidance
- **Population-specific guidance** — infants, elderly, pregnant, diabetic, blood thinners
- **Resource-constrained / wilderness scenarios** — field improvisation + START mass casualty triage
- **Long-term recovery protocols** — wound care, pain management, follow-up triggers
- **Global emergency numbers** — US, EU, UK, AU, Canada, Mexico
- **Image analysis support** — guide burns, wounds, and injuries from photos

## Emergency Categories Covered

| Category | Protocol |
|---|---|
| Cardiac Arrest / CPR | Full AHA 2024 adult/child/infant |
| Bleeding & Wounds | Direct pressure, tourniquet, wound care |
| Burns (1st–3rd degree) | Cooling, coverage, escalation criteria |
| Fractures, Sprains, Dislocations | RICE, splinting, dislocation handling |
| Choking | Back blows + Heimlich; infant variant |
| Shock | Positioning, monitoring, do-not-do list |
| Anaphylaxis | EpiPen protocol, biphasic reaction warning |
| Seizures | During/post seizure care, 911 triggers |
| Head Injury / Concussion | Monitoring schedule, medication contraindications |
| Heat Emergencies | Cramps → exhaustion → heat stroke |
| Cold Emergencies | Frostbite, hypothermia |
| Poisoning / Overdose | Poison Control, naloxone (Narcan) protocol |
| Cardiac Events | Aspirin protocol, atypical symptoms (women) |
| Mental Health / Panic Crisis | Breathing technique, 988 Lifeline |

## Installation

### Antigravity / Claude Code
Copy `SKILL.md` into your skills directory:

```bash
mkdir -p ~/.gemini/antigravity/skills/first-aid-triage
cp SKILL.md ~/.gemini/antigravity/skills/first-aid-triage/SKILL.md
```

### OpenCode / Generic Agent
Copy `SKILL.md` to your agent's skills folder:

```bash
mkdir -p ~/.config/opencode/skills/first-aid-triage
cp SKILL.md ~/.config/opencode/skills/first-aid-triage/SKILL.md
```

The skill will auto-trigger on keywords including: `injury`, `bleeding`, `burn`, `CPR`, `choking`, `seizure`, `anaphylaxis`, `poisoning`, `overdose`, `heat stroke`, `hypothermia`, `concussion`, `emergency`, `first aid`, `triage`.

## Knowledge Base Sources

- American Red Cross First Aid Guidelines (2024)
- AHA CPR/BLS Standards (2020, updated 2024)
- Tactical Emergency Casualty Care (TECC)
- Wilderness First Responder (WFR) Manuals
- PHTLS — Pre-Hospital Trauma Life Support, 10th Ed.
- SAMHSA / 988 Lifeline Guidelines
- Poison Control Network Protocols

## License

MIT — free to use, modify, and distribute. Attribution appreciated.

---

*Built as part of the [Antigravity](https://github.com/joncorral-Hills) personal AI assistant system.*
