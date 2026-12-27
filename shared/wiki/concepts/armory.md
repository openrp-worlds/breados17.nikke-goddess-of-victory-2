---
name: "Armory"
summary: "Weapons store and shooting range. Sign in at the desk; the range closes at 22:00."
connections:
  - to: generator
    ways:
      - { by: "walk", minutes: 5 }
    note: "You hear the power plant before you see it."
  - to: warehouse
    ways:
      - { by: "walk", minutes: 5 }
    note: "A service road with yellow lines. The forklifts don't stop."
  - to: workshop
    ways:
      - { by: "walk", minutes: 6 }
    note: "Along the yard fence. Mind the robot dog."
known:
  outpost_people: knows
  everyone: heard of
parent: outpost
place_id: armory
backdrop: armory
entry_minutes: 5
map: { x: 1.3480, y: 2.0792 }
---

# Armory

Racks to the ceiling, a repair bench, eight lanes. The scoreboard by the door is a source of ill feeling. [[neon]] is not allowed to order for it any more. [[absolute]] have lane one whenever they're here, and nobody has ever said that out loud.
