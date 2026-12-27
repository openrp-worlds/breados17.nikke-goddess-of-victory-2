---
name: "Broken Highway"
summary: "A raised road going west to the mountains, with pieces missing."
known:
  everyone: heard of
  counters: knows
  absolute: knows
  scouts: knows
  pilgrims: knows
parent: surface
place_id: old_highway
backdrop: broken-overpass
entry_minutes: 480
map: { x: 1.7200, y: 1.1000 }
connections:
  - to: transport_wreck
    ways:
      - { by: "walk", minutes: 540 }
    note: "Along the broken road, then down the hillside by rope."
  - to: northern_region
    ways:
      - { by: "transport", minutes: 240 }
      - { by: "march", minutes: 1500 }
    note: "Hours by transport, the last part on ice."
---

# Broken Highway

The quickest way north and the easiest place to be seen. Cars sit nose to tail for eleven kilometres.
