# Home

Welcome to the PHD2 Planetary Guiding Extension Wiki! This documentation aims to provide users with detailed information on the extension's features, options, and the recommended workflow for solar, lunar, and planetary imaging. Designed to enhance the PHD2 guiding software, this extension is perfect for astrophotographers looking to maintain celestial objects centered in their field of view during long observation sessions.

## Features

* Planetary Tracking Modes: Enhances PHD2 by adding specialized autoguiding capabilities for larger celestial bodies such as the Sun, Moon, and planets.
* Full Planetary Disk Detection Mode: Enables autoguiding based on the full disk or crescent shapes of solar, lunar, and planetary objects, facilitating accurate tracking.
* Surface Features Detection (Optional): Offers advanced guiding precision on solar, lunar, and planetary bodies, particularly beneficial at high focal lengths.

Explore this wiki to get started, understand each feature, and optimize your astrophotography setup.

## Quick Start Guide for Solar Imaging

### Safety First
Before we dive into the quick start guide, it's crucial to emphasize the importance of safety when observing or photographing the Sun. Always use proper solar filters to protect your eyes and equipment. Recommended filters include single or double layers of Thousand Oaks Optical SolarLite Solar Filter Film, Baader Solar Film, or any other reputable brand. Alternatively, use a solar 1.25" filter mounted in front of the guiding camera. Never attempt to observe or photograph the Sun without proper filtration.

### Prerequisites
Mount: Use a German Equatorial Mount (GE mount) capable of guiding in both RA and DEC axes.

Alignment: Perform mount leveling and at least rough polar alignment using a compass, adjusting the mount's altitude to match your current GPS location.

Hardware Profile: Ensure the correct focal length and camera pixel size are set to match your hardware profile in PHD2.

Software Setup: Connect your camera and mount drivers in PHD2. Start looping exposures to find the Sun in the PHD2 field of view.

### Finding and Focusing the Sun
Point Your Scope: Aim your telescope at the Sun, making sure it's safely filtered.

Planetary Tracking: In PHD2, navigate to and enable the Planetary Tracking tool.

Tracking Rate: Verify your mount is tracking at the Solar rate.

Adjust Camera Settings: Modify exposure and gain to achieve a clear, non-overexposed view. Focus until sunspots are visible. For alternative focusing methods, temporarily switch to software like SharpCap, then revert to PHD2 once focused.

Camera Gain: Note that PHD2's camera gain range is normalized (0-100), differing from the physical gain values specified by manufacturers.

Time Lapse: If using short exposures, adjust Time Lapse (ms) so the total cycle (exposure + time lapse) approximates 2-5 seconds, aligning with standard astrophotography guiding frequency.

Adjust Min/Max Radii: Set the Min Radius slightly smaller (5-10 pixels less) and the Max Radius slightly larger (5-10 pixels more) than the actual Sun's radius.

Edge Threshold: Increase to the maximum stable value where the green circle closely matches the Sun's edges. Optionally, enable "Display Internal Edges/Features" to refine this adjustment.

Focus: Utilize the Star Profile Window for fine-tuning. Toggle between 'RADIUS' and 'SHARPNESS' displays to maximize SHARPNESS.

### Calibration and Guiding
PHD2 Calibration: With a stable detection (indicated by a steady green circle around the Sun), proceed to calibrate PHD2. Access advanced settings via the 'Brain' icon, adjust as needed, and initiate calibration with a Shift-click on the "Begin Guiding" button.

Start Autoguiding: Following successful calibration, you're ready to begin autoguiding on the Sun.