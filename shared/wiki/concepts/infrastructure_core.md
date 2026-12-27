---
name: "Infrastructure Core"
summary: "A room of dials that says how the Outpost is doing. Nobody visits."
connections:
  - to: trendy_bar
    ways:
      - { by: "walk", minutes: 7 }
    note: "A service corridor that comes out behind the kitchen."
  - to: warehouse
    ways:
      - { by: "walk", minutes: 8 }
    note: "Long, straight and always a little cold."
  - to: workshop
    ways:
      - { by: "walk", minutes: 4 }
    note: "Step over the cables."
known:
  outpost_people: knows
  everyone: heard of
parent: outpost
place_id: infrastructure_core
backdrop: machine-room
entry_minutes: 5
map: { x: 1.3872, y: 2.1338 }
---

# Infrastructure Core

Water, air, heat, headcount. A big number in the middle goes up when things are built. It's oddly calming.
