# MoonWalk — Restaurant Ordering & Kitchen Management

**A full-stack app connecting restaurant customers with kitchen operations.**

MoonWalk provides two experiences in one Flutter app. Customers can browse a menu, place orders, and track progress. Kitchen staff can schedule preparation, manage tasks, and hand over completed orders. A Kotlin/Ktor backend manages order status, resource allocation, and estimated ready times.

## Project summary

Built a full-stack restaurant ordering and kitchen management application using Flutter, Dart, Kotlin, and Ktor. Implemented customer ordering and tracking, FIFO resource-aware kitchen scheduling, chef and equipment assignment, backend-calculated ETAs, and real-time status updates using WebSockets.

## Key features

- **Customer experience:** Browse dishes, manage a cart, place orders, view order history, track status and ETA, and cancel eligible orders before preparation starts.
- **Kitchen experience:** Schedule orders, review chef and equipment assignments, start and complete preparation tasks, and mark ready orders as handed over.
- **Shared order progress:** Both experiences display backend-managed order information. WebSocket events prompt the app to fetch updates; REST responses remain the source of truth.
- **Resource-aware estimates:** ETAs take task duration, available kitchen resources, and existing unfinished work into account.

## User flow

```text
Customer places an order
        ↓
Backend saves the order (RECEIVED)
        ↓
Kitchen runs scheduling
        ↓
Tasks are assigned and an ETA is calculated (SCHEDULED)
        ↓
Kitchen starts and completes each task (PREPARING)
        ↓
All required tasks are complete (READY FOR PICKUP)
        ↓
Kitchen hands over the order (COMPLETED)
```

The ETA is an estimate, not an automatic completion timer. Reaching zero does not complete a task or order.

## Scheduling algorithm

The backend uses **FIFO_RESOURCE_AWARE** scheduling:

1. Considers eligible orders from oldest to newest.
2. Creates one preparation task for each ordered dish unit.
3. Assigns each task to a compatible available chef and equipment slot.
4. Plans work for the earliest available time, accounting for preparation duration and existing reservations. Equipment capacity can allow parallel work.
5. Calculates an order’s estimated ready time from the latest planned completion of its tasks.

## Architecture

```text
Flutter screens
      ↓
Riverpod state management
      ↓
Feature repositories
      ↓
Dio REST client / WebSocket connection
      ↓
Kotlin / Ktor API
      ↓
Order and scheduling logic
      ↓
HSQLDB
```

Flutter manages the mobile UI, navigation, and client-side state. The backend owns order lifecycle rules, task scheduling, resource allocation, persistence, and ETA calculation.

## Technology stack

| Technology | Purpose |
|---|---|
| Flutter, Dart, Material 3 | Cross-platform customer and kitchen app |
| Riverpod | UI state management and dependency injection |
| GoRouter | Navigation and route handling |
| Dio | REST API communication |
| WebSockets | Receive live backend update events |
| Kotlin, Ktor | Backend APIs, business logic, and WebSocket support |
| HSQLDB | Lightweight relational storage for the demo backend |
| Flutter Test, Mocktail | Automated application and UI testing |



## 🎥 Project Demo

[![Watch the Demo](https://img.youtube.com/vi/-sJdQNds-dU/hqdefault.jpg)](https://youtu.be/-sJdQNds-dU)

**Click the thumbnail above to watch the complete demonstration.**


## Run locally

Requirements: Flutter/Dart, a JDK supported by the Gradle project, and Bash.

Start the backend:

```bash
cd backend
./gradlew run
```

In a separate terminal, from the repository root, seed the demo menu and kitchen resources:

```bash
./backend/scripts/seed-demo-data.sh
```

Run the Flutter app on an Android emulator:

```bash
cd flutter_app
flutter pub get
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:8080
```

Sign in using the demo login and choose **Customer** or **Kitchen Dashboard**. Place an order as a customer, then run scheduling from the Kitchen experience.

## Demo notes

- The demo login is not production authentication or authorization.
- The backend uses in-memory HSQLDB. Restarting it clears demo data; run the seed script again afterward.
- Android emulators use `10.0.2.2` to reach the host machine. Other devices may need a different API URL.

## Further documentation

- [Flutter app guide](flutter_app/README.md)
- [Backend guide](backend/README.md)

---

Copyright © 2026 **[Nrup Parikh]**. All rights reserved. No part of this document may be copied, reproduced, or redistributed without prior written permission from the copyright holder.
