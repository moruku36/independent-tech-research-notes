**English** | [日本語](2026-wolk-claude-rubin-dwarf-planet-candidate.ja.md)

# Joshua Wolk’s Claude-assisted search for a dwarf planet candidate

## Overview

- Joshua Wolk reports a search with Claude that identified a distant-object candidate in 2025 Rubin Observatory observations.
- The article credits Claude with spotting a bug in the orbit code and reports 13 matching archival images, extending the observed span to 12 years.
- The author reports a candidate and a submission to the Minor Planet Center. Its size is estimated and its shape is unresolved.

## Six practical takeaways

- The initial detections came from Rubin’s 2025 data in a crowded part of the Milky Way.
- Wolk reports that Claude Fable 5.2 identified an orbit-code bug while the team was trying to find the object in earlier surveys.
- After the fix, the search identified 13 archival images from 2013–2019. Including Rubin’s images yielded a reported 12-year span.
- The article reports one orbit fitting the positions within 0.08 arcseconds and an estimated diameter of about 590 km that depends on assumed reflectivity.
- The author says observations were submitted to the Minor Planet Center. A formal designation or dwarf planet classification for this candidate was not independently confirmed.
- A reproducible follow-up would keep the search inputs, code version, astrometry, and fit residuals available for independent review.

## Source and verification scope

- Joshua Wolk, *Claude and I Found a Dwarf Planet Candidate*, 2026-11-11. Checked 2026-12-01. The observation counts, residuals, and size are attributed to the report. No independent fit or catalog identification was made.
- [Wolk’s report](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate) · [IAU definition](https://www.iau.org/static/resolutions/Resolution_GA26-5-6.pdf)

## What the evidence supports

Earlier detections recovered from archives extend the time span available to constrain an orbit. A close positional fit strengthens the candidate identification. Diameter inferred from brightness depends on an albedo assumption. The IAU definition includes an approximately round shape due to self-gravity, which the reported fit cannot measure.

## Catalog context

Rubin’s separate announcement names 2026 ED138 and credits Matthew Holman. Wolk describes a candidate in 2025 images and says its observations were filed with the MPC. This note records the candidate without assigning a designation. [Rubin’s 2026 ED138 announcement](https://rubinobservatory.org/news/rubin-first-dwarf-planet-candidate)

## Related note

[The Chabot sketchbook attribution](2026-humphries-astra-chabot-sketchbook.md) likewise records how an AI-generated lead gained support when people examined archived evidence.

## Proposed small check

Use a public set of positions for a known object. Fit an orbit to one subset and check held-out observations and residuals against the published result. Status is proposed.
