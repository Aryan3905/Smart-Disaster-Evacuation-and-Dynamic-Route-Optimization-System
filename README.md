# 🚨 Smart Disaster Evacuation & Dynamic Route Optimization System

<div align="center">

![C++](https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Algorithms](https://img.shields.io/badge/Domain-Graph%20Algorithms-6B21A8?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-22C55E?style=for-the-badge)
![Course](https://img.shields.io/badge/Course-B.Tech%20CSE%20DAA-F59E0B?style=for-the-badge)

> *"When disaster strikes, every second counts. This system finds the fastest way out."*

**Team Nirvana** · DAA-IV-T021 · B.Tech CSE · Graphic Era University

</div>

---

## 📌 What is this?

A console-based C++ system that simulates real-world disaster evacuation using core graph algorithms. Given a city represented as a weighted graph, the system can:

- Find the **shortest evacuation path** to the nearest safe zone
- Check **which safe zones are reachable** from any location
- Build a **minimum-cost rescue network** connecting all locations
- **Simulate disasters** by dynamically blocking roads and auto-recalculating routes
- Plan **evacuation routes for every location simultaneously**

Built as a Design and Analysis of Algorithms (DAA) project, this demonstrates how classical graph algorithms solve real-world emergencies.

---

## 🧠 Algorithms Implemented

| Algorithm | Purpose | Time Complexity | Space Complexity |
|-----------|---------|----------------|-----------------|
| **Dijkstra's** (min-heap) | Shortest evacuation path to nearest safe zone | O(E log V) | O(V + E) |
| **BFS** | Safe zone reachability check from any node | O(V + E) | O(V + E) |
| **Prim's MST** | Minimum cost rescue/communication network | O(E log V) | O(V + E) |

> V = number of locations (nodes) · E = number of roads (edges)

---

## ✨ Features

- 🗺️ **Graph representation** using adjacency list with weighted, undirected edges
- 🚧 **Dynamic road blocking** — block/unblock any road at runtime
- 🔄 **Auto route recalculation** after every road block or disaster event
- 💥 **Disaster simulation** — block all, selective, or random roads around epicenter
- 📊 **Full integrated analysis** — runs all three algorithms together with a unified report
- 🌐 **Multi-source evacuation** — computes best route for every location simultaneously
- ⚠️ **Edge case handling** — disconnected graphs, no safe zones, invalid inputs
- 📋 **Input validation** throughout all menu options
- 🏗️ **Custom graph builder** — define your own city layout at runtime

---

## 🗺️ Sample City Graph (Pre-configured)

```
Nodes: 10 locations
Safe Zones: Hospital (5), Stadium (8), FireStation (9)

DisasterZone(0) ---4--- MainRoad_A(1) ---6--- Residential(3) ---7--- School(6)
      |                     |                                          |
      8               MainRoad_B(2) ---2--- Market(4) ---3--- School(6)
      |                     |                   |
      +--------------------+         5       Hospital(5) [SAFE]
                           |
                      Hospital(5) [SAFE]        Market(4) ---4--- Park(7) ---6--- FireStation(9) [SAFE]
                           |
                      FireStation(9) [SAFE]     School(6) ---2--- Stadium(8) [SAFE]
```

---

## 🚀 How to Run

### Prerequisites
- A C++ compiler (g++ recommended)
- Terminal / Command Prompt

### Compile & Run

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/smart-disaster-evacuation.git
cd smart-disaster-evacuation

# Compile
g++ -o evacuation main.cpp -std=c++11

# Run
./evacuation          # Linux / macOS
evacuation.exe        # Windows
```

---

## 🎮 Menu Options

```
==================== MENU ====================
  1.  View City Graph
  2.  Dijkstra  — Shortest Evacuation Path
  3.  BFS       — Safe Zone Reachability Check
  4.  Prim      — Minimum Rescue Network (MST)
  5.  Block a Road (Manual)
  6.  Unblock a Road
  7.  Block Road & Auto-Recalculate
  8.  Simulate Disaster (Auto Block + Route)
  9.  Full Evacuation Analysis (All Algorithms)
  10. Multi-Source Evacuation Planning
  11. View Blocked Roads
  12. Clear All Blockages (Reset)
  13. Complexity Analysis
  0.  Exit
==============================================
```

---

## 📸 Sample Output

```
###########################################################
#          FULL EVACUATION ANALYSIS REPORT                #
#          Source: DisasterZone                           #
###########################################################

[STEP 1] Checking safe zone reachability (BFS)...
  Hospital     (node 5) : REACHABLE
  Stadium      (node 8) : REACHABLE
  FireStation  (node 9) : REACHABLE
  Summary: 3/3 safe zones reachable.

[STEP 2] Computing shortest evacuation paths (Dijkstra)...
  >> Nearest Safe Zone: Hospital (node 5), Distance: 13
  >> Evacuation Route: DisasterZone -> MainRoad_B -> Hospital

[STEP 3] Building minimum rescue network (Prim's MST)...
  Total Rescue Network Cost: 42
  Nodes connected: 10/10

  Safe zones ranked by distance:
    1. Hospital     -- Distance: 13
    2. Stadium      -- Distance: 15
    3. FireStation  -- Distance: 19
###########################################################
```

---

## 📁 Project Structure

```
smart-disaster-evacuation/
│
├── main.cpp          # Complete source code
├── README.md         # This file
└── .gitignore        # C++ build artifacts
```

---

## 🔬 Why These Algorithms?

**Dijkstra over Bellman-Ford** — Road distances are always positive weights, making Dijkstra the optimal choice. It runs faster at O(E log V) vs Bellman-Ford's O(VE) and handles the priority-based shortest path perfectly for evacuation scenarios.

**BFS over DFS for reachability** — BFS explores nodes level by level, guaranteeing the shortest hop path and making it ideal for quickly verifying which safe zones can be reached. DFS does not offer this guarantee.

**Prim's over Kruskal's for MST** — With dense city graphs and adjacency list representation, Prim's with a min-heap is efficient and naturally fits the structure of our graph. It builds the rescue communication backbone with minimum infrastructure cost.

---

## ⚠️ Known Limitations

- Graph is undirected — real road networks may have one-way streets
- No persistent storage — graphs reset on program exit
- Console-based UI — no graphical visualization
- Single disaster epicenter per simulation session

---

## 👨‍💻 Team

| Name | Role |
|------|------|
| Team Nirvana | Algorithm Design & Implementation |
| DAA-IV-T021 | B.Tech CSE, Graphic Era University |

---

## 📚 References

- Introduction to Algorithms — CLRS (Cormen, Leiserson, Rivest, Stein)
- Data Structures and Algorithm Analysis in C++ — Mark Allen Weiss
- Graph Theory concepts — GeeksforGeeks, CP-Algorithms

---

<div align="center">
Made with 💀 by Team Nirvana &nbsp;·&nbsp; Graphic Era University
</div>
