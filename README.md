# i-SPARK · Intelligent Secure Parcel Box

**Gold Award · Innovation and Creativity Exhibition (ICE II 2025)**

Diploma final-year project · Politeknik Ungku Omar

**A delivery alert arrives while you’re away. How do you check what’s actually in the box?**

Our team built i-SPARK so recipients can check a delivery remotely. I helped integrate the ultrasonic sensor and ESP32-CAM with the web dashboard and Telegram alerts.

[Watch the prototype on LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7543049317088026625/) · [My portfolio](https://github.com/qxyyim100-hash)

## From sensor reading to visual confirmation

```mermaid
flowchart TD
    A[Ultrasonic sensor] -->|Distance changes| B[ESP32]
    B -->|Records event| C[Firebase]
    B -->|Sends alert| D[Telegram]
    C -->|Delivery history| E[Web dashboard]
    F[ESP32-CAM] -->|Live view| E
```

| What the recipient wants to know | How the prototype answers |
| --- | --- |
| Did something change? | The ultrasonic sensor detects a change in distance inside the box. The ESP32 sends a Telegram alert. |
| When did it happen? | The dashboard reads the event history from Firebase. |
| What’s inside now? | The recipient opens a live view from the ESP32-CAM mounted under the lid. |

Moving an existing item can also change the distance reading. The camera helps the recipient see what caused the alert, provided there is enough light inside the box.

## How I would test a network outage

If Wi-Fi drops while a parcel arrives, the recipient might miss the alert. In a future revision, I would queue events on the device and give each one a stable ID and its original timestamp. I would track the history write and the notification separately so a failed notification could be retried without creating another history entry.

These are proposed acceptance tests for that revision.

| Test | Expected result |
| --- | --- |
| Disconnect Wi-Fi, trigger an event, then reconnect | One entry appears with the original event time. A delayed alert reaches the recipient. |
| Interrupt the connection after the history write succeeds | Retrying the alert leaves the existing history entry intact. |
| Trigger two events while offline | Both events appear in order, each with its own ID. |
| Open the dashboard while the camera is offline | The dashboard shows that live video is unavailable and keeps the event history accessible. |

## Project credits and scope

I worked with Muhammad Syahid and Said Amirul Hakim under the supervision of Tuan Muhammad Faiz bin Pauzi. This repository documents the prototype and a proposed reliability improvement. The [original Firebase Hosting fragment](docs/firebase-hosting-fragment.txt) is retained for reference. It is incomplete and cannot deploy the application.
