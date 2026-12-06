# PGS 40 / buffer sizing research — recovered from an interrupted Codex run

Codex ran this research on 5 Dec 2026 between 22:51 and 22:55. It stopped when the ChatGPT usage limit was reached, before it had written any results to the repo. This folder holds what could be recovered from the session logs in `~/.codex/sessions/2026/12/05/`.

## The request

> Start analysing PGS40 guidelines and figure some rules out for the plotplan. Analyse all the components of the plot. Safety distances for example of the buffers. Advise me on what size buffers to use to skip extra guidelines. I've heard of the max 5 tonne storage at one time. Use the visualpfd repo for the data of the flows and legislation around the debits etc.

## Findings Codex stated before it stopped (unverified)

- **The 5-tonne limit is the Seveso lower-tier threshold for hydrogen.** It counts all the hydrogen present on the whole site, not per vessel.
- **The Dutch ARIE threshold for hydrogen is 1.5 tonnes.** This is the extra worker-safety risk assessment under the Arbeidsomstandighedenbesluit and Arbeidsomstandighedenregeling, Annex I. Sources mention a summation rule when several hazardous substances are present, including oxygen at 60 t.
- **VisualPFD's default buffers hold about 1.62 t of hydrogen** at their modelled full operating pressures. That is already **above the 1.5 t ARIE threshold** but below 5 t Seveso. Codex was about to compare smaller buffer options against the response time each of the 8 process trains would lose.

## Topics it was researching (no conclusions recovered)

- PGS 40 (v1.0, April 2026): internal safety distances, heat radiation, tube-trailer parking spot, measures against escalation inside the site boundary. The full guideline page is saved here as `pgs40-v1.0-april-2026.html`.
- PGS 35 internal safety distance definitions.
- External safety: Bkl annex VII, RIVM location-based risk method for electrolysers.
- Revised Industrial Emissions Directive (IED) / Bal: the 50 t/day hydrogen electrolysis permit threshold and Dutch implementation in 2026.
- EU ETS participation criteria for hydrogen production (NEa): the 5 t/day threshold.
- EU reporting under Regulation 2024/1244 for electrolysis.
- CJEU case C-224/24 on how "presence" of hazardous substances is counted under Seveso.
- Hynetwork entry conditions and pressure specification (Annex 12).
- Wetterskip Fryslân: groundwater abstraction (permit above 150,000 m³/yr for industry), discharge of process water.
- Fire brigade access in Fryslân (road at least 4.5 m wide, axle loads).
- ITM Neptune V spec sheet (5 MW stack).

## Not recoverable

Codex used three helper agents. Their reports back to the main agent are encrypted in the logs, so their detailed conclusions are lost. To rebuild them, re-run the analysis using this folder and `sources.md` as a starting point.

## Files

- `sources.md`: 147 web sources it consulted, grouped by site, with snippets.
- `search-queries.md`: the searches it ran (useful to redo the research quickly).
- `pgs40-v1.0-april-2026.html`: the full PGS 40 guideline page it downloaded.
