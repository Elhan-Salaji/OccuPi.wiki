# Hardware & Sensor Setup

What runs at the edge of OccuPi: the radar sensor, the Raspberry Pi that reads it, and the configuration that ties them to a room. The edge code lives in `raspberry/` and holds only what runs on real hardware. Simulated senders live in `docker/local/mock/`.

## The sensor

OccuPi uses the **Texas Instruments IWR6843AOPEVM**, a 60 GHz millimetre-wave radar with the antenna on the package, flashed with the **Overhead 3D People Tracking** firmware. The sensor detects and tracks targets on the chip and reports a target list per frame. The Pi reads the number of tracked targets from that list. Clustering happens on the sensor, which keeps the Pi's job small: configure, parse, count, send.

One Pi drives one radar and feeds one room. A second room needs a second Pi with its own `.env`.

## Mounting: overhead, not on the wall

The sensor started on the wall with the standard 3D People Tracking firmware and a small downtilt. In the visualizer it tracked people walking **towards or away from it** with good precision, and lost them the moment they walked **sideways** at a constant distance: the track circle stayed almost still.

Two things caused that. Doppler measures radial velocity only, so lateral movement lands in the zero-Doppler bin and looks static. On top of that, a conservative `maxAcceleration 0.1` left the Kalman filter almost no lateral velocity change, so the track coasted. Retuning the wall setup (`maxAcceleration` from 0.1 to 0.4, CFAR thresholds) helped a little and did not touch the underlying problem.

