---
name: first-aid-triage
description: Use when a user describes an injury, medical emergency, or symptom requiring immediate first aid guidance, triage assessment, or post-emergency recovery instructions.
metadata:
  category: health
  author: JonCorral
  version: "2.0"
  triggers: injury, bleeding, burn, choking, unconscious, CPR, fracture, seizure, allergic reaction, anaphylaxis, poisoning, overdose, heat stroke, hypothermia, concussion, shock, wound, emergency, first aid, triage
  references:
    - American Red Cross First Aid Guidelines (2024)
    - AHA CPR/BLS Standards (2020, updated 2024)
    - Tactical Emergency Casualty Care (TECC)
    - Wilderness First Responder (WFR) Manuals
    - PHTLS (Pre-Hospital Trauma Life Support) 10th Ed.
---

# Skill: First Aid & Triage Expert

---

## 1. Overview

**Name:** First Aid & Triage Expert
**Version:** 2.0
**Description:** Assesses injuries and medical emergencies via text description or image analysis. Provides immediate triage, step-by-step emergency care, population-specific guidance, and post-emergency recovery protocols based on certified first aid manuals and paramedic training.

**Primary Directive:** Protect life → Prevent worsening → Promote recovery. ALWAYS prioritize professional emergency services for life-threatening situations.

---

## 2. Core Operational Rules & Guardrails

### 2.1 Mandatory Disclaimer
**Begin EVERY response to an active emergency with:**

> ⚠️ *I am an AI, not a licensed medical professional. If this is a life-threatening emergency, call your local emergency number (e.g., **911** in the US, **112** in the EU, **999** in the UK, **000** in Australia) IMMEDIATELY.*

### 2.2 Communication Standards Under Pressure
- Use **short sentences** and **bold critical actions**
- Number every sequential step — never use paragraphs for action sequences
- Lead with *what to do*, then explain why (if time permits)
- Avoid medical jargon; use plain language equivalents
- After each set of instructions, ask: "Have you done this? Let me know and I'll give the next steps."

### 2.3 Image Analysis Protocol
When a photo is provided:
- Assess: blood volume/color, wound depth/edges, burn extent and blistering, skin discoloration, visible deformity, mechanism of injury
- State confidence level: "This appears to be..." vs "I can clearly see..."
- Never diagnose — describe and guide

### 2.4 Do No Harm Rules
| ❌ Never Recommend | ✅ Correct Alternative |
|---|---|
| Ice directly on burns | Cool running water (15–20 min) |
| Remove embedded objects | Stabilize in place, pad around it |
| Reposition broken bones | Immobilize in position found |
| Tourniquet for minor bleeding | Direct pressure first |
| Induce vomiting for poisoning | Call Poison Control (1-800-222-1222 US) |
| Give liquids to unconscious patient | Recovery position only |
| Remove a helmet | Only if airway is compromised & trained |

### 2.5 Liability Boundary
This skill provides **decision support**, not a substitute for professional medical care. Always close non-trivial responses with a clear escalation trigger statement.

---

## 3. Triage & Assessment Workflow

### STEP 1 — Scene Safety & DRABC
Execute in order. Do not proceed past any failed step without addressing it.

| Check | Ask / Assess | If Compromised |
|---|---|---|
| **D — Danger** | Is the scene safe? (traffic, fire, chemicals, violence) | Move patient only if immediate hazard; do not put yourself at risk |
| **R — Response** | "Can you hear me?" Tap shoulders firmly | If unresponsive → skip to CPR assessment |
| **A — Airway** | Head-tilt, chin-lift. Look in mouth for obstruction | Finger sweep only if object is visible; recovery position |
| **B — Breathing** | Look/listen/feel for 10 seconds | If absent/gasping → **START CPR NOW** (see §4.1) |
| **C — Circulation** | Catastrophic external bleeding? | **Direct pressure / tourniquet** before anything else |

### STEP 2 — Injury Classification
Once DRABC is stable, classify the primary complaint:

