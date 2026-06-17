# Hardware & Sensor Setup

What runs at the edge of OccuPi: the radar sensor, the Raspberry Pi that reads it, and the configuration that ties them to a room. The edge code lives in `raspberry/`.

## The sensor

OccuPi uses the **Texas Instruments IWR6843AOPEVM**, a 60 GHz millimetre-wave radar with the antenna on the package. The sensor runs TI people-tracking firmware, so it detects and tracks targets on the chip and reports a target list per frame. The Pi reads the number of tracked targets from that list. Clustering happens on the sensor, which keeps the Pi's job small: configure, parse, count, send.

A room can run a second sensor to widen coverage or improve accuracy. Each sensor carries its own `sensorId`.

## Wiring and serial ports

The board exposes two serial ports over USB:

| Port | Default baud | Purpose |
| :--- | :--- | :--- |
| Config (`SERIAL_CFG_PORT`) | 115200 | Sends the chirp configuration to the sensor |
| Data (`SERIAL_DATA_PORT`) | 921600 | Streams the binary measurement frames |

The defaults in `config.py` are macOS-style device names. On the Raspberry Pi set them to the Pi's devices through environment variables, for example `/dev/ttyUSB0` and `/dev/ttyACM0`.

## Chirp configuration

The radar profile lives in `raspberry/chirp_configs/AOP_6m_default.cfg`, a 6 metre range setup for the antenna-on-package board. At startup the Pi sends this file to the sensor line by line over the config port and waits for each line's `Done` or `Error` acknowledgement (`send_config` in `sensor/receiver.py`). The chirp config also holds the boundary boxes that bound the detection zone, which is where room geometry gets encoded.

## Frame format

The data port streams a binary Type-Length-Value (TLV) protocol. Each frame starts with a magic word, followed by a header and a set of TLV blocks:

| TLV | Id | Contents |
| :--- | :--- | :--- |
| Target list | 1010 | Tracked targets (112 bytes each) |
| Point cloud | 1020 | Detected points |
| Target index | 1011 | Point-to-target association |
| Target height | 1012 | Per-target height |

`read_frame` parses a frame and returns the frame number and the count of tracked targets. That count becomes the occupancy.

## The Pi software

```mermaid
flowchart LR
    cfg["AOP_6m_default.cfg"] -->|"send_config"| radar["Sensor"]
    radar -->|"TLV frames (data port)"| read["read_frame"]
    read -->|"frame dict"| Q[("bounded queue")]
    Q --> proc["map_to_occupancy"]
    proc -->|"SensorData JSON"| stomp["STOMP sender → /ws"]
```

| File | Role |
| :--- | :--- |
| `main.py` | Orchestrates: opens ports, starts the sender and metrics threads, runs the read loop |
| `sensor/receiver.py` | `open_ports`, `send_config`, `read_frame` |
| `sensor/metrics.py` | Throughput, queue depth, and latency tracking |
| `sender/processor.py` | `map_to_occupancy` builds the `SensorData` payload |
| `mock_data.py` | Generates frames for development without a sensor |

The threading and backpressure model is on the [Concurrency](Concurrency) page. The payload it sends is on the [API Reference](API-Reference#sensordata).

## Configuration reference

All of `config.py` reads from environment variables, so nothing is hard-coded to one room or host.

| Variable | Default | Meaning |
| :--- | :--- | :--- |
| `ROOM_ID` | `room-01` | Room this sensor reports for |
| `SENSOR_ID` | `sensor-01` | This sensor's id |
| `SERIAL_CFG_PORT` | (device-specific) | Config serial port |
| `SERIAL_DATA_PORT` | (device-specific) | Data serial port |
| `BACKEND_HOST` | `localhost` | Backend host |
| `BACKEND_PORT` | `8080` | Backend port |
| `BACKEND_WS_PATH` | `/ws` | WebSocket path |
| `STOMP_DESTINATION` | `/app/data` | STOMP destination for occupancy |
| `QUEUE_MAX_SIZE` | `100` | Frames buffered before the oldest is dropped |
| `WS_RECONNECT_DELAY` | `5` | Seconds between reconnect attempts |
| `WS_MAX_RETRIES` | `0` | `0` means retry forever |

## Running on the Pi

```bash
cd raspberry
pip install -r requirements.txt      # pyserial, stomp.py, psutil
# set USE_MOCK = False in main.py for the real sensor
python main.py
```

The dependencies are intentionally small. There is no clustering library on the Pi, because the sensor firmware does the detection.

## Physical placement

Calibrating a real room is tracked work (see [Roadmap & Known Issues](Roadmap-and-Known-Issues), issue #108). The variables that matter:

- **Mounting height and downtilt.** The radar's field of view has to cover the floor area without aiming into walls.
- **Boundary boxes.** Set in the chirp config so the sensor only counts targets inside the room.
- **One or two sensors.** A second sensor covers blind spots in larger or L-shaped rooms.
