# Smart Buzz Wire – Project Documentation

Internet of Things · Team: Andi, Arian, Fabian, Nika

The Smart Buzz Wire is the classic buzz wire game, extended with IoT. An ESP32-C3 runs the game, a webcam tracks the handle and a web app shows every run live, stores it and ranks the players. All parts communicate via MQTT.

## 1. Vision

At the start of the project (October 2026) we described our idea in the handout (`docs/SmartBuzzWireHandout.pdf`):

- The score of every run is sent to a web application and shown on a leaderboard.
- Players log in with an RFID card, so every score belongs to a player.
- An LED strip on the game shows where the fastest run was, so the player can race against it.
- A camera tracks a bright ball on the handle. The live position is shown in the web app on a virtual track and compared with the fastest run.
- ESP, camera and web app exchange their data via MQTT.

Planned components: ESP32, LED strip, buzzer, RFID reader and tags, webcam, laptop or Raspberry Pi, MQTT broker.

## 2. First sketches

**System sketch (October 2026)** – `docs/buzz-wire_datacommunication.drawio`. The game side with ESP32, LED strip, buzzer, wire, start/finish contact, RFID, button and tracking LED, the webcam on a laptop or Raspberry Pi, and broker, Python script and web page on a laptop.

![First system sketch](images/buzz-wire_datacommunication.png)

**Wiring sketch (November 2026)** – `docs/Verkabelung.drawio`. The metal loop on the handle is GND, the course wire and the start and stop contacts are GPIO inputs. This principle stayed until the end.

![Wiring sketch](images/Verkabelung.png)

**MQTT topics** – on the whiteboard we agreed on three topics: game data, position and RFID.

## 3. Development

| Date | Step |
|---|---|
| Oct. 2026 | Repository, handout, system sketch, first camera tracker (blue marker), first ESP code |
| Nov. 2026 | Wiring diagram, hardware build, web app (database, players, scoreboard, track, MQTT) |
| 23.11.2026 | All parts merged into one version, firmware ported to ESP-IDF 6.1 and ESP32-C3 |
| 24.11.2026 | First full hardware test, fixes, points, calibration, collision points |
| 05.12.2026 | Final data flow diagram |
| 07.12.2026 | Presentation and live demo |

Changes compared to the vision:

| Vision | Final result |
|---|---|
| LED strip shows the fastest run | Removed, the best run is replayed in the web app instead |
| Camera tracks a bright ball | Camera tracks the red tip of the handle |
| ESP32 | ESP32-C3 SuperMini |
| One button | Red button = new player, blue button = calibration |
| Score = time | Points from time and errors |
| Virtual track | Track is recorded with the camera (calibration run) |

During the integration the single parts did not work together at first: different topics, the camera sent `null` without a marker, all runs were stored for the first player, the firmware used the pins of the classic ESP32, and the camera detected skin as red. These problems were fixed during the hardware test on 24.11.2026.

## 4. Final system

### Photos

Game board with course wire and start/stop contacts, perfboard with ESP32-C3, RC522 reader and buttons, laptop with web app and camera window:

![Setup](images/photo_setup_overview.jpg)

Scanning the RFID card:

![RFID scan](images/photo_rfid_scan.jpg)

Live view during a run and replay with the collision points (red marks):

![Live view](images/photo_live_view.jpg)

![Replay](images/photo_replay_collisions.jpg)

### Data flow

![Data flow](images/buzz-wire_dataflow.png)

| Part | Folder | Technology |
|---|---|---|
| Game firmware | `smart-buzz-wire/` | ESP32-C3 SuperMini, ESP-IDF 6.1, C |
| Camera tracker | `camera-tracker/` | Python, OpenCV, paho-mqtt |
| Web app | `Hotwire.Web/` | .NET 10, Blazor Server, EF Core + SQLite, MQTTnet |
| Test tool | `tools/fake_esp.py` | Python, simulates a run without hardware |

### Game flow

