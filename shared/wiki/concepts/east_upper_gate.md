---
name: "East Upper Gate"
summary: "Where the company elevator comes out on the surface."
known:
  everyone: heard of
  outpost_people: knows
parent: elevator_east
place_id: east_upper_gate
backdrop: container-yard
entry_minutes: 15
map: { x: 2.8556, y: 1.4112 }
connections:
  - to: surface
    ways:
      - { by: "transport", minutes: 40 }
      - { by: "walk", minutes: 560 }
  - to: chapel_ruins
    ways:
      - { by: "walk", minutes: 40 }
  - to: supply_cache
    ways:
      - { by: "walk", minutes: 90 }
      - { by: "transport", minutes: 20 }
---

# East Upper Gate

A half-buried bay full of rusting company crates. The nearest cover is eighty metres off, which people remember.
