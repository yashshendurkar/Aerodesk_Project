# ✈️ AeroDesk — Flight Management Dashboard

An interactive **OpenGL flight management system** built with **C++** and **FreeGLUT**. AeroDesk combines an animated airport scene with a multi-module management dashboard. Every module runs on the same live flight and passenger data, so data structures, algorithms and OOP concepts can be seen working step by step.

![C++](https://img.shields.io/badge/C%2B%2B-17-blue?logo=c%2B%2B)
![OpenGL](https://img.shields.io/badge/OpenGL-FreeGLUT-green?logo=opengl)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-lightgrey)

---

## 🌟 Features at a Glance

- 🛫 **Animated airport scene**: terminal, control tower with a rotating beacon, moon, drifting clouds, birds and a plane that taxis, takes off and lands
- 📊 **Management dashboard** with 12 modules and a side menu
- 🧑‍✈️ **5 flights, 560 passengers** with full details, pagination and selection
- 🔍 **Step-by-step algorithm visualizations**: binary search, bubble sort, hashing with linear probing
- 🚦 **Circular FIFO waiting queue** for departures
- 🧠 **Control word / pipeline** view of each operation (opcode + 8-bit control flags)
- 🧬 **OOP showcase**: inheritance, polymorphism, abstraction, encapsulation, all run on real flight objects
- 📦 **STL containers demo**: `priority_queue`, `set`, `map` vs `unordered_map` with timing
- ⚠️ **Exception handling** for invalid flight data

---

## 🖥️ Main Dashboard (Airport Simulation)

The opening window shows the airport with the current flight on the runway. A status bar displays **Flight, Speed, Altitude, Fuel, Passengers** and the current **Node (1–5)** in the flight list. The bottom bar shows the latest operation and the queue state.

### Controls

| Key | Action | Key | Action |
|---|---|---|---|
| `SPACE` | Takeoff | `D` | Open Management Dashboard |
| `L` | Land | `O` | OOP view |
| `W` | Wait (add to queue) | `C` | Control Word |
| `P` | Pause | `E` | Exceptions demo |
| `R` | Reset | `↑ / ↓` | Increase / decrease speed |
| `N / B` | Next / previous flight | `ESC` | Exit |

The same actions are available as on-screen buttons: **Open Management Dashboard, Takeoff, Land, Pause, Wait, Reset, Prev, Next**.

---

## 🎬 Animations

All animation is drawn frame by frame with OpenGL primitives (polygons, lines, circles) and driven by a GLUT timer / idle callback, so the scene keeps moving while the user interacts with it.

### Airport Scene

| Element | Animation |
|---|---|
| ✈️ **Aircraft** | Taxis along the runway, accelerates and climbs on **Takeoff**, descends and touches down on **Land**, holds position on **Wait**, freezes on **Pause** and returns to the start on **Reset** |
| 🏷️ **Flight label** | The flight ID (e.g. AI101) follows the aircraft as it moves |
| 📈 **Live HUD** | Speed and altitude in the status bar update every frame as the plane moves; `↑ / ↓` change the speed in real time |
| ☁️ **Clouds** | Drift slowly across the sky and wrap around when they leave the screen |
| 🐦 **Birds** | Fly across the sky with flapping wing strokes |
| 🌕 **Moon** | Glowing halo drawn with layered translucent circles |
| 🗼 **Control tower beacon** | Red light on top of the tower with a rotating sweep |
| ✨ **Stars & sky** | Twinkling stars over a layered dusk gradient sky |
| 🛬 **Runway** | Dashed centre-line markings and a checkered apron in front of the terminal |
| 🔁 **Flight switch** | `N / B` swaps the aircraft on the runway and reloads its data |

### Transformations Used
- **Translation**: aircraft movement, clouds, birds
- **Rotation**: takeoff/landing pitch of the aircraft, tower beacon sweep
- **Scaling**: size changes for depth while climbing
- **Double buffering** (`GLUT_DOUBLE` + `glutSwapBuffers()`) for smooth, flicker-free frames

### Dashboard Animations
- **Binary Search**: `lo`, `hi` and `mid` markers move over the 100-passenger bar on every STEP, or automatically in AUTO mode; the active search range is highlighted and shrinks each step
- **Bubble Sort**: bars swap positions pass by pass, with **yellow** for the pair being compared, **red** for a swap, and **green** once sorted
- **Hash Table**: probe path highlighted slot by slot in amber (`#1`, `#2`, `#3`…), with colours for Empty, Occupied and Deleted (tombstone)
- **Waiting Queue**: slots fill and empty as flights are added and depart, with moving FRONT and REAR markers
- **Control Word**: the active control flags light up for each operation
- **Menu**: buttons highlight on hover and selection

---

## 📋 Management Dashboard Modules

### 1. Home
System overview cards: total flights, total passengers, current flight, selected passenger, business-class count, flights with fuel below 80%, first low-fuel flight, and STL container sizes (`vector` / `map`). Also shows the latest operation and queue occupancy.

### 2. Flight List
A table of all flights with speed, altitude, fuel, passengers, destination and type. Click a row to select it. The **SORT** button cycles through *Speed → Fuel → Passengers → Original order*.

| Flight | Speed | Altitude | Fuel | Passengers | Destination | Type |
|---|---|---|---|---|---|---|
| AI101 | 220 km/h | 1000 m | 85% | 100 | Delhi | Passenger |
| AI202 | 250 km/h | 2000 m | 100% | 120 | Mumbai | Passenger |
| AI303 | 280 km/h | 3000 m | 72% | 150 | Bangalore | Cargo |
| AI404 | 200 km/h | 1500 m | 92% | 80 | Chennai | Private Jet |
| AI505 | 260 km/h | 2500 m | 90% | 110 | Kolkata | Passenger |

### 3. Passenger List
Paginated list (10 per page) of passengers on the selected flight: ID, name, flight, seat, class, destination and ticket status (*Confirmed, Boarded, Checked-In, Waitlisted*).

### 4. Passenger Search
Search any passenger by ID. Shows the result (name, flight, seat, destination), the ID's home slot in the hash table (`ID % 10`), and an **Add to Hash Table** button.

### 5. Flight Details
Full information for the selected flight, including status, list position, flight type, the type-specific extra field (e.g. seat capacity) and the **calculated fuel required**. Prev/Next buttons move through the list.

### 6. Passenger Details
Complete record of the selected passenger.

### 7. Waiting Queue
A **circular FIFO queue with 5 slots**. Add the current flight to the queue or depart the next one. FRONT and REAR pointers are shown on the slots.

### 8. Control / Pipeline
Each operation is encoded as an instruction with an **opcode** and an **8-bit control word**. The active flags are highlighted:

`Runway Clear` · `Engines Full` · `Gear Retract` · `Gear Extend` · `Brake / Flaps` · `Hold Position` · `Queue Op` · `Clear State`

Example: `WAIT – AI404` → opcode `WAIT`, word `0000 0110` (Hold Position + Queue Op).

### 9. Search & Sort
**Binary Search**: runs over the 100 passengers of a flight (sorted by ID). Use **Step** or **Auto**, pick a **Random ID**, or switch flights. Live `lo / hi / mid` markers, comparison count and a step log, plus a comparison with linear search:
- Linear search: up to *n* comparisons, **O(n)**
- Binary search worst case: ⌈log₂(n+1)⌉ comparisons, **O(log n)**

**Bubble Sort**: sorts a *copy* of the flights (the real list is untouched) by a chosen key such as speed. Shows animated bars (yellow = compared, red = swapped) and counts comparisons, swaps and passes. Includes an early exit when a pass makes no swap: **O(n²)** worst, **O(n)** best.

### 10. Hash Table
- Hash function: `hash(ID) = ID % 10`
- Collision handling: **linear probing**
- Deletion uses **tombstones** (Deleted ≠ Empty, so probe chains stay intact)
- Operations: **Insert (Enter), Search (S), Delete (X), Load Demo, Clear**
- Shows the probe path, probe count, collisions, load factor and number of deleted slots

### 11. OOP Concepts
Built on the `FlightBase` class hierarchy:

```
          FlightBase (abstract)
         /         |          \
PassengerFlight  CargoFlight   PrivateJet
+ Seat Capacity  + Cargo Weight + Owner / VIP Seats
```

- **Inheritance**: derived classes reuse base data (ID, speed, altitude, fuel)
- **Polymorphism**: one virtual call `obj->calculateFuel()` gives a different formula per class:

  | Class | Formula |
  |---|---|
  | `PassengerFlight` | `fuel * (0.7 + 0.3 * passengers / capacity)` |
  | `CargoFlight` | `fuel + cargoWeight * 0.002` |
  | `PrivateJet` | `fuel * 0.6` |

- **Abstraction**: pure virtual functions (`getType()`, `getClassName()`, `getExtraLabel()`, `getExtraValue()`) make `FlightBase` impossible to instantiate. The demo shows a failing `new FlightBase()` beside a working `FlightBase* p = new CargoFlight(...)`
- **Encapsulation**: private data with validated setters. `setFuel()` clamps to 0–100, and the constructor throws `std::invalid_argument` for speed < 0 or fuel > 100
- **Live Object** panel shows the real object behind the current flight

#### STL Containers
- `priority_queue<EmergencyEntry>`: lowest fuel departs first (emergency handling), compared against FIFO order
- `set<string>`: 560 passenger records → 5 unique destinations
- `map` vs `unordered_map`: passenger ID lookup timing, sorted vs hash iteration order, **O(log n)** red-black tree vs **O(1)** average hash table

### 12. Clipping
A computer graphics clipping demonstration inside the dashboard.

---

## 🛠️ Tech Stack

- **Language:** C++ (C++11 or newer)
- **Graphics:** OpenGL + FreeGLUT
- **Concepts:** data structures, searching and sorting, hashing, queues, OOP, STL, exception handling, computer graphics

---

## ⚙️ Build & Run

### Prerequisites
- A C++ compiler (g++ / MinGW / MSVC)
- OpenGL and **FreeGLUT** installed

### Windows (MinGW)
```bash
g++ *.cpp -o AeroDesk.exe -lfreeglut -lopengl32 -lglu32
AeroDesk.exe
```

### Linux
```bash
sudo apt install freeglut3-dev
g++ *.cpp -o AeroDesk -lglut -lGL -lGLU
./AeroDesk
```

### Code::Blocks / Visual Studio
Create a new project, add the source files, and link `freeglut`, `opengl32` and `glu32`.

---

## 🚀 Quick Start

1. Run the app. The airport scene opens with **AI101** on the runway.
2. Press `SPACE` to take off, `L` to land, `N` / `B` to switch flights.
3. Press `D` (or click **Open Management Dashboard**) to open the dashboard.
4. Explore the modules from the left menu.

---

## 📁 Project Structure

```
Aerodesk_Project/
├── src/            # C++ source files
└── README.md
```

---

## 👤 Author

**Your Name**
GitHub: [@your-username](https://github.com/your-username)

---

## 📄 License

This project is for educational purposes. Add a license (e.g. MIT) if you plan to share it publicly.

---

## 📄 License

This project is for educational purposes. Add a license (e.g. MIT) if you plan to share it publicly.
