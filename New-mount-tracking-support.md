# Custom Tracking Rates (Solar, Lunar and Planetary Guiding)

## Overview

The Custom Tracking Rates feature allows PHD2 to apply precise RA and Dec tracking rates directly to the mount, enabling accurate guiding on extended solar system objects such as:

* Sun
* Moon
* Planets
* Comets and minor bodies

This feature provides a clearer and more flexible alternative to the built in Comet Tool, while improving tracking accuracy for non stellar targets.

Standard mount tracking modes (sidereal, solar, lunar) are only approximations. Solar and lunar motion varies continuously, planetary motion is not covered, and built in rates are often not accurate enough for long sessions. Using custom rates allows precise ephemeris based tracking (JPL Horizons), reduces drift, and improves stability over time.

## Operating modes

### Direct mount tracking (custom rates)

Use this mode when guiding directly on the target with no stars involved.

* RA and Dec rates are applied directly to the mount
* PHD2 tracks surface features on the object
* The mount follows the true motion of the target

This is the recommended mode for:

* Solar imaging (full disk and surface detail)
* Lunar imaging (full disk, high resolution, mosaics)
* Planetary imaging

This mode provides the highest tracking accuracy and works in daylight without relying on stars.

### Comet / Minor Body tracking mode

Use this mode when guiding on stars while tracking a moving object.

* PHD2 continues guiding on stars
* Tracking rates shift the mount motion relative to sidereal
* The target remains fixed in the frame
* Stars are naturally elongated

This mode is intended for comet and minor body imaging with stellar guiding.

## Solar and Lunar imaging

Custom tracking rates provide a significant improvement for any solar or lunar imaging, including:

* Full disk imaging
* High resolution surface detail
* Large mosaics

Built in mount solar and lunar tracking rates are approximate and introduce small drift that accumulates over time. This becomes noticeable during long captures, at high focal lengths, and when building mosaics.

Using custom tracking rates:

* The mount follows the true motion of the Sun or Moon
* Drift is minimized over time
* Frame to frame alignment improves

For lunar mosaics in particular, built in lunar tracking is often not precise enough. Custom rates greatly improve positional stability and result in cleaner, more consistent stitching.

Solar imaging also benefits from improved alignment and reduced drift during longer sequences.

## Comparison with Comet Tool

This feature partially overlaps with the Comet Tool but provides a clearer and more flexible workflow.

Key differences:

* Uses dRA × cos(Dec) and d(Dec)/dt values directly, matching JPL Horizons output
* No conversion is required when copying data from Horizons
* Can apply rates directly to mount tracking, not only guiding corrections
* Includes a dedicated mode for non stellar guiding (Sun, Moon, planets)

The Comet Tool remains useful for stellar guiding workflows, while this feature extends support to direct guiding on extended objects.

## Using JPL Horizons

Ephemeris data can be obtained from:

https://ssd.jpl.nasa.gov/horizons/

Use the following fields:

* dRA*cosD/dt
* d(DEC)/dt

Units:

* arcseconds per hour

These values can be entered directly into the tool without conversion.

Rates are valid only for the selected target and the corresponding UTC time of the ephemeris entry. For longer sessions, updating rates periodically is recommended.

## Notes

* Direct mount tracking mode is intended for guiding on the Sun, Moon, or planets
* Comet / Minor Body mode should be used when guiding on stars
* Support for custom tracking rates depends on the mount ASCOM driver

## Summary

Custom Tracking Rates provide:

* A clearer and more intuitive alternative to the Comet Tool
* Direct compatibility with JPL Horizons
* Significantly improved lunar guiding, especially for large mosaics
* Additional benefits for solar and planetary imaging
* Better stability and reduced drift during long captures

## Recommended workflow

Solar / Lunar / Planetary imaging:
* Apply custom mount tracking rates

Comet imaging (with stars):
* Use Comet / Minor Body tracking mode