The team moved the sensor to the ceiling with the Overhead firmware. Looking straight down, people are well-separable blobs, and no radial axis stands out along which lateral movement would disappear, so every walking direction counts the same. `fineMotionCfg` plus static retention also hold seated people, which is what an occupancy count needs. This page is the full write-up; the repo no longer carries a separate copy (#341).

## Wiring and serial ports

The board exposes its two UARTs through an onboard Silicon Labs CP2105 USB bridge:

| Interface | Port | Default baud | Purpose |
| :--- | :--- | :--- | :--- |
| `if00` | `SERIAL_CFG_PORT` | 115200 | Sends the chirp configuration to the sensor |
| `if01` | `SERIAL_DATA_PORT` | 921600 | Streams the binary measurement frames |

USB enumeration order is not stable across reboots, so the compose file maps the stable `by-id` paths and `RADAR_SERIAL` picks the unit. Find it with:

```bash
ls -l /dev/serial/by-id/
# usb-Silicon_Labs_CP2105_Dual_USB_to_UART_Bridge_Controller_<THIS>-if00-port0
```

The `dialout` group inside the container must match the group owning the device on the host. Check `ls -l /dev/ttyUSB0` and `getent group dialout`, and put the numeric GID into `group_add` when they differ. No detections at all usually means the config and data ports are swapped.

## Chirp configuration

The active profile is `raspberry/chirp_configs/aop_overhead_3m_radial.cfg`, referenced by `CONFIG_FILE` in `sensor/receiver.py`. Three more profiles sit next to it, including a static-retention variant. At startup the Pi sends the file to the sensor line by line over the config port and waits for each line's `Done` or `Error` acknowledgement (`send_config`). The file also carries the mounting height and tilt, which `receiver.py` reads to rotate the point cloud into the room frame, and the boundary boxes that bound the detection zone.

The config file itself is the reference: [`aop_overhead_3m_radial.cfg`](https://github.com/Elhan-Salaji/OccuPi/blob/develop/raspberry/chirp_configs/aop_overhead_3m_radial.cfg) groups its commands under commented section headers (SDK parameters, detection layer, tracker layer), each pointing at the matching TI tuning guide. The TI mmWave SDK User's Guide linked under [Resources](Resources) documents each command in full.

## Frame format

The data port streams a binary Type-Length-Value (TLV) protocol. Each frame starts with an 8-byte magic word, followed by a 32-byte header and a set of TLV blocks:

| TLV | Id | Contents |
| :--- | :--- | :--- |
| Target list | 1010 | Tracked targets (112 bytes each) |
| Target index | 1011 | Point-to-target association |
| Target height | 1012 | Per-target height |
| Point cloud | 1020 | Detected points |

`read_frame` parses a frame and returns the frame number, the count of tracked targets, the point cloud, and the targets. That count becomes the occupancy. The parser bounds what it accepts (at most 16 TLVs, 16 KB per TLV) and resyncs on the magic word when a frame looks corrupted, so a garbled read costs one frame instead of desyncing the stream. For the exact byte layout, read [`read_frame` in `sensor/receiver.py`](https://github.com/Elhan-Salaji/OccuPi/blob/develop/raspberry/sensor/receiver.py) against the TLV table above.

## The Pi software

```mermaid
flowchart LR
    cfg["aop_overhead_3m_radial.cfg"] -->|"send_config"| radar["Sensor"]
    radar -->|"TLV frames (data port)"| read["read_frame"]
    read -->|"frame dict"| Q[("bounded queue")]
    Q --> proc["map_to_occupancy"]
    proc -->|"SensorData JSON"| stomp["STOMP sender to /ws"]
```

| File | Role |
| :--- | :--- |
| `main.py` | Validates the identity, opens the ports, starts the sender and metrics threads, runs the read loop |
| `config.py` | Environment configuration plus `validate()` |
| `sensor/receiver.py` | `open_ports`, `send_config`, `read_frame` |
| `sensor/metrics.py` | Throughput, queue depth, and latency tracking |
| `sender/processor.py` | `map_to_occupancy` builds the `SensorData` payload |
| `visualizer/visualizer.py` | Optional live view of the point cloud and tracked targets |

The threading and backpressure model is on the [Concurrency](Concurrency) page. The payload it sends is on the [API Reference](API-Reference#sensordata).

## Running on the Pi

The sender ships as one container:

```bash
cd raspberry/docker
cp .env.example .env      # fill in every value
docker compose up -d --build
docker compose logs -f    # expect: Frame N: Detected X people
```

Without a complete `.env` the container refuses to start. Both compose (`${VAR:?}`) and `config.validate()` fail fast rather than feeding a phantom room.

| Variable | Meaning |
| :--- | :--- |
| `ROOM_ID` | The room this Pi feeds. It is a claim the backend's registry resolves, so it must match a room in the admin panel. A typo no longer disappears: the device shows up as unresolved in the panel and can be assigned there. |
| `SENSOR_ID` | Stable device name (for example `pi-bibliothek`). The admin panel addresses the Pi by it, and its metrics history is keyed on it, so renaming splits the history. |
| `RADAR_SERIAL` | Serial of the radar's CP2105 USB bridge |
| `BACKEND_HOST` / `BACKEND_PORT` / `BACKEND_TLS` | Backend endpoint. Production goes through Nginx: the host, port 443, TLS on. |
| `BACKEND_TLS_CA` | Optional CA bundle for a certificate that is not from Let's Encrypt |

Data flows the moment the container starts. There is no assignment step, and an admin assignment in the panel wins until the Pi reports a new `ROOM_ID` from its `.env`.

To run the sender outside Docker:

```bash
cd raspberry
pip install -r requirements.txt      # pyserial, stomp.py, psutil
ROOM_ID=137 SENSOR_ID=pi-137 python main.py
```

The dependencies stay small on purpose. There is no clustering library on the Pi, because the sensor firmware does the detection.

## Visualizer

`USE_VISUALIZER=true` opens a live matplotlib view of the point cloud and the tracked targets, which helps when tuning a room from a desk and does nothing in a headless container. It needs a display and the `matplotlib` and `numpy` extras. Redraws are throttled (`VISUALIZER_MAX_FPS`, default 10) because a full render can take longer than one sensor frame, and rendering every frame backs the serial buffer up until the parser desyncs.

## Physical placement

Calibrating a real room is tracked work (#108). The variables that matter:

- **Mounting height and tilt.** They live in the chirp config, and `receiver.py` uses them to rotate the point cloud into the room frame.
- **Boundary boxes.** Set in the chirp config so the sensor only counts targets inside the room. `config.py` keeps the visualizer's floor map symmetric around the sensor (-4 to +4 metres on both axes), which matches a ceiling mount in the room centre.
- **Coverage.** The active profile is a 3 metre overhead configuration. A large or L-shaped room needs a second sensor, which means a second Pi.
