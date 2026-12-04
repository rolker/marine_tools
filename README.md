# marine_tools

ROS 2 sensor bridges and data tools for marine survey platforms.

## Packages

| Package | What it does |
|---------|--------------|
| [`bag_analysis`](bag_analysis/README.md) | Post-deployment bag analysis: extract a rosbag2 to SQLite, then render a report; also `bag_to_xtf` for recorded sidescan. |
| [`kongsberg_em_bridge`](kongsberg_em_bridge/README.md) | Decode a Kongsberg `.all` UDP stream from an M3 multibeam and publish `marine_acoustic_msgs/SonarDetections`. |
| `marine_tools` | Marine data tools: the `marine_sonar_to_pointcloud` node. |
| `sound_speed_bridge` | Serial-to-ROS bridge for real-time sound-speed sensors, with optional UDP fan-out. |
| `zda_serial_bridge` | Emit NMEA `$ZDA` sentences to a serial port from an SBG `SbgUtcTime` topic. |

## Moved out

`garmin_sidescan`, the Garmin GCV sidescan driver, moved to its own
repository: https://github.com/rolker/garmin_sidescan. Its history came
with it.
