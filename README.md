# RideLedger

RideLedger is a prototype for frictionless commuter rail fares. A rider checks in when boarding and checks out when leaving; the system identifies the route, calculates the fare, and debits the rider's wallet automatically. A companion computer-vision service counts passengers at train doors as an operational cross-check.

<p align="center">
  <img src="https://user-images.githubusercontent.com/39940488/224466008-7917c025-6fbf-49cc-acaa-ded366c8699d.jpeg" alt="RideLedger Android application" width="280" />
</p>

## How It Works

1. The Android app sends a check-in or check-out event with a rider, train, and timestamp.
2. The Express API maps the timestamp to a scheduled station, records the journey, and calculates the fare from the station distance.
3. The fare is deducted from the rider's MongoDB wallet on check-out.
4. The OpenCV service counts people entering and leaving the train, then reports the totals to the API for comparison against active rider check-ins.

## Project Structure

```text
Android front end/   Android app built with Kotlin, XML views, Hilt, Retrofit, and Room
Node backend/        Express and MongoDB API for journeys, wallets, schedules, and counts
CV model/            OpenCV people-counting pipeline using MobileNet SSD and dlib tracking
```

## Architecture

```mermaid
flowchart LR
    Rider[Rider] -->|NFC / app interaction| App[Android App\nKotlin + Retrofit]
    App -->|POST /api/ping\nuser, train, timestamp| API[Node.js API\nExpress + Mongoose]

    Camera[Train Door Video] --> CV[Passenger Counter\nOpenCV + MobileNet SSD + dlib]
    CV -->|POST /api/doors\nboarding and alighting counts| API

    API <--> Journeys[(Journey Records)]
    API <--> Wallets[(Wallets)]
    API <--> Schedules[(Stations and Schedules)]
    API <--> PassengerCounts[(Passenger Counts)]

    Journeys --- Mongo[(MongoDB)]
    Wallets --- Mongo
    Schedules --- Mongo
    PassengerCounts --- Mongo
```

## Tech Stack

- Android: Kotlin, Android Jetpack, Hilt, Retrofit, Room
- API: Node.js, Express, Mongoose, MongoDB
- Computer vision: Python, OpenCV, MobileNet SSD, dlib, imutils

## Local Setup

### 1. Run MongoDB

Start a local MongoDB instance or create a MongoDB Atlas database. In `Node backend`, create a `.env` file with:

```env
DATABASE_URL=mongodb://127.0.0.1:27017/rideledger
```

### 2. Start the API

```bash
cd "Node backend"
npm install
npm start
```

The API starts at `http://localhost:3000` and exposes routes under `/api`, including `/api/ping` and `/api/doors`.

### 3. Configure and run the Android app

Open `Android front end` in Android Studio. Set `BASE_URL` in `Android front end/gradle.properties` to the server accessible from your device:

```properties
# Android emulator
BASE_URL = "http://10.0.2.2:3000/"

# Physical device on the same network (replace with your computer's LAN IP)
# BASE_URL = "http://192.168.x.x:3000/"
```

Then build and run the `app` configuration. The app requires NFC-capable hardware because NFC is declared as a required device feature.

### 4. Run the passenger counter (optional)

Create a Python environment and install the computer-vision dependencies:

```bash
pip install opencv-python imutils dlib numpy scipy requests
```

Update the API address in `CV model/submission/people_counter.py` or `people_counter_2.py`, then run either script with the bundled MobileNet SSD model:

```bash
cd "CV model/submission"
python people_counter.py \
  --prototxt mobilenet_ssd/MobileNetSSD_deploy.prototxt \
  --model mobilenet_ssd/MobileNetSSD_deploy.caffemodel \
  --input path/to/video.mp4
```

## API Overview

| Method | Route | Purpose |
| --- | --- | --- |
| `POST` | `/api/ping` | Checks a rider in or out of a train journey. |
| `POST` | `/api/doors` | Records passenger counts from the vision pipeline. |
| `POST` | `/api/wallet` | Creates a rider wallet. |
| `POST` | `/api/user` | Creates a rider profile. |
| `POST` | `/api/station` | Creates a station. |
| `POST` | `/api/schedule` | Adds a train/station timestamp mapping. |
| `POST` | `/api/passenger` | Initializes passenger count for a train. |

## Prototype Notes

This repository preserves the original hackathon prototype. It demonstrates the system flow, but sample IDs, schedules, fares, and UI values are currently hard-coded. It is not intended for processing real payments or handling production rider data.

## License

This project is available under the [GPL-3.0 License](LICENSE).
