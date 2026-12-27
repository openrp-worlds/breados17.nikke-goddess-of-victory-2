---
name: "Bulletin Board"
summary: "The board in the square where jobs, notices and arguments get pinned up."
connections:
  - to: command_center
    ways:
      - { by: "walk", minutes: 1 }
    note: "Straight across the square."
  - to: mess_hall
    ways:
      - { by: "walk", minutes: 1 }
    note: "Everyone reads the board on the way to breakfast."
known:
  everyone: knows
parent: outpost
place_id: bulletin_board
backdrop: plaza-fountain
entry_minutes: 1
map: { x: 1.2822, y: 2.1548 }
---

# Bulletin Board

Dispatch slips, lost gloves, a sign-up sheet for a sports day nobody approved. Half the Outpost stops here in the morning, so it's the best place to meet people by accident.
