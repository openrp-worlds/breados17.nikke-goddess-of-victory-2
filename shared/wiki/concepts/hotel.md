---
name: "Hotel"
summary: "Rooms for visitors from the Ark. Front desk always open."
connections:
  - to: library
    ways:
      - { by: "walk", minutes: 5 }
    note: "Lamps, benches, and guests with maps held upside down."
  - to: nikke_dorm
    ways:
      - { by: "walk", minutes: 4 }
    note: "The laundry carts have right of way."
  - to: theater
    ways:
      - { by: "walk", minutes: 4 }
    note: "Red carpet for the first ten metres, then plain floor."
  - to: train_station
    ways:
      - { by: "walk", minutes: 7 }
    note: "Porters and wheeled bags."
known:
  everyone: knows
parent: outpost
place_id: hotel
backdrop: hotel-room
entry_minutes: 4
map: { x: 1.1912, y: 2.2178 }
---

# Hotel

Four floors, carpet, a bell. Visiting officers complain about the pillows. The top suite has a bath.
