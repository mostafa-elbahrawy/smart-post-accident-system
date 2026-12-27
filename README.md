# Smart Post-Accident System

Accident detection that runs where the accident happens.

A vehicle-mounted system that reads sensor data, classifies whether a crash has occurred, and raises an alert when it has. The classifier is an SVM that runs on a Raspberry Pi 5, so the decision is made on the vehicle itself instead of in the cloud.

**Graduation project**, BSc Computers & Control Engineering, Suez Canal University, 2025 — graded A.

## Recognition

- **1st place**, Microsoft AI Startups Competition, 2025.
- **1st place**, university poster competition, Suez Canal University.
- One of the top three Faculty of Engineering projects selected for the SCU annual research conference.
- Funded by **ITIDA**, Round 20.

## How it works

1. **Sense** — vehicle telemetry is read on the Pi from the sensors on the vehicle.
2. **Classify** — the readings are turned into features and passed to a trained SVM, which decides crash / no crash.
3. **Alert** — a detected crash raises an alert, so the response is not left to whoever notices.

## Stack

Python · scikit-learn · Raspberry Pi 5 · vehicle sensors

## Status

The code and the written report are being cleaned up for publication here. Until they land, this README is the project page; the awards and the funding above are the record of what was built.
