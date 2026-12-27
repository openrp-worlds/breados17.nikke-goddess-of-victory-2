---
name: "Central Government District"
summary: "The government quarter in the middle of the Ark. Papers checked at most doors."
known:
  everyone: knows
parent: ark
place_id: central_district
backdrop: city-street
entry_minutes: 700
map: { x: 2.4389, y: 2.6666 }
connections:
  - to: royal_road
    ways:
      - { by: "AZX", minutes: 5 }
      - { by: "walk", minutes: 480 }
  - to: residential_district
    ways:
      - { by: "AZX", minutes: 5 }
      - { by: "walk", minutes: 400 }
    note: "The short line across the middle."
  - to: dome_of_eternity
    ways:
      - { by: "service lift", minutes: 25 }
    note: "Maintenance pass needed."
---

# Central Government District

Tall white offices with no names on them. Everyone here walks quickly and carries a folder.
