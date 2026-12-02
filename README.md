# Ocean Sensor Network Simulator


https://github.com/user-attachments/assets/9fd2b6d2-3d7e-4a37-9f39-39a06289de5a



An interactive, browser-based simulation of an underwater acoustic sensor network. The user routes data packets through a mesh of six underwater sensors to a surface base station, keeps the network running through ocean events and node failures, and delivers an emergency alert against the clock.

The simulation demonstrates core wireless sensor network concepts: shortest-path routing, energy-aware link costs, congestion and packet loss, fault tolerance through rerouting, and priority traffic.

## Features

- **Energy-aware routing:** routes are computed in real time with Dijkstra's algorithm. Link cost accounts for physical distance, each node's remaining energy, current queue load and active ocean events.
- **Packet animation:** packets travel hop by hop along the computed route, and each hop drains energy from the nodes involved.
- **Environmental events:** strong currents double transmission delay, signal interference raises packet loss, and node failures take sensors offline for 20 seconds.
- **Automatic rerouting:** when a node fails, the network recomputes routes around it; isolated sources are reported.
- **Congestion model:** packet loss rises with high background traffic, too many packets in flight, or interference.
- **Emergency mission:** a priority alert must be delivered within 15 seconds; emergency packets are slower but never dropped.
- **Scoring and summary:** delivery ratio, packets lost, remaining network energy, reroutes and a 1–5 rating. The best score is saved in the browser.

## Simulation flow

```
Intro -> Deploy -> Connect -> Route -> Transmit -> Survive -> Emergency -> Summary
```

| Stage | What happens |
|---|---|
| Deploy | Six sensors (100% battery, 80 m acoustic range) are placed in the water. |
| Connect | Sensors establish acoustic links; 12 links form the mesh. |
| Route | The user selects a source sensor; the shortest path to the base station is computed and highlighted. |
| Transmit | A packet is sent along the route, hop by hop. |
| Survive | The user delivers 12 packets while background traffic, events and node failures stress the network. A traffic slider controls background load, and failures can also be triggered manually. |
| Emergency | A sensor detects abnormal conditions; one emergency packet must reach the base station within 15 seconds. |
| Summary | Final statistics and rating. |

### Rating

One point is awarded for each of the following, on top of a base point:

- Delivery ratio of at least 75%
- Delivery ratio of at least 90%
- Emergency alert delivered
- Average network energy of at least 60%

## Technology

| Tool | Purpose |
|---|---|
| React 19 | User interface |
| Vite | Build tool and development server |
| @xyflow/react | Network graph rendering |
| framer-motion | Animation |

## Prerequisites

- [Node.js](https://nodejs.org/) 18 or later, with npm

## Getting started

```bash
git clone https://github.com/rmr2024/Ocean_sensor_simulator.git
cd Ocean_sensor_simulator
npm install
npm run dev
```

Open `http://localhost:5173` in a browser.

To create and preview a production build:

```bash
npm run build
npm run preview
```

## Usage notes

- Sensors S3, S4 and S6 reach the base station in two hops and give the most efficient routes.
- Keeping background traffic low or medium avoids congestion losses.
- During signal interference, pausing manual transmissions reduces losses; during strong currents, packets are slower but not dropped.
- If a failure isolates the current source, select a different sensor.

## Project structure

```
src/
  App.jsx                  Application shell and stage control
  components/
    Intro.jsx              Start screen
    NetworkView.jsx        Network graph and packet animation
    Hud.jsx                Controls, route display and statistics
    OceanBackground.jsx    Background rendering
    FinalScreen.jsx        Summary and rating
  sim/
    graph.js               Network topology and Dijkstra routing
    useSimulation.js       Simulation state, events and scoring
```
