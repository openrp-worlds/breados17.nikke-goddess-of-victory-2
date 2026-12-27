---
name: "Frozen Forest"
summary: "Dead pines, standing up, coated in ice. Sound carries."
known:
  everyone: heard of
  unlimited: knows
  pilgrims: knows
  counters: knows
parent: northern_region
place_id: frozen_forest
backdrop: frozen-pines
entry_minutes: 720
map: { x: 0.5000, y: 0.9900 }
connections:
  - to: mage_land
    ways:
      - { by: "walk", minutes: 240 }
  - to: far_lands
    ways:
      - { by: "transport", minutes: 720 }
      - { by: "march", minutes: 4300 }
    note: "Off every map the Ark prints."
---

# Frozen Forest

A century dead and they haven't noticed. If you lean on one, it rings.
