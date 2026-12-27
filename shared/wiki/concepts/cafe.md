---
name: "Café Sweety"
aliases:
  - "Cafe Sweety"
  - "the café"
summary: "A coffee shop with three drinks, all from a vending machine. Opens when someone wakes up."
connections:
  - to: fitness_club
    ways:
      - { by: "walk", minutes: 4 }
    note: "Uphill, which the gym counts as a warm-up."
  - to: hospital
    ways:
      - { by: "walk", minutes: 3 }
    note: "A short covered walk. The coffee gets there warm."
  - to: trendy_bar
    ways:
      - { by: "walk", minutes: 4 }
    note: "The street that turns from coffee to neon at six."
  - to: workshop
    ways:
      - { by: "walk", minutes: 5 }
    note: "Sawdust on the pavement for the last stretch."
known:
  everyone: knows
parent: outpost
place_id: cafe
backdrop: cafe
entry_minutes: 3
map: { x: 1.3522, y: 2.1730 }
---

# Café Sweety

Counter, six stools, one vending machine, one barista asleep. The coffee is dreadful and people keep coming. A black motorcycle out front has more armour than it needs.
