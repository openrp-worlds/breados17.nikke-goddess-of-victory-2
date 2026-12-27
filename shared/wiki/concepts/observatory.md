---
name: "Observatory"
summary: "The lookout post, run by the Scouts; open to visitors when nothing is coming."
connections:
  - to: outpost_defense
    ways:
      - { by: "walk", minutes: 6 }
    note: "Along the top of the north wall."
  - to: radio_tower
    ways:
      - { by: "walk", minutes: 6 }
    note: "A windy catwalk with a good view."
known:
  outpost_people: knows
  everyone: heard of
parent: outpost
place_id: observatory
backdrop: view-from-above
entry_minutes: 7
map: { x: 1.1520, y: 2.0792 }
---

# Observatory

A tall narrow building with a periscope shaft to the surface and more screens than chairs. [[signal]] keeps blankets here. On a clear night you can look up the shaft and see one real star.
