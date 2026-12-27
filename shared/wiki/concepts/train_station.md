---
name: "Outpost Station"
summary: "The little station at the mouth of the tunnel. Trams to the Ark day and night."
known:
  everyone: knows
parent: outpost
place_id: train_station
backdrop: tunnel-mouth
entry_minutes: 5
map: { x: 1.3872, y: 2.3102 }
connections:
  - to: tunnel_west
    ways:
      - { by: "walk", minutes: 1 }
    note: "The tram leaves from here."
---

# Outpost Station

One platform, a clock that's always right, a waiting room with a heater. Crews from [[infinity_rail]] stop here for tea. Whoever arrives from the Ark is seen here first.
