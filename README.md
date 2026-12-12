# iOS — Remote worker clock-in

A small iOS project (Swift) for this. Clocks a remote worker in with a live face check.

The worker captures from their laptop; liveness plus a match decides whether the punch counts.

Biometrics are handled by the FaceOnLive engine; this repo is mostly glue around it.

## Build and run

1. Make a new iOS app in Xcode and copy the Swift files in.
2. Add `facerecognitionsdk.framework` to the target as Embed & Sign.
3. Fill in the license in `Check.swift` and run on an iPhone.

## Files

- `Check.swift`

## A few caveats

The engine calls are slow enough that they should never run on the main queue.

## Going further

A fuller orchestrated version (doc scan, match, liveness) is at https://github.com/faceonlive/idv-agent.

Rough edges are mine; let me know and I'll patch them.