1. Red button: new player, the ESP waits for a card.
2. Scan the card: the card number is sent on the RFID topic.
3. Touch the start contact: errors = 0, the web app creates a new run.
4. Touch the wire: errors + 1, the web app stores the camera position of the touch.
5. Touch the stop contact: the web app saves the duration. The same player can start again.

Firmware state machine (main loop every 10 ms, 300 ms lock against double counting):

```
NO_PLAYER --red button--> SCAN --card--> READY --start--> RUNNING --stop--> READY
blue button --> CAL_WAIT --start--> CAL_RUN --stop--> back
```

### MQTT

Broker `broker.emqx.io:1883`, topic prefix `hotwire/iot-buzz-wire/test/`.

| Topic | From | Payload |
|---|---|---|
| `game` | ESP | `{"deviceId":"buzzwire-esp32c3","eventType":0}` |
| `rfid` | ESP | `{"deviceId":"buzzwire-esp32c3","number":"996C075A"}` |
| `position` | Camera | `{"deviceId":"camera","x":412,"y":233,"width":640,"height":480}` |

eventType: 0 = start, 1 = stop, 2 = collision, 3 = new player, 5 = calibration.

### Wiring

| Component | ESP32-C3 pin |
|---|---|
| Course wire / start / stop | GPIO 10 / 21 / 20 (pull-up, loop = GND) |
| Blue / red button | GPIO 1 / 2 (pull-down, modules on 3.3 V) |
| Buzzer (PWM) | GPIO 0 |
| RC522 SCK / MISO / MOSI / SS | GPIO 4 / 5 / 6 / 7 |

### Camera tracking

Each frame is converted to HSV and only strong red is kept (hue 0–7 and 170–180, saturation ≥ 140), so skin is ignored. The largest red area gives x/y. Jumps of more than 60 px are ignored. The web app smooths the path again (median and moving average).

### Web app

Home shows the live run (player, errors, time, points, camera status). Scoreboard ranks all runs by points. Track shows the calibrated track and replays the last or best run with the collision points. Players assigns names to RFID cards.

![Web app home](images/web_home.png)

![Scoreboard](images/web_scoreboard.png)

### Scoring and calibration

```
points = 1000 - 10 x seconds - 10 x errors   (minimum 0)
```

For the calibration the blue button is pressed and the track is followed slowly from start to stop. The web app saves the camera path as the new track.

## 5. Team

| Member | Tasks | Effort (estimated) |
|---|---|---|
| Fabian | Complete hardware (board, wire, contacts, handle, perfboard, soldering), help with the ESP code | ~40 h |
| Nika | Camera tracking, wiring diagram, repository setup | ~30 h |
| Arian | Web app, handout | ~50 h |
| Andi | Integration of all parts, testing, ESP firmware, small hardware parts, documentation | ~50 h |

All tests with the complete system were done together by the whole team.

## 6. Presentation

We did not use a PowerPoint. At the presentation we only showed the data flow diagram (`docs/buzz-wire_dataflow.drawio`) and explained the system with it. After that we did a live demo in front of the audience: new player, card scan, run with collisions, live view, scoreboard and replay.

## 7. How to run

Firmware (enter the WiFi data in `smart-buzz-wire/main/include/config.h` first):

```
cd smart-buzz-wire
idf.py set-target esp32c3
idf.py -p COMx build flash monitor
```

Camera tracker:

```
pip install opencv-python numpy paho-mqtt
python camera-tracker/camera_tracker.py [camera number]
```

Web app (then open http://localhost:5175):

```
dotnet run --project Hotwire.Web/Hotwire.Web.Web
```

Without hardware: `python tools/fake_esp.py <card> <errors>`. The hardware test checklist is in `docs/TestPlan.md`.

## 8. Limitations

- The run time is measured in the web app (arrival time of the messages).
- The public broker is open to everyone. For real use an own broker with login and TLS is needed.
- After a restart of the web app the card has to be scanned again.
