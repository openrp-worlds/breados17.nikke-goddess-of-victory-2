---
name: "City Ruins"
summary: "A dead city an hour from the landings; most missions start here."
known:
  everyone: heard of
  counters: knows
  absolute: knows
  scouts: knows
  pilgrims: knows
parent: surface
place_id: city_ruins
backdrop: overgrown-city
entry_minutes: 60
map: { x: 2.2400, y: 1.1300 }
connections:
  - to: theme_park
    ways:
      - { by: "walk", minutes: 110 }
    note: "The main road out. The wheel shows above the roofs for the last hour."
  - to: storm_plain
    ways:
      - { by: "walk", minutes: 50 }
    note: "Out past the last tower blocks. Watch the sky."
  - to: rapture_factory
    ways:
      - { by: "walk", minutes: 90 }
---

# City Ruins

Towers with their glass gone, a stopped fountain, buses in a row waiting for a light to change. It's good for salvage and bad for echoes.
