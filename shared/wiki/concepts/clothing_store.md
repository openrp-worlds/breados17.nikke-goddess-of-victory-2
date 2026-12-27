---
name: "Clothing Store"
summary: "Racks, mirrors, a fitting room with a queue. Open 10:00 to 19:00."
connections:
  - to: fitness_club
    ways:
      - { by: "walk", minutes: 4 }
    note: "Shop windows most of the way."
  - to: shopping_mall
    ways:
      - { by: "walk", minutes: 4 }
    note: "The shopping street. Slow going at weekends."
  - to: swimming_pool
    ways:
      - { by: "walk", minutes: 6 }
    note: "People walk it in sandals and regret it."
  - to: wings_statue
    ways:
      - { by: "walk", minutes: 3 }
    note: "A small arcade, then the fountain."
known:
  everyone: knows
parent: outpost
place_id: clothing_store
backdrop: clothes-shop
entry_minutes: 4
map: { x: 1.3494, y: 2.2584 }
---

# Clothing Store

Work clothes at the front, everything else at the back. The dressmaker takes in uniforms for free if you sit still. The coats at the very back are [[unlimited]]'s order: they fit a bear.
