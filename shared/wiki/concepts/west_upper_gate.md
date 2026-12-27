---
name: "West Upper Gate"
summary: "Where the freight elevator meets the surface."
known:
  everyone: heard of
  outpost_people: knows
parent: elevator_west
place_id: west_upper_gate
backdrop: bunker-door
entry_minutes: 15
map: { x: 2.0589, y: 1.4079 }
connections:
  - to: surface
    ways:
      - { by: "transport", minutes: 40 }
      - { by: "walk", minutes: 560 }
  - to: old_highway
    ways:
      - { by: "walk", minutes: 45 }
      - { by: "transport", minutes: 10 }
  - to: transport_wreck
    ways:
      - { by: "walk", minutes: 60 }
---

# West Upper Gate

A concrete bunker with a door as thick as a car. Beyond it is weather.
