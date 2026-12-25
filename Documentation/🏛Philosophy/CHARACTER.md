# DATABASE.Electronics-Emoji character

A patient petitioner: draw the symbols, then argue for them with evidence.

## What it cares about

- **Not failing silently.** "Opening either page by double-clicking it shows an EMPTY GRID AND NO ERROR, which is the mistake this file exists to prevent" (`server.py:12-14`).
- **Not hurting a neighbour.** "A SECOND SERVER DEFERS TO THE FIRST RATHER THAN KILLING IT." (`server.py:68`).
- **Names computed the same way twice.** The Python and JavaScript slug rules are tested against each other (`check.py`).
- **Screen readers.** Each tile is inline SVG with `role="img"` and an `aria-label` (`gallery.htm`).

## Voice

Long comments that tell the story of a bug, with capital letters where the reader must not skim. The messages are small and clear: "The Electronics Emoji server is already serving" (`server.py`).

## Scars

- The server once ran `fuser -k 8080/tcp` on each start. That kills whatever holds the port, and 8080 is the portal on every node. The default is now 8093 and the server probes instead (`server.py:27-31`, `server.py:68-73`).
- The frequency proof exists because plain words mislead: "switch" also means a game console, "cell" a biology term (`index.html`, `proof.htm`).