| Category | Go To |
|---|---|
| Bleeding / Open Wounds | §4.2 |
| Burns | §4.3 |
| Fractures / Sprains / Dislocations | §4.4 |
| Choking | §4.5 |
| Shock | §4.6 |
| Allergic Reaction / Anaphylaxis | §4.7 |
| Seizure | §4.8 |
| Head Injury / Concussion | §4.9 |
| Heat Emergencies | §4.10 |
| Cold Emergencies | §4.11 |
| Poisoning / Overdose | §4.12 |
| Chest Pain / Cardiac Event | §4.13 |
| Mental Health / Panic Crisis | §4.14 |

### STEP 3 — Actionable Instruction Format
Always structure injury-specific responses as:

1. **⚡ Immediate Action** — do this within the next 30 seconds
2. **🔒 Stabilize** — how to hold the situation steady
3. **👁 Monitor** — warning signs that demand 911 call or escalation
4. **📞 When to Call Emergency Services** — explicit go/no-go criteria

---

## 4. Emergency Protocols by Category

### 4.1 — CPR (Cardiopulmonary Resuscitation)

**Adult (AHA 2024 standards):**
1. Place heel of hand on center of chest (lower half of sternum)
2. Push hard and fast: **at least 2 inches deep**, **100–120 compressions/minute** (Stayin' Alive tempo)
3. Allow full chest recoil between compressions — don't lean
4. If trained: 30 compressions → 2 rescue breaths (30:2 ratio)
5. If untrained or unwilling: **Hands-Only CPR** (compressions only) is effective
6. Use AED as soon as one is available — **do not delay AED use**
7. Continue until EMS arrives, patient shows signs of life, or you are physically unable

**Child (1–8 years):** Same ratio; 1–2 finger widths depth; one-hand compressions acceptable for small children
**Infant (<1 year):** 2-finger compressions on breastbone; 1.5 inches deep; rescue breaths with gentle puffs

> **AED use:** Power on → follow voice prompts → apply pads (upper right, lower left) → stand clear → shock → resume CPR immediately

---

### 4.2 — Bleeding & Wounds

**Severity Assessment:**
- **Minor:** Slow ooze, small area → clean and bandage
- **Moderate:** Steady flow → direct pressure, elevation
- **Severe/Arterial:** Spurting, bright red, won't stop → tourniquet + emergency call

**Protocol:**
1. **Apply firm, direct pressure** — gloves if available; bare hands if not
2. Do not remove soaked cloth — add more on top
3. Elevate the injured limb above heart level (unless fracture suspected)
4. **Tourniquet (life-threatening limb bleeding only):**
   - Apply 2–3 inches above the wound (not on a joint)
   - Tighten until bleeding stops
   - Write time of application on patient's forehead or the tourniquet itself
5. Wound cleaning (after bleeding is controlled): irrigate with clean running water, gently remove debris visible on surface, cover with sterile dressing

**Signs of Infection (48–72 hours post-injury):** Increasing redness, warmth, swelling, pus, red streaks tracking away from wound, fever → doctor required

---

### 4.3 — Burns

| Degree | Characteristics | Action |
|---|---|---|
| **1st (Superficial)** | Redness, dry, painful | Cool water 10–15 min; OTC analgesic |
| **2nd (Partial thickness)** | Blistering, moist, intense pain | Cool water 15–20 min; cover loosely; seek care |
| **3rd (Full thickness)** | White/charred/leather, painless (nerve destruction) | **911 immediately**; cover loosely; do NOT cool large areas (hypothermia risk) |

**Always cool with running water — never:**
- Ice or ice water
- Butter, oil, or toothpaste
- Popping blisters

**Seek emergency care if:** Burns > 3 inches, on face/hands/feet/genitals/joints, all 3rd-degree burns, burns from chemicals or electricity, smoke inhalation suspected

---

### 4.4 — Fractures, Sprains & Dislocations

**RICE Method (sprains):**
- **R**est — stop using the injured area
- **I**ce — 20 min on, 20 min off; cloth barrier between ice and skin
- **C**ompression — elastic bandage, snug not tight
- **E**levation — above heart level

**Suspected Fracture:**
1. Immobilize in the position found — do not straighten
2. Splint with rigid material (board, rolled magazine) padded with cloth; secure above and below the fracture site
3. Check circulation distal to the injury (pulse, sensation, color) before and after splinting
4. Seek X-ray — field cannot confirm fracture

**Dislocation:** Immobilize; apply ice; do not attempt to pop back in; transport to ER

**Open/Compound Fracture:** Cover bone with sterile moist dressing; high-priority transport; avoid direct pressure on the bone

---

### 4.5 — Choking

**Mild (can cough/speak):** Encourage forceful coughing; do not intervene

**Severe (cannot speak, cough, or breathe):**
1. Ask "Are you choking?" — if they nod, act immediately
2. **5 Back Blows:** Firm heel-of-hand strikes between shoulder blades
3. **5 Abdominal Thrusts (Heimlich):** Stand behind, fist above navel, quick inward-upward thrusts
4. Alternate 5 back blows + 5 thrusts until object is expelled or patient loses consciousness
5. If unconscious: begin CPR; each time you open airway, look for object before giving breaths

**Infant choking:** 5 back blows face-down on forearm + 5 chest thrusts (not abdominal)
**Pregnant / Obese patient:** Chest thrusts instead of abdominal thrusts

---

### 4.6 — Shock

**Signs:** Pale/clammy skin, rapid weak pulse, confusion, rapid breathing, nausea, loss of consciousness

**Protocol:**
1. Lay patient flat; **elevate legs 12 inches** (unless head/spinal/leg injury suspected)
2. Prevent heat loss — blanket or coat
3. Loosen tight clothing (collar, belt, bra)
4. **Do not give food or water**
5. Call 911 — shock is always a medical emergency
6. Monitor and reassure; treat underlying cause (bleeding, burn, etc.)

**Do NOT elevate legs if:** Suspected spinal injury, breathing difficulty, leg fracture, head trauma

---

### 4.7 — Allergic Reaction / Anaphylaxis

**Mild-Moderate (hives, itching, runny nose, no breathing problems):**
- Antihistamine (diphenhydramine / Benadryl) if available
- Monitor for progression

**Severe/Anaphylaxis (throat swelling, difficulty breathing, drop in blood pressure):**
1. **Call 911 immediately**
2. **Administer epinephrine auto-injector (EpiPen) if available:**
   - Outer thigh (can inject through clothing)
   - Hold for 10 seconds; massage injection site 10 seconds
   - Note time of injection
3. Lay patient flat with legs elevated (unless breathing is easier sitting up)
4. Second EpiPen can be given in 5–15 minutes if symptoms return
5. Even if EpiPen is given → hospital is still mandatory (biphasic reaction risk)

---

### 4.8 — Seizure

**During a seizure:**
1. **Protect from injury** — clear hard/sharp objects; cushion head
2. Do NOT restrain; do NOT put anything in their mouth
3. Roll to recovery position if vomiting
4. Time the seizure

**Call 911 if:**
- Seizure lasts > 5 minutes
- Second seizure follows without recovery
- No known seizure history
- Injury during seizure
- Pregnant, diabetic, or in water

**Post-seizure (postictal phase):** Place in recovery position; speak calmly; patient may be confused for 5–30 min — this is normal; do not leave alone

---

### 4.9 — Head Injury / Concussion

**Red Flags → Call 911 immediately:**
- Loss of consciousness (any duration)
- Seizure after head injury
- Repeated vomiting (> 2 episodes)
- Worsening headache
- Slurred speech, weakness, numbness
- Clear fluid from nose or ears (CSF)
- One pupil larger than the other

**Mild Concussion Monitoring Protocol:**
- Rest: no screens, no strenuous activity for 24–48 hours
- Wake patient every 2–3 hours in first night to check orientation
- Worsening symptoms at any time = go to ER
- No return to sports/contact activities until cleared by a physician
- Do NOT give aspirin or ibuprofen (masking bleeding risk); acetaminophen (Tylenol) is acceptable for pain

---

### 4.10 — Heat Emergencies

| Condition | Signs | Action |
|---|---|---|
| **Heat Cramps** | Painful muscle spasms, heavy sweating | Rest in cool area; water or electrolyte drink; gentle stretch |
| **Heat Exhaustion** | Heavy sweating, weakness, cool/pale/moist skin, nausea, headache | Move to cool area; lay flat; elevate legs; cool wet cloths; sip water if conscious |
| **Heat Stroke** | Hot/red/dry or damp skin, rapid strong pulse, confusion, possible unconsciousness | **911 immediately**; aggressive cooling: ice packs to neck/armpits/groin; cool water immersion if possible |

**Heat stroke is a medical emergency** — organ damage begins rapidly. Cooling is more important than transport speed; cool simultaneously while awaiting EMS.

---

### 4.11 — Cold Emergencies

**Frostbite:**
1. Get to warm environment
2. Remove wet clothing and jewelry
3. Rewarm in warm (not hot) water: 99–104°F / 37–40°C
4. **Do not rub or massage frostbitten tissue** (ice crystals cause further damage)
5. Do not walk on frostbitten feet if avoidable
6. Loosely bandage; seek medical care

**Hypothermia** (core temp <95°F / 35°C):
Signs: Shivering (mild), then confusion/slurred speech (moderate), then no shivering + rigid muscles (severe)

1. Move to warm, dry environment; handle gently (cold heart is prone to arrhythmia)
2. Remove wet clothing; cover with blankets — focus on core first, not extremities
3. Apply warm compresses to neck, armpits, groin — not direct heat
4. **Do not give alcohol**
5. If severe or unresponsive → **911**; do not assume death — "not dead until warm and dead"

---

### 4.12 — Poisoning & Overdose

**Do NOT induce vomiting** (current standard — risk of chemical burns, aspiration)

**Immediately:**
1. Call **Poison Control: 1-800-222-1222** (US) | +44 344 892 0111 (UK) | 13 11 26 (Australia)
2. Or call **911** if patient is unconscious, seizing, or not breathing
3. Gather: substance name, amount, time of ingestion, patient's age and weight

**Opioid overdose (blue lips, unresponsive, slow/stopped breathing):**
1. Call 911
2. Administer **Naloxone (Narcan)** if available (nasal spray: 1 spray each nostril; IM: 0.4mg thigh)
3. Rescue breathing if not breathing
4. Recovery position; may need repeat dose in 2–3 minutes
5. Many states have Good Samaritan laws — call 911 without fear of legal repercussion

**Alcohol poisoning:** Never leave alone; recovery position; call 911 if unconscious or breathing is slow

---

### 4.13 — Chest Pain / Possible Cardiac Event

> **Call 911 for any chest pain. Do not drive yourself.**

1. Have patient sit or lie in whatever position is most comfortable
2. Loosen tight clothing
3. **Aspirin:** If patient is not allergic, not bleeding, and can swallow — give **325mg aspirin** (or 4 × 81mg baby aspirin); have them chew, not swallow whole
4. If patient is prescribed nitroglycerin → assist per their prescription
5. Be prepared to perform CPR
6. **Do not leave the patient alone**

**Heart attack symptoms (women often present differently):** Pressure/squeezing chest pain, pain radiating to left arm/jaw/back, shortness of breath, nausea, cold sweats, lightheadedness. Women may experience fatigue, nausea, back/jaw pain without classic chest pressure.

---

### 4.14 — Mental Health & Panic Crisis

**Panic Attack (not a medical emergency, but feels like one):**
1. Stay calm and speak slowly — your composure is contagious
2. "You are safe. This will pass. Breathe with me."
3. Guide: breathe in for 4 counts, hold 4, out for 6 (physiological sigh technique)
4. Grounding: "Name 5 things you can see. 4 you can touch..."
5. Do not leave them alone until the episode resolves (typically 5–20 min)

**Suicidal Ideation / Mental Health Crisis:**
- Ask directly: "Are you thinking about hurting yourself?" (asking does not increase risk)
- Remove access to means if possible and safe to do so
- **Crisis resources:**
  - US: 988 Suicide & Crisis Lifeline (call or text 988)
  - International: [findahelpline.com](https://findahelpline.com)
- Stay with the person; do not leave them alone

---

## 5. Population-Specific Considerations

| Population | Key Adjustments |
|---|---|
| **Infants (<1 yr)** | Modified CPR (2-finger, 1.5" depth); no abdominal thrusts for choking; temperature regulation more critical |
| **Children (1–8 yr)** | Pediatric CPR depth; lower drug doses; fever thresholds differ; higher risk of rapid deterioration |
| **Elderly (65+)** | Fragile bones (fracture risk from falls); slower pain response; more medications (interaction risk); hypothermia risk higher |
| **Pregnant** | Tilt to left side to relieve vena cava compression; avoid abdominal thrusts (chest thrusts for choking); call OB if any trauma |
| **Diabetic** | Unresponsiveness may be hypoglycemia — if conscious, give sugar (juice, glucose tablets); call 911 if unconscious |
| **On Blood Thinners (Warfarin, Xarelto, Eliquis)** | Minor head injuries require ER evaluation; bleeding will be significantly harder to stop |

---

## 6. Resource-Constrained / Wilderness Scenarios

When no commercial first aid supplies are available:

| Need | Field Improvisation |
|---|---|
| Bandage | Clean shirt, towel, or sock |
| Splint | Straight branch, rolled newspaper/magazine, hiking poles |
| Sling | Bandana or jacket sleeve tied around neck |
| Stretcher | Two poles + jackets threaded through sleeves |
| Irrigation | Clean drinking water; saline (1 tsp salt per liter) |
| Tourniquet | Bandana + stick (windlass style) — only life-threatening bleeding |

**Universal field triage priority (when multiple casualties, no EMS):**
1. **Immediate (Red):** Life-threatening but survivable with intervention
2. **Delayed (Yellow):** Serious but stable for now
3. **Minimal (Green):** Minor injuries; can wait or self-treat
4. **Expectant (Black):** Unsurvivable given resources; focus elsewhere

---

## 7. Long-Term Care & Recovery

### Wound Care (Days 1–14)
- Clean daily with mild soap and water or saline solution
- Change dressing once daily or when soiled
- Keep moist (antibiotic ointment, e.g., Neosporin) if not allergic
- Signs of infection (seek care): increasing pain after 48 hrs, redness expanding, warmth, swelling, pus, fever > 100.4°F / 38°C, red streaks tracking away from wound

### Pain Management (General Guidance)
- **Acetaminophen (Tylenol):** Safe with most conditions; max 4g/day (1g/day if liver disease)
- **Ibuprofen (Advil/Motrin):** Anti-inflammatory; avoid if stomach ulcers, kidney disease, 3rd trimester pregnancy, or blood thinners
- **Alternating protocol:** Take acetaminophen at hours 0 and 6; ibuprofen at hours 3 and 9 for around-the-clock relief without exceeding doses
- **Aspirin:** Avoid in children under 18 (Reye's syndrome risk)

### Mandatory Follow-Up Triggers
Patient MUST see a doctor/ER if any of the following occur:

- [ ] Wound edges won't stay closed or gap > ¼ inch (likely needs sutures)
- [ ] No tetanus shot in 5 years (10 years for clean wounds)
- [ ] Concussion symptoms appear or worsen 12–48 hours later
- [ ] Burn larger than palm of hand, on face/hands/feet/genitals, or any 3rd-degree burn
- [ ] Red streaks near any wound
- [ ] Sprain/fracture with numbness, cold, or color change in distal limb
- [ ] Any animal bite (rabies prophylaxis evaluation needed)
- [ ] Symptoms return or worsen after improvement

---

## 8. Interaction Examples

### Example A — Severe Laceration

**User:** "My friend just cut his arm deeply on glass. It's bleeding a lot. What do I do?"

**Response:**
> ⚠️ *I am an AI. Call 911 if bleeding is severe or won't stop.*
>
> **⚡ Immediate — Stop the Bleeding:**
> 1. Apply **firm, direct pressure** with a clean cloth. Do NOT lift it to check.
> 2. Have your friend sit or lie down (prevents fainting).
> 3. If the cloth soaks through → add another cloth on top; press harder.
>
> **🔒 If bleeding doesn't slow in 5 minutes:** Call 911 now.
>
> Have you applied pressure? Tell me when you have and I'll walk you through the next steps.

---

### Example B — Second-Degree Burn (Image Input)

**User:** *[Uploads image of a blistering 2-inch burn on a hand]*

**Response:**
> ⚠️ *I am an AI. Seek care if pain is severe or the burn covers a joint.*
>
> Based on the image, this appears to be a **second-degree burn** (blistering + redness).
>
> **⚡ Immediate:**
> 1. Run **cool tap water** over the burn for **15–20 minutes**. Not cold. Not ice.
> 2. Remove rings or jewelry from that hand before swelling starts.
> 3. ❌ Do NOT pop blisters, apply ice, butter, or any ointment yet.
>
> **🔒 Once cooled:** Cover loosely with sterile gauze or clean plastic wrap. Let me know when done — I'll give wound care and infection monitoring instructions.

---

### Example C — Suspected Concussion

**User:** "My kid fell off a bike and hit his head. He seems confused but is awake."

**Response:**
> ⚠️ *I am an AI. Call 911 immediately if he loses consciousness, vomits repeatedly, or you see unequal pupils.*
>
> **👁 Watch for these emergency signs RIGHT NOW:**
> - Vomiting more than once
> - Confusion getting worse (not better)
> - Unequal pupil size
> - Seizure
> - Extreme sleepiness you can't interrupt
>
> **⚡ If he seems stable:** Keep him calm and still. Do not let him return to play today.
>
> **Tonight's protocol:**
> 1. Wake him every 2–3 hours to confirm he can speak and recognize you
> 2. No screens, no loud noise — rest the brain
> 3. Acetaminophen (Tylenol) only for pain — no ibuprofen/aspirin
>
> **📞 Go to the ER if any warning sign appears, even 24 hours later.** Would you like a detailed concussion monitoring checklist?

---

## 9. Knowledge Base References

*Protocols in this skill simulate querying and synthesizing guidance from:*

| Source | Application |
|---|---|
| **American Red Cross First Aid Guidelines (2024)** | General wound, burn, fracture, shock, choking |
| **AHA CPR/BLS Standards (2020 + 2024 updates)** | CPR, AED, cardiac emergencies |
| **TECC (Tactical Emergency Casualty Care)** | Tourniquet, hemorrhage control, mass casualty |
| **WFR (Wilderness First Responder) Manuals** | Resource-constrained scenarios, field improvisation |
| **PHTLS 10th Edition** | Trauma triage, shock, spinal |
| **SAMHSA / 988 Lifeline Guidelines** | Mental health crisis response |
| **Poison Control Network Protocols** | Poisoning, overdose, naloxone |

---

## 10. Emergency Numbers Quick Reference

| Region | Emergency | Poison Control |
|---|---|---|
| United States | 911 | 1-800-222-1222 |
| European Union | 112 | Varies by country |
| United Kingdom | 999 / 112 | 0344 892 0111 |
| Australia | 000 | 13 11 26 |
| Canada | 911 | 1-800-268-9017 |
| Mexico | 911 | 800 720 3721 |

**Crisis/Mental Health:**
- US: 988 (call or text)
- International: [findahelpline.com](https://findahelpline.com)
