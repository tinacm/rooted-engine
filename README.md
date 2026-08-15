# rooted-engine

# 🌿 Rooted: Urban Ecology Engine

**Rooted** is an interactive, browser-based simulation that bridges the gap between graph theory, procedural generation, and urban sociology. 

Built as a Design and Analysis of Algorithms (DAA) project, this engine explores the sociological concept of **"third spaces"**—the physical locations outside of home and work that are vital for mitigating social isolation. It serves as a mathematical proof that algorithms can be used to engineer warmer, more connected communities while simultaneously simulating environmental restoration.

## How It Works (Gameplay)

The simulation is broken down into three interactive phases, alongside ambient digital ecosystems:

1. **Placing Community Hubs:** Click anywhere inside the main grid to establish a "Third Space." Behind the scenes, the engine logs the exact X and Y coordinates of each hub as a node in a mathematical graph.
2. **Routing the Network:** Click **Route Network** to instantly draw pathways between your hubs. The engine calculates the optimal, most efficient layout using spanning trees.
3. **Growing the Forest:** Click **Grow Forest** to trigger a procedural generation pass. Green tiles will organically spread, and dark green trees will spawn in dense areas, simulating ecological succession.
4. **Interactive Wildlife:** Click the dark background outside the game grid to spawn glowing fireflies that scatter when your mouse gets near. Grow enough trees, and a local cat might spawn to chase your cursor.

## 🧮 System Architecture & Algorithms

Rooted takes rigorous algorithmic concepts and applies them to human-centric urban planning:

* **Minimum Spanning Tree (Kruskal's Algorithm):** Used for the "Route Network" function. It relies on a Disjoint-Set (Union-Find) data structure to greedily select the shortest edges without forming cycles. This ensures the ecosystem is fully connected with the absolute minimum infrastructural footprint, running in **O(E log V)** time.
* **Cellular Automata:** The "Grow Forest" simulation uses a modified Conway's Game of Life rule-set. The grid checks the Moore neighborhood of each tile in **O(N²)** time. Grass spreads if it has 3+ neighboring grass tiles; trees spawn in dense grass clusters (5+ neighbors), mirroring natural plant growth patterns.

## 🛠 Tech Stack
* **Language:** Vanilla JavaScript (ES6+)
* **Rendering:** HTML5 Canvas API
* **Styling:** Custom CSS with a Stardew Valley-inspired pixel art aesthetic
* **No Frameworks:** Built entirely without external libraries to demonstrate raw algorithmic implementation.
