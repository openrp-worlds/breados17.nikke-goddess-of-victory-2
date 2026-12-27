---
name: "Landing Camp"
summary: "A field camp near the landings where squads regroup."
known:
  everyone: heard of
  outpost_people: knows
parent: surface
place_id: landing_camp
backdrop: field-camp
entry_minutes: 20
map: { x: 2.4000, y: 1.2300 }
connections:
  - to: city_ruins
    ways:
      - { by: "walk", minutes: 45 }
      - { by: "transport", minutes: 12 }
  - to: storm_plain
    ways:
      - { by: "walk", minutes: 40 }
  - to: lost_sector_gate
    ways:
      - { by: "walk", minutes: 60 }
      - { by: "transport", minutes: 20 }
  - to: old_gate
    ways:
      - { by: "walk", minutes: 70 }
  - to: theme_park
    ways:
      - { by: "walk", minutes: 120 }
      - { by: "transport", minutes: 35 }
  - to: lake_institute
    ways:
      - { by: "walk", minutes: 400 }
      - { by: "transport", minutes: 90 }
    note: "South, round the bad ground."
---

# Landing Camp

Tarps, a relay mast, a stove. There's a list of call signs on a board, and a stub of chalk to cross them off with.
