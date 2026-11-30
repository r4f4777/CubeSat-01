# 🛰️ CubeSat-01

**Educational CubeSat Flight Software & Mission Simulator**

CubeSat-01 is a personal software engineering project focused on exploring the fundamentals of satellite flight software, orbital simulation, and ground-based mission operations.

The project combines a C++17 simulation engine with an interactive 3D Earth visualization built using React, TypeScript, and CesiumJS.

Its main purpose is educational: to understand how different spacecraft subsystems interact, how missions can be planned and executed, and how orbital information can be processed and visualized.

> **Project status:** Active development — educational prototype.

## 🎯 Project Objectives

- Explore the architecture of satellite flight software.
- Develop modular spacecraft subsystem simulations in C++.
- Simulate orbital motion and Earth observation scenarios.
- Implement mission planning, execution, and fault handling.
- Connect a C++ simulation engine to a web-based ground interface.
- Apply automated testing and software engineering best practices.

## ⚙️ Implemented Features

### Flight Software Simulation — C++17

- **Power Management:** Simulated NORMAL, LOW_POWER, and SAFE operating modes.
- **Sensor Validation:** Invalid-reading detection and fault recovery logic.
- **Camera Management:** Simulated image acquisition.
- **Mission Management:** Scheduled commands, mission states, and persistent storage.
- **Mission Clock:** Configurable simulation speeds.
- **Satellite Controller:** Coordination of spacecraft subsystems.

### Orbital Mechanics and Earth Observation

- Simplified circular orbit at 500 km altitude.
- Configurable orbital inclination, including a 51.6° scenario.
- Orbital position and velocity calculations.
- Simplified Earth rotation.
- Geographic coordinate conversion.
- Ground-target visibility and elevation calculations.
- Nadir-pointing camera field-of-view validation.
- Automated photo execution in simulated mission scenarios.

### Interactive 3D Visualization

- 3D Earth rendered with CesiumJS.
- Animated CubeSat model.
- Orbital positions supplied by the C++ simulation engine.
- Simulation playback and speed controls.
- Global camera view and satellite tracking.
- Geographic ground-target visualization.

**Currently in development:** Real-time integration of Madrid visibility, temporal navigation, and improved orbital trajectory visualization.

## 🏗️ System Architecture

```text
CubeSat-01
│
├── C++17 Simulation Engine
│   ├── Power Management
│   ├── Sensor Validation
│   ├── Camera Management
│   ├── Mission Management
│   ├── Satellite Controller
│   ├── Orbit Simulator
│   └── Visibility Calculator
│
├── Node.js API
│   └── Connects the C++ engine to the frontend
│
├── React + TypeScript Frontend
│   └── CesiumJS 3D Mission Viewer
│
└── Automated Tests
    └── GitHub Actions
```

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| Simulation engine | C++17 |
| Frontend | React, TypeScript, Vite |
| 3D visualization | CesiumJS |
| API | Node.js |
| Version control | Git, GitHub |
| Continuous integration | GitHub Actions |
| Development environment | Windows, VS Code |

## 🚀 Getting Started

### Prerequisites

- A C++17-compatible compiler (GCC/G++).
- Node.js and npm.
- PowerShell on Windows.
- A Cesium ion access token for imagery services.

### 1. Clone the repository

```bash
git clone https://github.com/r4f4777/CubeSat-01.git
cd CubeSat-01
```

### 2. Run C++ tests

From PowerShell:

```powershell
.\run_tests.ps1
```

The test script compiles and executes the C++ test suites.

### 3. Build the orbital API executables

```powershell
New-Item -ItemType Directory -Force build

g++ -std=c++17 -Iinclude src/orbit_cli.cpp src/OrbitSimulator.cpp -o build/orbit_cli.exe

g++ -std=c++17 -Iinclude src/orbit_samples_cli.cpp src/OrbitSimulator.cpp -o build/orbit_samples_cli.exe
```

### 4. Start the API server

From the repository root:

```powershell
node server/orbit-server.mjs
```

The API runs at `http://127.0.0.1:3001`.

### 5. Start the frontend

Open another terminal:

```powershell
cd frontend
npm install
npm run dev
```

For Cesium imagery, configure the environment variable `VITE_CESIUM_ION_TOKEN` in `frontend/.env.local`.

Open the local address displayed by Vite, typically:

`http://localhost:5173`

## 🧪 Testing

The project uses automated C++ tests covering:

- Power and sensor subsystems.
- Camera and mission management.
- Satellite controller behavior.
- Mission clock operations.
- Orbital position and inclination.
- Geographic coordinate conversion.
- Target visibility and photography conditions.

GitHub Actions runs the C++ test workflow to validate proposed changes.

## 📐 Simulation Assumptions and Limitations

CubeSat-01 is an educational simulator, not flight-qualified software.

The current orbital model assumes:

- A simplified spherical Earth with a radius of 6,371 km.
- A circular orbit at 500 km altitude.
- A constant Earth rotation rate.
- Idealized visibility geometry.
- A nadir-pointing camera with a 40° field of view.

The model does not currently include atmospheric drag, orbital perturbations, terrain occlusion, or high-fidelity spacecraft attitude dynamics.

The simulator does not control physical satellite hardware or acquire real satellite imagery.

Its numerical results should not be used for operational spacecraft decisions without further validation.

## 🗺️ Development Roadmap

The project is being developed incrementally, covering:

1. Core spacecraft subsystem simulation.
2. Orbital mechanics and Earth observation.
3. Ground interface and mission interaction.
4. Subsystem integration and operational scenarios.
5. Validation, documentation, and prototype release.

The scope and implementation of future phases may evolve as development progresses.

## 👨‍💻 Author

**Rafael Guiberteau Tinoco**

Software Engineer — Spain

GitHub: [r4f4777](https://github.com/r4f4777)

CubeSat-01 is an independent personal learning and software engineering project developed with AI-assisted support.

## 📄 License

A software license has not yet been selected.

Licensing and contribution policies will be defined before the project's public release.
