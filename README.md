# Smart Post-Accident System (PAS)

Post-crash response for vehicles: detect the crash, assess the people inside, stop the car, record the event, diagnose the damage, and call for help. Built as a working 1:20 scale prototype spread over six devices, with the crash decision made on a Raspberry Pi Pico and everything else coordinated by a Raspberry Pi 5.

My role: I contributed across the full system as part of the project team.

Graduation project, BSc Computers & Control Engineering, Suez Canal University, 2025. Graded A.

## The problem

- Road crashes kill about **1.35 million** people a year, and nearly half of those deaths are tied to a delayed emergency response.
- In Egypt, an ambulance takes **10 to 20 minutes** to arrive.
- Modern pre-crash safety systems fail in about **30%** of cases, and after the impact they do nothing.
- An unconscious or badly injured occupant cannot call 119.
- Fuel leaks and electrical faults go unnoticed after a crash.
- With no crash data recorded, insurance and legal claims stall.

Most work in this space stops at "did a crash happen". PAS covers the chain that follows: detection, occupant state, secondary collision prevention, evidence, vehicle diagnostics and the emergency call.

## What it does, end to end

1. **Detect.** The Pico reads the IMU, magnetometer, impact sensor and piezo sensor and runs an SVM over the last 50 ms of motion. On a crash it pulls a normally closed 5 V bus low, which signals every subsystem at the same instant.
2. **Assess the occupants.** An outside camera is already recording; a YOLO model on the cabin view classifies the occupants as conscious, unconscious or fire, and a voice assistant asks a conscious driver the questions that matter.
3. **Prevent escalation.** The motor controller cuts drive to all four wheels.
4. **Record.** The event data recorder freezes its pre-crash buffer, adds the post-crash window, and writes a timestamped CSV. The outside camera writes a timestamped video clip of the seconds around the impact.
5. **Diagnose.** An OBD-II reader pulls the trouble codes, and two fault models flag problems that have no code yet.
6. **Call for help.** The alert goes out over MQTT to the cloud, falls back to SMS or a voice call, and broadcasts to nearby vehicles if there is no network at all.

## Hardware

| Role | Parts |
| --- | --- |
| Crash sensing | MPU-6050 IMU, GY-273 HMC5883L magnetometer, digital impact sensor, analog ceramic piezo vibration sensor, motor encoder |
| Front-end controller | Raspberry Pi Pico, MicroPython, Thonny |
| Central computer | Raspberry Pi 5 |
| Drive and braking | Two ESP32 boards, two L298N dual-channel drivers, four 25GA370 DC gear motors at 200 RPM (one with encoder) |
| Positioning and link | SIM808 module (GSM, GPRS, GPS), a second ESP32 for ESP-NOW |
| Vision | OV5647 5 MP camera with a 200 degree fisheye lens on CSI |
| Vehicle diagnostics | OBD-II Bluetooth reader on the car's diagnostic port |
| Test platform | 1:20 3D-printed chassis, eSUN PLA+, four printed parts screwed together |

The Pico was picked over an ESP32, an Arduino and an STM32F401 for real-time behaviour and analog input, and the Raspberry Pi 5 over a Pi 4 and a Jetson Nano for cost against capability, with USB 3.0, PCIe and CSI in reach.

## Crash detection

An SVM was chosen over a CNN/RNN, a random forest and hand-written thresholds. On a microcontroller, deep learning does not fit, fixed thresholds are brittle, and the SVM lands in the middle with good accuracy for its memory cost. The kernel is RBF.

**Features.** Acceleration on three axes and its magnitude; the change in acceleration on each axis over a 50 ms window; angular velocity on three axes and its magnitude; compass heading from the magnetometer; the binary impact flag; piezo voltage as a proxy for vibration intensity. The magnetometer is there to correct the yaw drift the IMU accumulates on its own.

**Results on a held-out set of 300 samples:**

| Class | Precision | Recall | F1 | Support |
| --- | --- | --- | --- | --- |
| No crash | 0.973 | 0.894 | 0.932 | 160 |
| Crash | 0.889 | 0.971 | 0.928 | 140 |
| **Accuracy** | | | **0.930** | 300 |
| Macro average | 0.931 | 0.933 | 0.930 | 300 |
| Weighted average | 0.934 | 0.930 | 0.930 | 300 |

Recall on the crash class is 0.971, which is the number that matters here: the model misses about three crashes in a hundred, and when it says crash it is right about nine times in ten.

**Running it on the Pico.** MicroPython has no ML library, so the trained model is not loaded as a model. Its parameters are exported instead (support vectors, dual coefficients, intercepts, gamma, class labels, one-vs-one pairs) and the decision function is reimplemented by hand on the microcontroller. The number of support vectors was held to roughly 150 by adjusting C, so the whole thing fits in the Pico's memory.

## Occupant evaluation

**Vision.** YOLOv11 was chosen after training all three versions on the same data:

| Model | Conscious | Unconscious | Fire |
| --- | --- | --- | --- |
| YOLOv5 | ~93% | ~90% | ~86% |
| YOLOv8 | ~93% | ~94% | ~85% |
| YOLOv11 | 95.8% | 96.5% | 88.7% |

The dataset is 1,181 cabin images annotated with instance segmentation for conscious and unconscious occupants, plus 3,584 fire images from Roboflow. The model runs the moment a crash is detected and decides which emergency flow follows.

**Voice.** If the occupant is conscious, a local pipeline asks what happened and what hurts. Whisper Tiny handles speech to text in Arabic and English, Phi-3-mini through Ollama handles the conversation and knows the crash context, and Piper speaks the reply. All three run offline inside one C++ application, with a five second answer window per question, so nothing depends on a network that may not be there.

