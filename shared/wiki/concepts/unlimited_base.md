---
name: "Unlimited Base"
aliases:
  - "Northern Base"
summary: "The rescue squad's station: thick walls, warm lights, hot drinks. Anyone lost may come in."
known:
  everyone: heard of
  unlimited: close
parent: northern_region
place_id: unlimited_base
backdrop: snow-lodge
entry_minutes: 60
map: { x: 1.1600, y: 0.9900 }
connections:
  - to: hot_springs
    ways:
      - { by: "snowmobile", minutes: 25 }
      - { by: "walk", minutes: 240 }
  - to: polar_den
    ways:
      - { by: "walk", minutes: 40 }
  - to: frozen_facility
    ways:
      - { by: "snowmobile", minutes: 50 }
      - { by: "walk", minutes: 460 }
  - to: glitter_mountain
    ways:
      - { by: "snowmobile", minutes: 40 }
      - { by: "walk", minutes: 400 }
  - to: glacier_cliff
    ways:
      - { by: "snowmobile", minutes: 25 }
      - { by: "walk", minutes: 240 }
---

# Unlimited Base

A dome half under snow with a red lamp that is never put out. Bunks, a repair bay, a kitchen, a wall of photographs of everyone they've brought back.

Next door there's a hot spring with a proper bath house, built by some hopeful company and left. [[ludmilla]] runs it now. It's open to any Nikke on duty in the North. The towels are counted.
