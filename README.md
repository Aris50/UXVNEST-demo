# UXVNEST

**Drone Operations Platform** | Java, Spring Boot, React, PostgreSQL, Docker, LiveKit

A remote operator opens a browser, picks a mission, and flies a reconnaissance drone
that is parked somewhere else entirely — out of an unmanned station, over the internet,
with an Xbox controller in their hands.

The idea was created at the **EUDIS Defence Hackathon 2026**.

## The pieces

**The nest** is a physical launch-and-charge station for a small recon drone. It has
wireless charging, a drone controller, and optional weather sensors. It holds an open
connection to the server and reports a heartbeat: what state it is in, whether a drone
is docked, whether it is charging. Miss enough heartbeats and it is marked offline.

**SwarmHQ** is the central server. Every conversation between an operator and a nest
passes through it — authentication, mission state, telemetry, commands, recordings.

**The operator app** is a React single-page application with three different faces,
one per role.

## How a mission runs

```
Operator (browser)            SwarmHQ                        Nest (hardware)
      |                          |                                 |
      |-- log in --------------->|                                 |
      |                          |<---- persistent connection -----|
      |                          |<---- heartbeat -----------------|
      |<-- "mission available" --|                                 |
      |                          |                                 |
      |-- accept -------------->|                                 |
      |-- connect ------------->|---- join the room ------------->|
      |                          |                                 |
      |======== live video, peer to peer, via LiveKit =============|
      |                          |                                 |
      |-- controller input ---->|---- relayed to the drone ------>|
```

A supervisor creates a mission. Every connected operator is told about it the moment it
exists. The first one to accept it gets it — the others are refused, because mission
state is guarded against two people taking the same job at the same time.

On connect, the server opens a video room and hands join credentials to both ends at
once: the operator's browser and the nest. From that point the drone's camera reaches
the operator directly over WebRTC.

A mission moves through a fixed set of states, and only along allowed edges:

```
AVAILABLE -> ACCEPTED -> CONNECTING -> STREAMING -> ENDING -> COMPLETED
                                                  \-> FAILED / CANCELLED
```

## Commands and video take different roads

This is the design decision the whole platform rests on.

**Video does not touch the server.** It is peer-to-peer WebRTC, brokered by LiveKit.
The server sets up the room and issues the tokens, then steps out of the way. A separate
recording service captures the stream so the footage survives the mission.

**Everything else does.** Telemetry and flight commands travel over WebSocket through
SwarmHQ, which relays them to the nest, which drives the controller hardware. The stick
axes, triggers and buttons of a real gamepad map onto lateral movement, camera pan and
tilt, altitude, yaw, takeoff, landing, hover, return-to-home and emergency stop.

Splitting the two means video latency is not hostage to the command path, and command
authority is never handed to the client.

## Three roles, three interfaces

| Role | What they do |
|---|---|
| **Operator** | Browse available missions, accept one, fly it, review past footage |
| **Supervisor** | Create missions, watch any active stream, monitor every nest live, manage users |
| **Technician** | Register and maintain nest hardware |

The interface is not one dashboard with things hidden — each role gets its own set of
pages, and the server enforces the same boundaries independently.

## How things authenticate

People sign in and carry a session. Nests are not people: each one holds its own key,
stored hashed, and presents it to open its connection. A stolen page session cannot
impersonate a nest, and a nest key cannot be used to act as a person.

## Built with

**SwarmHQ** — Java, Spring Boot, PostgreSQL, Spring Security, WebSocket, LiveKit, Docker

**Operator app** — React, TypeScript, Vite, TanStack Query, Tailwind, native WebSocket and WebRTC

## My part

I worked on both sides of the platform — the SwarmHQ backend and the operator web
application.

My main piece was the video path, end to end: carrying the feed from the drone's onboard
camera all the way through to the application backend, and out to the operator watching
it live. Alongside that: the API layer between the two codebases, the role-based routing
and access boundaries, the supervisor and technician interfaces, and the path that
carries controller input from the browser down to the embedded hardware on the drone
controller.

On this project the commits were made through Claude Code, so much of the history
carries its name rather than mine.

## Media

![UXVNEST](media/uxvnest-1.jpeg)

▶️ **[Watch the live video](media/live.mp4)**

---

*The platform source is private. This repository is a demo.*
