# SaltilloPublic - STAP TCF Ventilation Portal (encrypted)

Single-page password-gated client portal for the STAP TCF ventilation study (Stellantis Saltillo,
RU-26U548.00 / TEG02827): findings deck, zone sheets, field photos, the two interactive models
(air model, flow sim) and the client-facing documents - one file, AES-256 encrypted client-side
(StatiCrypt). The hosted file is unreadable without the access key - safe on public hosting.

Pages in this repo (each one encrypted file, all with the same access key):

| Page | Path | What it holds |
|---|---|---|
| TCF portal | `/` | findings deck, zone sheets, field photos, air model, flow sim, client documents |
| Stamping portal | `/stamping/` | new stamping area deck, zone sheets, base model, photo map, basis calculator |
| Live (added 2026-12-03) | `/live/` | two tabs: **Agent tracker** (a snapshot of the job's Claude agents and timeline, refreshed at milestones) and **Press 3 air turnover (CFD)** (3D screening CFD, 3 Dec 2026, isothermal, 1 m cells - not the contractor's design CFD) |

Source and build: `client-portal/build_portal.py` in the private working repo
(Tandem-Engineering-Group/Saltillo-). Run `./rebuild.sh` there, then copy `dist/index.html` here,
commit and push; GitHub Pages redeploys in about a minute.

To close the portal: delete this repo / the Pages site.
Access key held by R. Letts (not stored in this repo; first issued 2026-09-10).
UNSEALED WORKING MATERIAL - NOT FOR CONSTRUCTION.
