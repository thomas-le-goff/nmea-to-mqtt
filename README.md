# NMEA to MQTT Bridge

A lightweight Python service that listens for **NMEA `$GPRMC` sentences** over UDP, parses them, and publishes structured position data to an **MQTT broker** in JSON format.

This program is designed for vessel tracking, simulation environments, or marine data pipelines where GPS data must be forwarded to an MQTT-based infrastructure.

It was initially created for a case study (BTS CIEL) using different protocols from the shipping industry.

## Overview

The application:

1. Listens to a UDP socket for incoming NMEA frames
2. Parses `$GPRMC` sentences
3. Converts them into structured JSON
4. Publishes the result to an MQTT topic

Each vessel publishes to its own topic namespace.

## Architecture

```
NMEA Source (UDP)
        ↓
UDP Socket Listener
        ↓
GPRMC Parser
        ↓
JSON Serialization
        ↓
MQTT Broker
```

## Project Structure

```
.
├── README.md
├── requirements.txt
└── src/
    ├── main.py      # Application entrypoint
    ├── nmea.py      # NMEA base classes and GPRMC parser
    └── __init__.py
```

## Features

* UDP listener for NMEA input
* `$GPRMC` sentence parsing
* Decimal coordinate conversion
* JSON serialization
* MQTT publishing
* Vessel-based topic routing
* Context-managed resource lifecycle
* Optional verbose logging

## How It Works

### 1. UDP Listener

The service binds to:

```
127.0.0.1:10110
```

You can use the following simulator to get fake NMEA messages: https://github.com/pturner1989/nmea-sim/tree/main

### 2. GPRMC Parsing

Only `$GPRMC` messages are processed.

Example input:

```
$GPRMC,103401.45,A,5052.9898,N,00121.7808,W,12.0,90.0,260126,5.0,E*45
```

Extracted fields:

* UTC time
* Status (A/V)
* Latitude (converted to decimal degrees)
* Longitude (converted to decimal degrees)
* Speed
* Course
* Date

### 3. MQTT Publishing

The parsed message is published to:

```
vessels/{vessel_id}/gprmc
```

Example topic:

```
vessels/42/gprmc
```

Example payload:

```json
{
  "type": "GPRMC",
  "timestamp": "260126T103401.45Z",
  "latitude": 50.88316333333333,
  "longitude": -1.3630133333333333,
  "speed": "12.0",
  "course": "90.0",
  "status": "A"
}
```

## Configuration

Currently hardcoded in `main.py`:

```python
MQTT_BROKER_ENDPOINT = "0.0.0.0:1883"
NMEA_UDP_SOCKET = "127.0.0.1:10110"
```

You may adapt these values for your environment.

(latter they will be taken from cli args)

## Installation

### 1. Create virtual environment

```bash
python -m venv venv
source venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

## Usage

```bash
python -m src.main --vessel-id 42
```

Optional verbose mode:

```bash
python -m src.main --vessel-id 42 --verbose
```