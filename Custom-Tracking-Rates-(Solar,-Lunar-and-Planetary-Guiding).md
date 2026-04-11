## Overview

The Custom Tracking Rates feature allows PHD2 to apply precise RA and Dec tracking rates directly to the mount, enabling accurate guiding on extended solar system objects such as:

* Sun
* Moon
* Planets
* Comets and minor bodies

This feature provides a clearer and more flexible alternative to the built in Comet Tool, while improving tracking accuracy for non stellar targets.

<img width="436" height="769" alt="image" src="https://github.com/user-attachments/assets/703dc94c-b589-4a82-8b71-a3c490e4242d" />

Standard mount tracking modes (sidereal, solar, lunar) are only approximations. Solar and lunar motion varies continuously, planetary motion is not covered, and built in rates are often not accurate enough for long sessions.

Using custom rates allows you to:

* Apply precise ephemeris based tracking (JPL Horizons)
* Reduce drift over time
* Improve stability for long captures and mosaics

## Operating modes

### Apply custom mount track rates

Use this mode when guiding directly on the target with no stars involved.

* RA and Dec rates are applied directly to the mount
* PHD2 tracks surface features on the object
* The mount follows the true motion of the target

Recommended for:

* Solar imaging (full disk and surface detail)
* Lunar imaging (full disk, high resolution, mosaics)
* Planetary imaging

### Comet / Minor Body tracking mode

Use this mode when guiding on stars while tracking a moving object.

* PHD2 continues guiding on stars
* Tracking rates shift the mount motion relative to sidereal
* The target stays fixed in the frame
* Stars are naturally elongated

Recommended for:

* Comet imaging with stellar guiding

## Solar and Lunar imaging

Custom tracking rates provide a significant improvement for lunar imaging, where the required corrections are relatively large. Solar imaging can also benefit, typically with a more moderate improvement in guiding performance. Use cases:

* Full disk imaging
* High resolution surface detail
* Large mosaics

Built in mount solar and lunar tracking rates are approximate and can introduce small drift that accumulates over time. This becomes noticeable during long captures, at high focal lengths, and when building mosaics.

Using custom tracking rates:

* The mount follows the true motion of the Sun or Moon
* Drift is minimized over time
* Frame to frame alignment improves
* Reduced drift during long sequences and fewer guiding corrections

For mosaics in particular:

* Built in lunar and solar rates are often not precise enough
* Custom rates improve positional stability and alignment across tiles
* Results in cleaner and more consistent stitching

## Comparison with Comet Tool

This feature partially overlaps with the Comet Tool but provides a clearer and more flexible workflow.

* Uses dRA × cos(Dec) and d(Dec)/dt values directly, matching JPL Horizons output
* No conversion is required when copying data from Horizons
* Can apply rates directly to mount tracking (currently limited to ASCOM mounts)
* Adds a dedicated mode for non stellar guiding (Sun, Moon, planets)

The Comet Tool remains useful for stellar guiding workflows, while this feature extends support to direct guiding on extended objects.

## Using JPL Horizons and notes

Ephemeris data can be obtained from:
https://ssd.jpl.nasa.gov/horizons/

Use:

* dRA*cosD/dt
* d(DEC)/dt

These values can be entered directly into the tool.

Keep in mind:

* Rates are valid only for the selected target and corresponding UTC time
* For long sessions, update rates periodically
* When guiding on stars, use Comet / Minor Body mode
* Do not use direct mount rate mode when guiding on stars
* Support for custom tracking rates depends on the mount ASCOM driver

## IMPORTANT NOTE:
_**Some mounts and ASCOM drivers may not follow the same RA rate sign convention. If applying a custom RA rate results in unexpected or excessive drift, try reversing the sign of the RA value. This behavior is mount dependent. High end mounts typically implement the ASCOM convention correctly, so no sign inversion is required for RA. Note that this applies only to the RA rate. The DEC rate sign should not be reversed.**_

## Summary

Custom Tracking Rates provide:

* A clearer alternative to the Comet Tool
* Direct compatibility with JPL Horizons
* Significantly improved lunar guiding, especially for mosaics
* Additional benefits for solar and planetary imaging
* Better stability and reduced drift during long captures

## Recommended workflow

Solar / Lunar / Planetary imaging:
* Apply custom mount track rates

Comet imaging (with stars):
* Use Comet / Minor Body tracking mode