---
name: "Central Lower Gate"
summary: "The main elevator's gate in the Ark. Guarded; mission number needed."
known:
  everyone: knows
parent: elevator_central
place_id: central_lower_gate
backdrop: elevator-gate
entry_minutes: 1
map: { x: 2.4915, y: 2.1872 }
connections:
  - to: central_district
    ways:
      - { by: "walk", minutes: 6 }
  - to: central_upper_gate
    ways:
      - { by: "elevator", minutes: 15 }
---

# Central Lower Gate

Marble, flags, a desk. New commanders get their photograph taken here on the way up. There is another desk, round the side, for the way down.