## Automatic emergency braking

The second ESP32 watches the accident bus. When the bus goes low it cuts the motors immediately, which is what keeps a car that has already been hit from rolling into a second collision. The same board takes Bluetooth commands from a phone app for normal driving, so the scaled car can be driven and then braked by the safety path.

## Event data recorder

The EDR is the black box: what the vehicle was doing before, during and after the impact, in a form that survives the crash and means something to an insurer or a court.

The design follows the standards that make EDR data admissible. The EU made EDRs mandatory for new car and van types from July 2024 under Regulation (EU) 2019/2144, and China has required them since January 2022 under GB 39732-2020. The field list follows GB/T 32960's split between Class A data every EDR must hold and Class B data recorded when the sensors exist.

- **Class A:** longitudinal delta-V, maximum longitudinal delta-V and time to it, vehicle speed, throttle position from the ADC, brake status, ignition cycles at the crash and at download, frontal airbag deployment time, event count, time between events, file completion flag.
- **Class B:** pre-crash longitudinal and lateral acceleration, lateral delta-V and its maximum, resultant delta-V squared, yaw rate, AEB status, full timestamp.

The Pico streams sensor JSON to the Pi 5 over UART. The Pi 5 keeps a 10 second ring buffer, locks it the moment the accident flag goes low, collects 150 ms of post-crash data, computes the derived metrics, fuses in GPS position and speed, and writes a timestamped CSV.

## Diagnostics

After a crash the driver needs to know whether the car is safe to move and the insurer needs to know what broke. Two paths run together.

**OBD-II.** A Bluetooth reader on the diagnostic port returns the trouble codes. The Pi 5 turns them into a JSON report, saves it under `/obd_reports/` and publishes it over MQTT. If there are no codes it says so, which is itself information.

**Fault models.** Trouble codes only fire once a fault is already logged, so two random forest classifiers read the live OBD-II sensor stream and look for faults that have no code yet:

| Model | Data | Test accuracy |
| --- | --- | --- |
| Engine fault | Kaggle automotive datasets plus real OBD data | ~71.10% |
| Electrical fault | NEV Fault Diagnosis Dataset (Kaggle) | ~99.00% |

The engine model is the honest weak spot of the project. It is early warning, not a diagnosis, and it is reported as such.

## Communication

Three layers, tried in order, so an alert does not depend on one network being up:

1. **MQTT over GPRS.** The SIM808 opens a TCP socket and JSON alerts go to an Azure IoT Hub broker. The module has no MQTT stack, so the MQTT packets are assembled by hand over AT commands, fixed header and all. This is the primary path: small payloads, quality-of-service delivery, and a payload that carries vehicle ID, timestamp, crash severity and type, GPS position, and the cabin vision and NLP results.
2. **SMS and voice.** If MQTT fails, the same SIM808 sends an SMS, or places a call, to stored emergency contacts using AT commands. It is a feasibility proof for an eCall-style alert, not a real eCall: that needs hardware, network access and government approval this prototype does not have.
3. **ESP-NOW between vehicles.** With no cellular coverage at all, an ESP32 broadcasts the alert directly to nearby PAS-equipped cars over ESP-NOW, which needs no router. The same board listens for other vehicles' alerts and passes them to the Pi 5.

## Cloud backend

A Go and PostgreSQL service that turns vehicle alerts into something a human can act on.

- **MQTT API.** Two handlers on top of `paho.mqtt.golang`: one for alerts, one for diagnostics.
- **Alert handling.** Parse the JSON into a struct, validate the JWT, look up the vehicle and its owner, store the alert. If it is severe, contact emergency services through a dispatch provider such as RapidSOS and email the owner's emergency contacts.
- **Diagnostic handling.** Validate, fetch vehicle metadata, run the diagnostic module, store the compiled report for the HTTP API.
- **HTTP API.** A REST control panel for admins, owners, mechanics and insurers, with stateful session tokens, role-based access and rate limiting.

## Integration

Six platforms and six subsystems have to agree on what "the accident happened" means.

The Pi 5 holds one GPIO line on the accident bus through `gpiod`. Before a crash, three scripts run from boot: the outside camera recorder, the EDR buffer and the V2V receiver. When the line goes low, a bash orchestrator sends `SIGUSR1` to the two scripts that are already running, which switches them from passive buffering to active capture, then launches the diagnostics snapshot, the MQTT upload and the emergency alert in parallel. The subsystems share state through small files under `/tmp`, so the accident flag, the latest sensor sample, the GPS fix, the diagnostic report and the V2V queues are all readable by whichever process needs them.

The outside camera is an OV5647 on CSI, recorded with FFmpeg through libcamera into a rolling set of short segments. On a crash the segments and the post-impact clip are merged into one `.mp4` in a folder named with the date, and the temporary files are deleted.

## Achievements

- Accepted for funding under **ITIDA's Graduation Project Support Program, Round 20**.
- One of the **top three** Faculty of Engineering projects chosen to represent the college at Suez Canal University's Annual Student Research and Innovation Conference.
- **1st place** in the poster competition at that conference, across all university participants.
- **1st place** in the **Microsoft AI Startups Competition**.
- A research paper on the work is **under review at IEEE**.

## Status

The code and the written report are being prepared for publication here. Until they land, this README is the project page: the architecture, the models and the measured results above are what was built and tested. The paper is under review, not published.

## Stack

Python · scikit-learn · MicroPython · YOLOv11 · Whisper · Phi-3-mini · Ollama · Piper · OpenCV · FFmpeg · C++ · Go · PostgreSQL · MQTT · Raspberry Pi 5 · Raspberry Pi Pico · ESP32 · SIM808
