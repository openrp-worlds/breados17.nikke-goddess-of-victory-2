---
name: "Outpost Defense"
summary: "The turrets, sensors and north wall. Off limits while an alert is on."
connections:
  - to: tactics_academy
    ways:
      - { by: "walk", minutes: 6 }
    note: "The cadets run it. Everyone else walks."
known:
  outpost_people: knows
  everyone: heard of
parent: outpost
place_id: outpost_defense
backdrop: gun-emplacement
entry_minutes: 6
map: { x: 1.1128, y: 2.0792 }
---

# Outpost Defense

Gun turrets on rails, a sensor mast, and a wall with patches on its patches. When small [[raptures]] wander down the old shafts, this is where they stop. Most people here can sleep through it.
