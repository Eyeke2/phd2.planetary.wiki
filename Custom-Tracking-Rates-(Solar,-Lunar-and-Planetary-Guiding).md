## Overview

The Custom Tracking Rates feature allows PHD2 to apply precise RA and Dec tracking rates directly to the mount, enabling accurate guiding on extended solar system objects such as:

* Sun
* Moon
* Planets
* Comets and minor bodies

This feature provides a clearer and more flexible alternative to the built in Comet Tool, while improving tracking accuracy for non stellar targets.

<img width="218" height="385" alt="image" src="https://github.com/user-attachments/assets/703dc94c-b589-4a82-8b71-a3c490e4242d" />

## Why use custom tracking rates

Standard mount tracking modes (sidereal, solar, lunar) are only approximations:

* Solar and lunar motion varies continuously
* Planetary motion is not covered by mount tracking modes
* Built in rates are often not accurate enough for long sessions

Using custom rates allows you to:

* Apply precise ephemeris based tracking (JPL Horizons)
* Reduce drift over time
* Improve stability for long captures and mosaics

## Operating modes

### Apply custom mount track rates

Use this mode when guiding directly on the target with no stars involved.

How it works:

* RA and Dec rates are applied directly to the mount
* PHD2 tracks surface features on the object
* The mount follows the true motion of the target

Use for:

* Solar imaging (full disk or surface detail)
* Lunar imaging (full disk, detail, mosaics)
* Planetary imaging

Benefits:

* Works in daylight
* No dependency on stars
* Highest tracking accuracy

### Comet / Minor Body tracking mode

Use this mode when guiding on stars while tracking a moving object.

How it works:

* PHD2 continues guiding on stars
* Tracking rates shift the mount motion relative to sidereal
* The target stays fixed in the frame
* Stars are naturally elongated

Use for:

* Comet imaging with stellar guiding

## Solar and Lunar imaging advantages

Custom tracking rates provide a significant improvement for any solar or lunar imaging, including:

* Full disk imaging
* High resolution surface detail
* Large mosaics

Built in mount solar and lunar tracking rates are approximate and can introduce small drift over time.

Why it matters:

* Drift accumulates during long captures
* Misalignment becomes visible at high focal lengths
* Mosaic stitching becomes more difficult

With custom tracking rates:

* The mount follows the true motion of the Sun or Moon
* Drift is minimized
* Frame to frame alignment improves

Lunar mosaics:

* Built in lunar rate is often not precise enough
* Custom rates provide significantly better stability and stitching accuracy

Solar mosaics:

* Improved alignment across tiles
* Reduced drift during long sequences

## Key improvements over the Comet Tool

### Clear RA rate handling

The tool uses:

* dRA × cos(Dec)
* d(Dec)/dt

These are exactly the values provided by JPL Horizons.

No conversion is required when copying data from Horizons.

### Direct mount rate control

Unlike the Comet Tool, this feature can:

* Apply rates directly to the mount tracking
* Not just modify guiding corrections

This is essential for solar, lunar, and planetary guiding.

### Better suited for extended objects

The Comet Tool is designed for stellar guiding workflows.

This feature adds:

* A dedicated mode for non stellar guiding
* Improved stability when tracking large objects
* Better integration with solar and lunar guiding

## Using JPL Horizons

Ephemeris data can be obtained from:

https://ssd.jpl.nasa.gov/horizons/

Use the following fields:

* dRA*cosD/dt
* d(DEC)/dt

Units:

* arcseconds per hour

These values can be entered directly into the tool.

## Important notes

* Rates are valid only for the selected target and corresponding UTC time
* For long sessions, update rates periodically
* When guiding on stars, use Comet / Minor Body mode
* Do not use direct mount rate mode when guiding on stars

## Summary

Custom Tracking Rates provide:

* A clearer alternative to the Comet Tool
* Direct compatibility with JPL Horizons
* Improved tracking accuracy for solar, lunar, and planetary imaging
* Better results for long captures and mosaics

## Recommended workflow

Solar / Lunar / Planetary imaging:
* Apply custom mount track rates

Comet imaging (with stars):
* Comet / Minor Body tracking mode