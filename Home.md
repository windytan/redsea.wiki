**redsea** is an FM-RDS* decoder for Linux / macOS that outputs newline-delimited JSON (ndjson).

The idea of redsea is to be something of a logger or a converter. The main problem we are solving is this: how to take data meant for real-time display and meaningfully print it as self-sufficient log entries instead?

This wiki contains information that goes past the readme.

It's highly recommended to read through this wiki to understand how redsea works.

## Essentials
* [Installation](Installation)
* [Command line options](Command-line-options)
* [Input formats](Input-formats)

## Advanced guides
* [Supported RDS features](Supported-RDS-features) (and JSON format description)
* [Use cases](Use-cases)
* [Building on a low-end system](Building-on-a-low‐end-system)

## Redsea internals

* [Design choices](Design-choices)
* [Benchmark results](Benchmark-results)
* [RDS clock recovery from pilot tone?](RDS-clock-recovery-from-pilot-tone%3F)
* [Time and timestamps](Time-and-timestamps)
* [Some RadioText research](Some-RadioText-research)
* [Error detection and correction](Error-detection-and-correction)
* [Signal metrics](Signal-metrics)
* [WAV versus PCM, what's the difference?](WAV-versus-PCM,-what's-the-difference%3F)

*) RDS is what enables your car radio to display the station name and the song playing.