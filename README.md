<div align="center">

# ✈️ AeroDesk

### Flight Management Dashboard · OpenGL + C++

*An animated airport simulation and a 12-module management dashboard where data structures, algorithms and OOP concepts run live on real flight and passenger data.*

<br>

[![C++](https://img.shields.io/badge/C++-17-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![OpenGL](https://img.shields.io/badge/OpenGL-FreeGLUT-5586A4?style=for-the-badge&logo=opengl&logoColor=white)](https://freeglut.sourceforge.net/)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-2E3B4E?style=for-the-badge)](#️-build--run)
[![License](https://img.shields.io/badge/License-Educational-orange?style=for-the-badge)](#-license)

<br>

**5 Flights** &nbsp;•&nbsp; **560 Passengers** &nbsp;•&nbsp; **12 Modules** &nbsp;•&nbsp; **2 Windows**

<br>

<img src="assets/demo.gif" alt="AeroDesk demo" width="90%">

</div>

---

## 📑 Table of Contents

<div align="center">

<a href="#-about"><img src="https://img.shields.io/badge/About-1565C0?style=for-the-badge&logo=readme&logoColor=white" alt="About"></a>
<a href="#-screenshots"><img src="https://img.shields.io/badge/Screenshots-5C7A2B?style=for-the-badge&logo=googlephotos&logoColor=white" alt="Screenshots"></a>
<a href="#-features"><img src="https://img.shields.io/badge/Features-1565C0?style=for-the-badge&logo=starship&logoColor=white" alt="Features"></a>
<a href="#️-main-dashboard-airport-simulation"><img src="https://img.shields.io/badge/Main%20Dashboard-1565C0?style=for-the-badge&logo=windowsterminal&logoColor=white" alt="Main Dashboard"></a>
<a href="#-animations"><img src="https://img.shields.io/badge/Animations-5C7A2B?style=for-the-badge&logo=opengl&logoColor=white" alt="Animations"></a>
<br>
<a href="#-management-dashboard-modules"><img src="https://img.shields.io/badge/Modules-1565C0?style=for-the-badge&logo=databricks&logoColor=white" alt="Modules"></a>
<a href="#-oop-design"><img src="https://img.shields.io/badge/OOP%20Design-8A5A2B?style=for-the-badge&logo=cplusplus&logoColor=white" alt="OOP Design"></a>
<a href="#️-tech-stack"><img src="https://img.shields.io/badge/Tech%20Stack-1A8580?style=for-the-badge&logo=stackshare&logoColor=white" alt="Tech Stack"></a>
<a href="#️-build--run"><img src="https://img.shields.io/badge/Build%20%26%20Run-8A3A8F?style=for-the-badge&logo=gnubash&logoColor=white" alt="Build & Run"></a>
<br>
<a href="#-quick-start"><img src="https://img.shields.io/badge/Quick%20Start-2E6370?style=for-the-badge&logo=rocket&logoColor=white" alt="Quick Start"></a>
<a href="#-project-structure"><img src="https://img.shields.io/badge/Structure-2A3B55?style=for-the-badge&logo=files&logoColor=white" alt="Structure"></a>
<a href="#-author"><img src="https://img.shields.io/badge/Author-C9343A?style=for-the-badge&logo=github&logoColor=white" alt="Author"></a>

</div>

---

## 📖 About

**AeroDesk** is a computer graphics + data structures project built with **C++** and **OpenGL (FreeGLUT)**.

It has two windows:

| Window | Purpose |
|---|---|
| 🛫 **Main Dashboard** | Animated airport scene: the plane takes off, lands, waits and switches flights |
| 📊 **Management Dashboard** | 12 interactive modules for flights, passengers, algorithms, hashing, queues and OOP |

Every module works on the **same live data**, so a change in one place (selecting a flight, adding to the queue) shows up everywhere.

---

## 📸 Screenshots

<table>
<tr>
<td align="center" width="50%"><img src="assets/screenshots/main_dashboard.png" alt="Main Dashboard: Airport Scene"><br><sub><b>Main Dashboard: Airport Scene</b></sub></td>
<td align="center" width="50%"><img src="assets/screenshots/home.png" alt="Management Dashboard: Home"><br><sub><b>Management Dashboard: Home</b></sub></td>
</tr>
<tr>
<td align="center" width="50%"><img src="assets/screenshots/flight_list.png" alt="Flight List"><br><sub><b>Flight List</b></sub></td>
<td align="center" width="50%"><img src="assets/screenshots/passenger_list.png" alt="Passenger List"><br><sub><b>Passenger List</b></sub></td>
</tr>
<tr>
<td align="center" width="50%"><img src="assets/screenshots/binary_search.png" alt="Binary Search (step by step)"><br><sub><b>Binary Search (step by step)</b></sub></td>
<td align="center" width="50%"><img src="assets/screenshots/bubble_sort.png" alt="Bubble Sort"><br><sub><b>Bubble Sort</b></sub></td>
</tr>
<tr>
<td align="center" width="50%"><img src="assets/screenshots/hash_table.png" alt="Hash Table: Linear Probing"><br><sub><b>Hash Table: Linear Probing</b></sub></td>
<td align="center" width="50%"><img src="assets/screenshots/waiting_queue.png" alt="Waiting Queue + Control Word"><br><sub><b>Waiting Queue + Control Word</b></sub></td>
</tr>
<tr>
<td align="center" width="50%"><img src="assets/screenshots/oop_concepts.png" alt="OOP Concepts"><br><sub><b>OOP Concepts</b></sub></td>
<td align="center" width="50%"><img src="assets/screenshots/polymorphism.png" alt="Polymorphism: calculateFuel()"><br><sub><b>Polymorphism: calculateFuel()</b></sub></td>
</tr>
</table>

<details>
<summary><b>More screenshots</b></summary>
<br>

<table>
<tr>
<td align="center" width="50%"><img src="assets/screenshots/passenger_search.png" alt="Passenger Search"><br><sub><b>Passenger Search</b></sub></td>
<td align="center" width="50%"><img src="assets/screenshots/flight_details.png" alt="Flight Details"><br><sub><b>Flight Details</b></sub></td>
</tr>
<tr>
<td align="center" width="50%"><img src="assets/screenshots/abstraction.png" alt="Abstraction"><br><sub><b>Abstraction</b></sub></td>
<td align="center" width="50%"><img src="assets/screenshots/stl_containers.png" alt="STL Containers"><br><sub><b>STL Containers</b></sub></td>
</tr>
</table>

</details>

---

## ✨ Features

| | Feature | Details |
|---|---|---|
| 🎬 | **Animated airport** | Terminal, control tower with beacon, moon, drifting clouds, birds, and a plane that takes off and lands |
| 📊 | **Management dashboard** | 12 modules with a colour-coded side menu |
| 🧑‍✈️ | **Flight & passenger data** | 5 flights, 560 passengers, pagination and selection |
| 🔍 | **Algorithm visualizers** | Step-by-step binary search, bubble sort, and hashing with linear probing |
| 🚦 | **Waiting queue** | Circular FIFO queue with 5 slots |
| 🧠 | **Control word / pipeline** | Every operation encoded as an opcode + 8-bit control flags |
| 🧬 | **OOP showcase** | Inheritance, polymorphism, abstraction, encapsulation on real objects |
| 📦 | **STL containers** | `priority_queue`, `set`, `map` vs `unordered_map` with timing |
| ⚠️ | **Exception handling** | Invalid flight data throws `std::invalid_argument` |

---

## 🖥️ Main Dashboard (Airport Simulation)

The opening window shows the airport with the current flight on the runway.

- **Top bar:** Flight · Speed · Altitude · Fuel · Passengers · Node (1–5) · Status
- **Bottom bar:** latest operation, queue size and next flight

### ⌨️ Keyboard Controls

| Key | Action | Key | Action |
|:---:|---|:---:|---|
| `SPACE` | Takeoff | `D` | Open Management Dashboard |
| `L` | Land | `O` | OOP view |
| `W` | Wait (add to queue) | `C` | Control Word |
| `P` | Pause | `E` | Exceptions demo |
| `R` | Reset | `↑` / `↓` | Increase / decrease speed |
| `N` / `B` | Next / previous flight | `ESC` | Exit |

🖱️ The same actions are available as on-screen buttons: **Open Management Dashboard · Takeoff · Land · Pause · Wait · Reset · Prev · Next**

---

## 🎬 Animations

The airport scene and the dashboard visualizers are animated **frame by frame** with OpenGL primitives (`GL_POLYGON`, `GL_QUADS`, `GL_LINES`, `GL_TRIANGLE_FAN`). A GLUT timer callback updates the scene and redraws it around **60 times per second**.

### ⏱️ Animation Loop

```cpp
void update(int value) {
    if (!paused) {
        updatePlane();      // move aircraft according to its state
        updateClouds();     // drift clouds, wrap at screen edge
        updateBirds();      // move birds + flap wings
        beaconAngle += 3;   // rotate tower beacon
    }
    glutPostRedisplay();             // redraw the scene
    glutTimerFunc(16, update, 0);    // ~60 FPS
}
```

- 🖼️ **Double buffering** (`GLUT_DOUBLE` + `glutSwapBuffers()`) means no flicker
- 🧱 `glPushMatrix()` / `glPopMatrix()` keep each object's transformation separate

### ✈️ Aircraft Flight States

```mermaid
stateDiagram-v2
    direction LR
    [*] --> READY
    READY --> TAKEOFF : SPACE
    TAKEOFF --> CLIMB
    CLIMB --> CRUISE
    CRUISE --> DESCEND : L
    DESCEND --> LANDED
    LANDED --> READY : R
    READY --> WAITING : W
    WAITING --> READY : R
    CRUISE --> PAUSED : P
    PAUSED --> CRUISE : P
```

| Phase | What happens on screen |
|---|---|
| 🅿️ **Ready** | Plane parked at the start of the runway, speed 0 km/h, altitude 0 m |
| 🛫 **Takeoff** | Plane rolls along the runway and speeds up every frame |
| 📈 **Climb** | Nose pitches up (rotation), plane rises, altitude increases in the HUD |
| ➡️ **Cruise** | Plane flies level across the sky at the set speed |
| 🛬 **Descend / Land** | Nose pitches down, plane glides back to the runway and stops |
| ⏸️ **Wait / Pause** | Plane holds position / all motion freezes |
| 🔄 **Reset** | Plane, speed and altitude return to the start |
| 🔁 **Next / Prev** | Next or previous flight takes the runway and its data loads into the HUD |

> 💡 The flight label (e.g. `AI101`) follows the plane, and `↑` / `↓` change its speed live.

### 🌆 Background Scene

| Element | Animation | Technique |
|---|---|---|
| ☁️ Clouds | Drift across the sky and wrap around | Translation |
| 🐦 Birds | Fly with flapping V-shaped wings | Translation + angle change |
| 🗼 Tower beacon | Red light with a rotating sweep | Rotation |
| 🌕 Moon | Glowing halo | Alpha blending |
| ✨ Stars | Points in the dusk sky | `GL_POINTS` |
| 🌇 Sky | Purple-to-orange dusk bands | Colour gradient |
| 🛣️ Runway | Dashed centre line + checkered apron | Static |

### 🖥️ Dashboard Animations

| Module | Animation |
|---|---|
| 🔍 **Binary Search** | `lo`, `hi`, `mid` arrows move over 100 passenger bars on each STEP / AUTO tick; each step is added to the log |
| 📊 **Bubble Sort** | Bars compare and swap pass by pass: 🟨 compared · 🟥 swapped · 🟩 sorted |
| #️⃣ **Hash Table** | Probe path lights up slot by slot in amber (`#1 → #2 → #3`) |
| 🚦 **Waiting Queue** | Slots fill and empty; FRONT / REAR labels move |
| 🧠 **Control Word** | Active flags light up yellow |
| 🧬 **Polymorphism** | `calculateFuel()` bar chart with the selected flight highlighted |

### 🎨 Graphics Concepts Used

`2D Translation` · `Rotation` · `Scaling` · `Primitives` · `Alpha Blending` · `Double Buffering` · `Timer Animation` · `Keyboard & Mouse Events` · `Multiple Windows` · `Clipping`

---

## 📋 Management Dashboard Modules

<details open>
<summary><b>1️⃣ Home</b>: system overview</summary>
<br>

Overview cards: total flights, total passengers, current flight, selected passenger, business-class count, flights with fuel below 80%, first low-fuel flight, and STL container sizes (`vector` / `map`). Also shows the latest operation and queue occupancy.
</details>

<details open>
<summary><b>2️⃣ Flight List</b>: view, sort and select flights</summary>
<br>

Click a row to select a flight. **SORT** cycles through *Speed → Fuel → Passengers → Original order*.

| Flight | Speed | Altitude | Fuel | Passengers | Destination | Type |
|:---:|:---:|:---:|:---:|:---:|---|---|
| AI101 | 220 km/h | 1000 m | 85% | 100 | Delhi | Passenger |
| AI202 | 250 km/h | 2000 m | 100% | 120 | Mumbai | Passenger |
| AI303 | 280 km/h | 3000 m | 72% | 150 | Bangalore | Cargo |
| AI404 | 200 km/h | 1500 m | 92% | 80 | Chennai | Private Jet |
| AI505 | 260 km/h | 2500 m | 90% | 110 | Kolkata | Passenger |
</details>

<details>
<summary><b>3️⃣ Passenger List</b>: passengers of the selected flight</summary>
<br>

Paginated (10 per page): ID, name, flight, seat, class, destination and ticket status (*Confirmed · Boarded · Checked-In · Waitlisted*).
</details>

<details>
<summary><b>4️⃣ Passenger Search</b>: find a passenger by ID</summary>
<br>

Shows name, flight, seat and destination, plus the ID's home slot in the hash table (`ID % 10`) and an **Add to Hash Table** button.
</details>

<details>
<summary><b>5️⃣ Flight Details</b>: complete info for one flight</summary>
<br>

Status, list position, flight type, the type-specific field (e.g. seat capacity) and the **calculated fuel required**. Prev / Next buttons move through the list.
</details>

<details>
<summary><b>6️⃣ Passenger Details</b>: full passenger record</summary>
<br>

Complete record of the selected passenger.
</details>

<details>
<summary><b>7️⃣ Waiting Queue</b>: circular FIFO queue</summary>
<br>

5 slots. **Add Current Flight** enqueues, **Depart Next Flight** dequeues. FRONT and REAR pointers are shown on the slots.

```
┌─────────┬─────────┬─────────┬─────────┬─────────┐
│  AI202  │  AI303  │  AI404  │  EMPTY  │  EMPTY  │
│  FRONT  │         │  REAR   │         │         │
└─────────┴─────────┴─────────┴─────────┴─────────┘
```
</details>

<details>
<summary><b>8️⃣ Control / Pipeline</b>: opcode + 8-bit control word</summary>
<br>

Each operation becomes an instruction with an **opcode** and an **8-bit control word**:

| Bit flags |
|---|
| `Runway Clear` · `Engines Full` · `Gear Retract` · `Gear Extend` · `Brake / Flaps` · `Hold Position` · `Queue Op` · `Clear State` |

**Example:** `WAIT – AI404` → opcode `WAIT`, word `0000 0110` (**Hold Position** + **Queue Op**)
</details>

<details>
<summary><b>9️⃣ Search & Sort</b>: binary search and bubble sort</summary>
<br>

**🔍 Binary Search** over 100 passengers sorted by ID, with Step / Auto / Random ID / Next Flight controls.

| Method | Comparisons (n = 100) | Complexity |
|---|:---:|:---:|
| Linear search | up to 100 | O(n) |
| Binary search | at most ⌈log₂(n+1)⌉ = **7** | O(log n) |

**📊 Bubble Sort** sorts a *copy* of the flights (the real list is untouched) by a chosen key. Counts comparisons, swaps and passes, and stops early when a pass makes no swap.

| Case | Complexity |
|---|:---:|
| Worst | O(n²) |
| Best (already sorted) | O(n) |
</details>

<details>
<summary><b>🔟 Hash Table</b>: hashing with linear probing</summary>
<br>

| Property | Value |
|---|---|
| Hash function | `hash(ID) = ID % 10` |
| Table size | 10 slots |
| Collision handling | Linear probing |
| Delete | Tombstone (Deleted ≠ Empty, so probe chains stay intact) |
| Operations | Insert (Enter) · Search (S) · Delete (X) · Load Demo · Clear |

**Example:** `SEARCH 456` → `456 % 10 = 6` → probe path `6 → 7 → 8` (3 probes)

Slot colours: ⬛ Empty · 🟩 Occupied · 🟥 Deleted · 🟨 Probe order
</details>

<details>
<summary><b>1️⃣1️⃣ OOP Concepts</b>: inheritance, polymorphism, abstraction, encapsulation + STL</summary>
<br>

See [OOP Design](#-oop-design) below.
</details>

<details>
<summary><b>1️⃣2️⃣ Clipping</b>: computer graphics clipping demo</summary>
<br>

A computer graphics clipping demonstration inside the dashboard.
</details>

---

## 🧬 OOP Design

```mermaid
classDiagram
    class FlightBase {
        <<abstract>>
        -string flightID
        -int speed
        -int altitude
        -float fuel
        -int passengers
        +getSpeed() int
        +getFuel() float
        +setFuel(float)
        +getType()* string
        +getClassName()* string
        +getExtraLabel()* string
        +getExtraValue()* string
        +calculateFuel()* float
    }
    class PassengerFlight {
        -int seatCapacity
        +calculateFuel() float
    }
    class CargoFlight {
        -float cargoWeight
        +calculateFuel() float
    }
    class PrivateJet {
        -string owner
        -int vipSeats
        +calculateFuel() float
    }
    FlightBase <|-- PassengerFlight
    FlightBase <|-- CargoFlight
    FlightBase <|-- PrivateJet
```

| Concept | How AeroDesk uses it |
|---|---|
| 🧱 **Inheritance** | `PassengerFlight`, `CargoFlight` and `PrivateJet` reuse ID, speed, altitude and fuel from `FlightBase` |
| 🎭 **Polymorphism** | One call, `obj->calculateFuel()`, runs a different formula for each class through the vtable |
| 🧩 **Abstraction** | Pure virtual functions make `FlightBase` impossible to instantiate (`new FlightBase()` fails) |
| 🔒 **Encapsulation** | Private data with validated setters; `setFuel()` clamps to 0–100 and the constructor throws `invalid_argument` for bad values |

### ⛽ `calculateFuel()` per Class

| Flight | Class | Formula | Result |
|:---:|---|---|:---:|
| AI101 | PassengerFlight | `fuel * (0.7 + 0.3 * pass / capacity)` | **81** units |
| AI202 | PassengerFlight | `fuel * (0.7 + 0.3 * pass / capacity)` | **94** units |
| AI303 | CargoFlight | `fuel + cargoWeight * 0.002` | **162** units |
| AI404 | PrivateJet | `fuel * 0.6` | **55** units |
| AI505 | PassengerFlight | `fuel * (0.7 + 0.3 * pass / capacity)` | **84** units |

### 📦 STL Containers

| Container | Use in AeroDesk | Complexity |
|---|---|---|
| `priority_queue<EmergencyEntry>` | Lowest-fuel flight departs first (emergency) | O(log n) push / pop |
| `set<string>` | 560 passenger records → 5 unique destinations | O(log n) insert |
| `map<int, Passenger>` | Passenger lookup by ID, sorted iteration | O(log n), red-black tree |
| `unordered_map<int, Passenger>` | Passenger lookup by ID, hash order | O(1) average, hash table |

---

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| Language | C++ (C++11 or newer) |
| Graphics | OpenGL, FreeGLUT |
| Data structures | Arrays, vectors, circular queue, hash table, priority queue, set, map |
| Algorithms | Binary search, linear search, bubble sort, hashing |
| Concepts | OOP, STL, exception handling, computer graphics |

---

## ⚙️ Build & Run

### Prerequisites

- C++ compiler (g++ / MinGW / MSVC)
- OpenGL + **FreeGLUT**

### 🪟 Windows (MinGW)

```bash
g++ *.cpp -o AeroDesk.exe -lfreeglut -lopengl32 -lglu32
AeroDesk.exe
```

### 🐧 Linux

```bash
sudo apt install freeglut3-dev
g++ *.cpp -o AeroDesk -lglut -lGL -lGLU
./AeroDesk
```

### 🧰 Code::Blocks / Visual Studio

Create a new project, add the source files, and link `freeglut`, `opengl32` and `glu32`.

---

## 🚀 Quick Start

1. ▶️ Run the app. The airport opens with **AI101** on the runway.
2. 🛫 Press `SPACE` to take off, `L` to land, `N` / `B` to switch flights.
3. 📊 Press `D` (or click **Open Management Dashboard**).
4. 🧭 Explore the modules from the left menu.

---

## 📁 Project Structure

```
Aerodesk_Project/
├── src/                 # C++ source files
├── assets/
│   ├── demo.gif         # README demo
│   └── screenshots/     # README screenshots
└── README.md
```

---

## 👤 Author

**Your Name**
GitHub: [@yashshendurkar](https://github.com/yashshendurkar)

---

## 📄 License

This project is made for **educational purposes**. Add a `LICENSE` file (e.g. MIT) if you want others to reuse the code.

---

<div align="center">

✈️ **AeroDesk** · Built with C++ & OpenGL

⭐ **If you like this project, give it a star!** ⭐

</div>
