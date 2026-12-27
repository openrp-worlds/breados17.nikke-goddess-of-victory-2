---
name: "Tunnel, Outpost End"
summary: "The Outpost end of the tram tunnel."
known:
  everyone: knows
parent: tunnel
place_id: tunnel_west
entry_minutes: 20
map: { x: 1.389, y: 2.2386 }
connections:
  - to: tunnel_east
    ways:
      - { by: "tram", minutes: 12 }
      - { by: "walk", minutes: 38 }
    note: "The only link between the Outpost and the Ark."
---

# Tunnel, Outpost End

A buffer, a lamp, a painted line. Somebody has chalked how many steps it is to the Ark, and somebody else has corrected it.
