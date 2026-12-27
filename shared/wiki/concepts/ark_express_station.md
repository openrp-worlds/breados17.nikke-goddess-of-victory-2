---
name: "Ark Express Station"
aliases:
  - "AZX station"
  - "Ark station"
summary: "The Ark's great railway station, home of the AZX and the tram to the Outpost. Trains 5:00 to 1:00."
known:
  everyone: knows
parent: ark
place_id: ark_express_station
backdrop: station
entry_minutes: 12
map: { x: 1.7439, y: 2.7166 }
connections:
  - to: elysion_district
    ways:
      - { by: "AZX", minutes: 5 }
      - { by: "walk", minutes: 340 }
    note: "The AZX ring line, clockwise."
---

# Ark Express Station

Brass clock, glass roof, a hundred thousand feet a day. The names from [[afx_bombing|the AFX]] are on the wall by platform four, and people touch it as they pass. The crew room is behind the ticket office.
