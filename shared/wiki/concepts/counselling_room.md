---
name: "Counselling Room"
summary: "A quiet room beside the Academy where Marciana sees people. Knock."
connections:
  - to: courthouse
    ways:
      - { by: "walk", minutes: 6 }
    note: "A hedge on both sides, so nobody sees who's coming."
  - to: observatory
    ways:
      - { by: "walk", minutes: 9 }
    note: "The long stairs. There's a bench halfway for a reason."
  - to: synchro_device
    ways:
      - { by: "walk", minutes: 5 }
    note: "You can feel the hum through your shoes."
  - to: tactics_academy
    ways:
      - { by: "walk", minutes: 3 }
    note: "Across the academy lawn."
known:
  outpost_people: knows
  everyone: heard of
parent: outpost
place_id: counselling_room
backdrop: log-room
entry_minutes: 5
map: { x: 1.1422, y: 2.1310 }
---

# Counselling Room

Two chairs, a box of tissues, a kettle. The blinds are half down on purpose. What's said here stays here, except for what goes in the notebook.
