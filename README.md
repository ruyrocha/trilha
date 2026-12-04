# trilha

Find your way, even offline :)

## What?

`trilha` is a maps and routing app that runs entirely in the browser. The
engine is written in Zig, using only its standard library, and compiled to
WebAssembly; the interface is TypeScript with WebGL, with no runtime
dependencies. It reads OpenStreetMap data, renders vector maps, searches
addresses, and computes driving, cycling and walking routes, all offline
once the data is downloaded.

## Why?

On Ilha do Mel the internet comes and goes, but people still need to get
places. `trilha` puts a whole country's map and router in a browser tab, with
nothing to ask a server.

## Hardcore feature

A country-scale router in a browser tab:

- Its own OpenStreetMap PBF parser (protobuf and inflate from scratch) and
  routing graph builder with turn restrictions and per-profile speeds
- Contraction hierarchies for all of Brazil, precomputed offline and streamed
  into the browser in chunks stored in IndexedDB, so the full graph never has
  to fit in memory at once
- Routes in under 50 ms anywhere in the country
- Its own vector tile builder and WebGL renderer, with label placement that
  avoids collisions

## Verifiable

- On a fixed sample of 10,000 trips across Brazil, every route `trilha`
  returns has exactly the same cost as OSRM's route on the same data and
  profile.
- Route queries take under 50 ms at the 99th percentile in Chrome on an
  ordinary laptop, measured in the browser.
- The renderer passes a chosen subset of MapLibre's render tests, listed in
  the repo.
- The app works with the network switched off after the first download.

## Scope

About 7 weeks: PBF parsing and graph building; contraction hierarchies;
WebAssembly build and chunked streaming; route queries; vector tiles and
WebGL rendering; OSRM cost grading and browser benchmarks.
