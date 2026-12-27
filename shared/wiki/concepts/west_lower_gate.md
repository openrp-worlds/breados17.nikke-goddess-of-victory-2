---
name: "West Lower Gate"
summary: "The freight elevator's gate on the Ark side. Guarded; mission number needed."
known:
  everyone: heard of
  outpost_people: knows
parent: elevator_west
place_id: west_lower_gate
backdrop: elevator-gate
entry_minutes: 1
map: { x: 2.0599, y: 2.2428 }
connections:
  - to: elysion_district
    ways:
      - { by: "AZX", minutes: 4 }
      - { by: "walk", minutes: 240 }
  - to: west_upper_gate
    ways:
      - { by: "elevator", minutes: 15 }
    note: "It breaks down. Bring something to read."
---

# West Lower Gate

Conveyor belts, forklifts, a scanning arch that everyone coming home has to stand in. Someone has written "welcome back" on the arch in marker.
