---
name: "Admire Harbour"
summary: "The quay on the coast where Aegis's battleship puts in, on the rare days that she's let out."
known:
  everyone: heard of
  aegis: close
parent: reclaimed_coast
place_id: harbour
backdrop: grey-harbour
entry_minutes: 60
map: { x: 3.8600, y: 1.2100 }
connections:
  - to: blue_water_island
    ways:
      - { by: "ship", minutes: 90 }
  - to: sunken_station
    ways:
      - { by: "ship", minutes: 60 }
  - to: seaside
    ways:
      - { by: "walk", minutes: 110 }
      - { by: "transport", minutes: 12 }
  - to: coral_island
    ways:
      - { by: "ship", minutes: 150 }
  - to: witch_island
    ways:
      - { by: "ship", minutes: 480 }
    note: "Row the last part."
---

# Admire Harbour

Bollards worn by a hundred years of nobody, new ropes, a painted line where the gangway goes. [[aegis|Aegis]] keep a hut here with three hammocks, a stove and a flag. When the ship isn't in, which is nearly always, it's three women and a very large empty dock.
