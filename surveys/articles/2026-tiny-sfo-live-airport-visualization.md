**English** | [日本語](2026-tiny-sfo-live-airport-visualization.ja.md)

# Tiny SFO as a browser visualization of a changing airport

## Overview

- An interactive browser model of San Francisco International Airport by Eliot Hertenstein.
- The interface brings aircraft, flights, trains, and airport information into one map and offers flight search and a TV mode.
- Feeds differ in what they measure. The project marks Caltrain positions as timetable-based estimates.

## Six practical takeaways

- Tiny SFO presents a small browser model of San Francisco International Airport.
- The attribution identifies OpenStreetMap for mapping, adsb.fi for aircraft, and flysfo.com for flight information.
- It separately credits sources for airport information and for BART.
- Caltrain positions use the GTFS timetable to estimate location.
- A project like this can label observations and estimates separately and give each layer a visible source.
- The source review covered the interface and its credits. Feed freshness, coverage, and positional accuracy were not measured.

## Source and verification scope

- Eliot Hertenstein, *Tiny SFO*. Project and on-site attribution checked 2026-11-30. The site’s release date was not established.
- [Interactive site](https://tinysfo.com/) · [Creator’s website](https://eliot.sh) · [Caltrain developer resources](https://www.caltrain.com/developer-resources)

## What the page shows

The opening view puts a small airport model and multiple feeds in a single scene. The attribution distinguishes aircraft data, published flight information, BART data, and timetable-derived Caltrain estimates. The view exposes provenance without requiring users to learn each upstream format.

## Related note

[AI-assisted self-hosting with versioned infrastructure](2026-jan-lukas-else-ai-assisted-self-hosting.md) offers a separate example of a small personal project that draws value from combining existing components.

## Proposed small check

Make a static prototype with synthetic position observations and timetable estimates. Add provenance, observation timestamps, and a label for entries with missing or stale data. Check whether a reader can tell where a position came from. Status is proposed.
