# GPX sample files for testing speed, distance and timestamps

Why does a GPX viewer show a route but no speed? These three GPX 1.1 files use identical coordinates. Only the timing changes. You can test a reader without sharing a real trip.

## Download a sample GPX file

Choose a track below and click **Download raw file** on GitHub. Open it in your preferred reader or the [Online Speedometer GPX Viewer](https://onlinespeedometer.org/gpx-viewer/).

| Sample track | Elapsed time | Distance | Elapsed average speed |
| --- | ---: | ---: | ---: |
| [Steady speed](steady.gpx) | 2 min | 445 m | 13.3 km/h |
| [One slower segment](slower-segment.gpx) | 3 min | 445 m | 8.9 km/h |
| [No timestamps](untimed.gpx) | Unknown | 445 m | Unknown |

The five synthetic points lie on the equator in the Atlantic. An empty stretch of ocean on the map is expected. Do not use these files for navigation.

## Compare two GPS tracks on the same route

Open the steady track first. Choose **Compare GPX** and load the slower track. The lines should overlap. Now compare the timestamps at points two and three.

- Steady track — 111 metres in 30 seconds, about 13.3 km/h.
- Slower track — the same 111 metres in 90 seconds, about 4.4 km/h.

Did the rider stop for a minute? There is no way to tell from these samples. Riding slowly and stopping before moving again could produce identical points. A moving average may differ from the elapsed average in the table.

## Why a GPX file can show distance but no speed

The third track retains every latitude and longitude but omits the time elements. A reader can measure the path. It cannot recover travel time from coordinates alone. Unknown speed and zero speed mean different things.

For your own file, inspect two adjacent track points in a text editor. Look for increasing timestamps. A planned route may never have contained them. Export the recorded activity from your device if you need actual speeds.

## Check the numbers

Using a spherical Earth radius of 6,371 km, the distance along the equator is 6,371 × π × 0.004 / 180 km. Divide by elapsed hours to reproduce the averages. Readers using an ellipsoid or smoothing may differ slightly.

For a new trip, the [online speedometer](https://onlinespeedometer.org/) uses your device’s location readings. Opening a saved track only tells you about that recording.

Maintained by Online Speedometer. All three examples are fictional and free to reuse. Avoid posting home or work coordinates in public issues.
