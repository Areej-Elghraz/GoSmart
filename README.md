# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.

---

# GoSmart - Smart Route Optimization System

GoSmart is a comprehensive web application designed to help users in Damietta, Egypt (and beyond) plan their daily errands efficiently. By solving the "Traveling Salesperson Problem" (TSP) using modern algorithms, GoSmart ensures you spend less time on the road and more time getting things done.

---

## 💡 System Idea

The core idea of GoSmart is to transform a random list of errands into a logical, optimized sequence. 
Instead of wandering aimlessly between locations, the system:
1.  **Identifies** your starting point (automatically or manually).
2.  **Groups** your errands by priority.
3.  **Calculates** the shortest road distance using real-world map data.
4.  **Visualizes** the path segment-by-segment with live statistics.

---

## 🚀 How to Run

The system consists of two parts: a React frontend and a Python (FastAPI) backend.

### 1. Backend (Python)
Navigate to the `backend` folder:
```bash
cd backend
pip install -r requirements.txt
python main.py
```
*The backend will run on `http://localhost:8000`.*

### 2. Frontend (React + Vite)
Navigate to the root directory:
```bash
npm install
npm run dev
```
*The frontend will run on `http://localhost:5173`.*

---

## ✨ Key Features

| Feature | Description |
| :--- | :--- |
| **Smart Optimization** | Uses Nearest Neighbor and 2-opt algorithms to find the most efficient route. |
| **Priority Handling** | Mark specific errands as "High Priority" to ensure they are visited before others. |
| **Real-world Routing** | Integrated with OSRM (Open Source Routing Machine) for actual road geometries and distances. |
| **Interactive Map** | Powered by Leaflet, allowing users to add points by clicking directly on the map. |
| **Intelligent Search** | Search for local places (banks, pharmacies, etc.) specifically within Damietta. |
| **Live Stats** | Instant feedback on total distance (km) and estimated travel time (min). |
| **Dynamic Reordering** | Manually adjust the visiting sequence using simple up/down controls. |

---

## 🛠️ Actions in Features

### Adding Errands
-   **Search Bar**: Type the name of a place (e.g., "بنك مصر") and press the `+` button.
-   **Map Click**: Click anywhere on the map to instantly add a custom marker.

### Managing the List
-   **Priority (Zap Icon)**: Click the lightning bolt to move an errand to the "High Priority" group.
-   **Reorder (Arrows)**: Use the up/down arrows to manually tweak the sequence.
-   **Delete (Trash Icon)**: Remove an errand from your plan.

### Generating Routes
-   **Smart Optimize**: Let the AI calculate the best possible order for all your points.
-   **Draw Current Path**: Draw the route exactly as it appears in the sidebar list without algorithmic changes.
-   **Clear All**: Reset the map and start a new plan from your current location.

## 🧠 Core Algorithms

To solve the complex problem of finding the best route, GoSmart uses a multi-stage algorithmic approach:

| Algorithm | Purpose | Why we used it? |
| :--- | :--- | :--- |
| **Haversine Formula** | Distance Calculation | Unlike Euclidean geometry, this considers the Earth's curvature, providing accurate "as-the-crow-flies" distance between GPS coordinates. |
| **Nearest Neighbor** | Initial Route (Greedy) | A fast heuristic that builds a starting route by always picking the closest unvisited location. It provides a solid baseline in milliseconds. |
| **2-opt Optimization** | Path Refinement | A local search algorithm that looks for "crossings" in the route and untangles them by swapping edges. This significantly reduces the final travel distance. |
| **Segmented Optimization** | Priority Logic | Custom logic that handles high-priority errands first by running the optimization algorithms on priority groups before regular errands. |

---

## 🛠️ Tools & Rationale


| Tool | Role | Why we used it? |
| :--- | :--- | :--- |
| **React + Vite** | Frontend Framework | Chosen for its incredible speed (HMR) and component-based architecture, making the UI responsive and modular. |
| **FastAPI** | Backend Engine | A high-performance Python framework that allows for rapid development and efficient handling of the path-finding algorithms. |
| **Leaflet** | Mapping Engine | The leading open-source library for interactive maps. It's lightweight and works perfectly with OpenStreetMap. |
| **OSRM API** | Routing Engine | Unlike simple straight lines, OSRM provides real road data, turn-by-turn directions, and accurate travel times. |
| **Framer Motion** | Animation | Used to create "premium" UI transitions, such as markers sliding into place or list items reordering smoothly. |
| **Nominatim** | Geocoding | Provides the search functionality, allowing the app to translate human addresses (like "Bank") into GPS coordinates. |
| **Lucide React** | Icons | A beautiful and consistent icon set that enhances the visual hierarchy and UX of the sidebar. |
| **Pydantic** | Data Validation | Ensures that data sent between the frontend and backend is strictly typed and error-free. |

---

## 🏗️ Technology Stack
-   **Frontend**: React.js, Vite, Leaflet, Framer Motion, Lucide React.
-   **Backend**: Python, FastAPI, Requests.
-   **Mapping**: OpenStreetMap, OSRM, Nominatim.

