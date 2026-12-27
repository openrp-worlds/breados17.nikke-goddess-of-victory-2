---
name: "Central Command"
summary: "The government's headquarters. Visitors sign in on the ground floor."
connections:
  - to: detention_block
    ways:
      - { by: "walk", minutes: 5 }
    note: "Stairs going down, and a guard who writes down your name."
  - to: enikk_core
    ways:
      - { by: "walk", minutes: 7 }
    note: "Two doors and a scan. Nobody is asked twice."
known:
  everyone: knows
parent: central_district
place_id: central_command
backdrop: grand-lobby
entry_minutes: 3
map: { x: 2.4686, y: 2.675 }
---

# Central Command

Eighty floors. Missions are approved here, usually by someone who has never been up. The Assembly is said to meet at the top, and the lift doesn't list the floor.
