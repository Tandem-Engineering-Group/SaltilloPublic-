# SaltilloPublic - STAP ventilation pages (encrypted)

Password-protected pages for the ventilation work at Stellantis Saltillo (STAP), by the Tandem Eng team. Each page is one
encrypted file (AES-256, decrypted in the browser); without the access key a hosted file cannot be read, so it is safe on
public hosting.

| Page | Path | What it holds |
|---|---|---|
| TCF portal | `/` | findings deck, zone sheets, field photos, air model, flow simulation, client documents |
| Stamping portal | `/stamping/` | new stamping area deck, zone sheets, base model, photo map, basis calculator |
| Live | `/live/` | four tabs: **Press 3 air turnover (CFD)** - screening CFD (isothermal, about 1 m cells) of the Press 3 hall, for information - not the contractor's design-stage CFD; **Option 1 - PA-1 (base)** and **Option 2 - Alt. No. 1** - the two layouts as drawn in the bid documents; **Bid package - Stamping** - the Press 3 hall ventilation bid documents, single-sheet PDFs and a 3D model (the files are stored encrypted in `live/bid/`) |

All pages use the same access key. The access key is not stored in this repo; the Tandem Eng team issues it.

To close the pages: delete this repo / the Pages site.

Concept only - not sealed - for bid, not for construction. The contractor's engineers licensed in Mexico validate, complete
and seal the design.
