# SG MULTIMODAL EV — Project Package

Planted Dec 11, 2026, from the founder's concept: "SG MULTI MODAL for any electronic
vehicle, diagnose, repair, reenergize etc." Grounded the same day by Discovery Engine
Scan № 5 (see README).

## The problem in plain words

Electric vehicles rarely fail without warning — they whisper first. A cell drifting
out of balance, a bearing beginning to sing, a charge curve slowly changing shape.
The whispers are recorded, but scattered across systems an owner cannot read, in
languages written for engineers. By the time the whisper becomes a shout, the repair
is expensive and the vehicle is standing still.

## The design — six layers

1. **Sense** — gather the modes the vehicle already produces: battery cell data,
   thermal readings, motor sound and vibration, charging behaviour, driving pattern,
   and the owner's own reported symptoms.
2. **Clean** — reject the noise: a single odd reading is parked, never reported as
   a finding.
3. **Fuse** — read the modes together over time. Trends, not moments. A cell that
   drifts only on hot days after fast charging is a different story from a cell that
   drifts always.
4. **Agree** — the two-of-three consensus gate: a serious warning needs at least two
   independent modes pointing the same way.
5. **Advise** — plain-words outputs for the owner: what is changing, how sure the
   system is, what to do next, and who should do it (owner-level checks vs.
   professional work, always separated).
6. **Re-energize** — the recovery plan: cell balancing guidance, charging-habit
   repair, smart-charge scheduling, and an honest range estimate that reflects the
   battery's real health instead of its brochure number.

## Outputs

- **Morning picture** — the vehicle's health at a glance, in plain words.
- **Creep warnings** — slow changes caught early, each labelled with its evidence
  and its confidence.
- **Maintenance recommendations** — what to have checked, in what order, and why.
- **Re-energize plan** — how to bring the battery back toward its best self.
- **Workshop summary** — a one-page brief the owner can hand to a professional:
  the trends, the evidence, the consensus — so the human expert starts informed.

## What it will never do

- It will never instruct an owner to open a high-voltage battery pack.
- It will never present a suspicion as a diagnosis.
- It will never sell or shelf the owner's data.
- It will never tell an owner to keep driving on a safety finding.

## First patient (concept)

AERO-DUO, the founder's two-person eVTOL concept (fleet № 100), carries this design
in miniature in its Battery Safety board: isolated modules, continuous thermal
monitoring, redundant power controllers, "module isolated — landing advised."
SG MULTIMODAL EV is that board's ground-based brother: same laws, wheels instead
of rotors.

## Evidence base

Discovery Engine Scan № 5 (Dec 11, 2026), run of record "battery fault diagnosis":
28 confirmed candidates (papers + code), 44 unconfirmed; confirmed themes include
lithium ion, electric vehicle, anomaly detection, and maintenance recommendation.
Named honestly: whole-vehicle multimodal diagnostics as a phrase has no stocked
shelf yet — this design is a direction staked on the battery-first evidence, not a
claim that the finished science exists.

Concept stage. Nothing in this package is a measured result from a real vehicle.
