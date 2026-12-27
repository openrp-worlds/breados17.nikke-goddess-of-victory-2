---
name: "East Lower Gate"
summary: "The company elevator's gate in the Ark. Company pass or mission number."
known:
  everyone: heard of
  outpost_people: knows
parent: elevator_east
place_id: east_lower_gate
backdrop: elevator-gate
entry_minutes: 1
map: { x: 2.8678, y: 2.1926 }
connections:
  - to: royal_road
    ways:
      - { by: "AZX", minutes: 4 }
      - { by: "walk", minutes: 260 }
  - to: east_upper_gate
    ways:
      - { by: "elevator", minutes: 15 }
---

# East Lower Gate

Three reception desks for three companies, and one working light.
