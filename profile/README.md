<!--
  GitHub Organization README
  Displayed at: https://github.com/dsviz
  File location: .github/profile/README.md
-->

<div align="center">

<img src="https://dsviz.app/Site_logo.png" alt="DSViz Logo" width="72" height="72" />

# DSViz

### Data Structures & Algorithms Visualizer

**Watch algorithms think. Understand them deeply.**

[![Live App](https://img.shields.io/badge/Live%20App-dsviz.app-4F46E5?style=for-the-badge&logo=vercel&logoColor=white)](https://dsviz.app)
[![GitHub Repo](https://img.shields.io/badge/Repository-Data--Structures--Visualizer-24292f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/dsviz/Data-Structures-Visualizer)
[![License](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](https://github.com/dsviz/Data-Structures-Visualizer/blob/main/LICENSE)
[![Contributors Welcome](https://img.shields.io/badge/Contributors-Welcome-f97316?style=for-the-badge&logo=opensourceinitiative&logoColor=white)](https://github.com/dsviz/Data-Structures-Visualizer/blob/main/CONTRIBUTING.md)

</div>

---

## What Is DSViz?

DSViz is a free, open-source, interactive web application that helps students and developers truly understand data structures and algorithms — not by reading about them, but by **watching them execute**, one step at a time.

Every algorithm in DSViz is broken down into discrete logical steps. You control the playback entirely:

- ▶️ **Play** through the algorithm at your chosen speed
- ⏸️ **Pause** at any moment to study the current state
- ⏮️ **Rewind** to any previous step
- ⏭️ **Step forward or backward** one decision at a time
- 🐢 **Slow it down** while learning, speed it up when reviewing

The visualization layer is completely separate from the algorithm logic — meaning what you see on screen maps directly and honestly to what the algorithm is actually doing.

---

## 🌐 Try It

**[dsviz.app](https://dsviz.app)** — no login required, runs entirely in the browser.

---

## 📚 What's Covered

<table>
  <thead>
    <tr>
      <th>Category</th>
      <th>Topics</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>🔢 Arrays</strong></td>
      <td>Linear Search, Binary Search, Insert, Remove, Reversal, Two Sum, Cycle Detection</td>
    </tr>
    <tr>
      <td><strong>🔗 Linked Lists</strong></td>
      <td>Singly · Doubly · Circular — Traversal, Insertion, Deletion, Reverse, Floyd's Cycle Detection, Merge, Palindrome Check, Intersection Point, Odd-Even Rearrangement</td>
    </tr>
    <tr>
      <td><strong>📚 Stacks</strong></td>
      <td>Push · Pop · Peek — Balanced Parentheses, Postfix Evaluator, Browser History Simulator, Reverse String</td>
    </tr>
    <tr>
      <td><strong>🚶 Queues</strong></td>
      <td>Enqueue · Dequeue · Peek — Binary Number Generator, Hot Potato Simulator</td>
    </tr>
    <tr>
      <td><strong>🌲 Trees</strong></td>
      <td>General · BST · AVL — Insert, Delete, Search, In/Pre/Post-order, BFS, Zig-Zag, LCA, Height, Diameter, Left/Right/Top/Bottom Views, Validate BST</td>
    </tr>
    <tr>
      <td><strong>🕸️ Graphs</strong></td>
      <td>Directed · Undirected · Weighted — BFS, DFS, Dijkstra, A*, Prim, Kruskal, Topological Sort, Ford-Fulkerson, Cycle Detection</td>
    </tr>
    <tr>
      <td><strong>🔀 Sorting</strong></td>
      <td>Bubble Sort, Selection Sort, Insertion Sort, Merge Sort, Quick Sort</td>
    </tr>
    <tr>
      <td><strong>🔁 Recursion</strong></td>
      <td>Fibonacci with live call stack visualization</td>
    </tr>
  </tbody>
</table>

---

## 🛠️ Tech Stack

<table>
  <thead>
    <tr>
      <th>Layer</th>
      <th>Technology</th>
      <th>Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="5"><strong>Frontend</strong></td>
      <td>React 18 + TypeScript 5.3</td>
      <td>Component architecture and type safety</td>
    </tr>
    <tr>
      <td>Vite 5.1</td>
      <td>Dev server and production build</td>
    </tr>
    <tr>
      <td>Tailwind CSS 3.4</td>
      <td>Utility-first styling</td>
    </tr>
    <tr>
      <td>Zustand</td>
      <td>Animation loop state management</td>
    </tr>
    <tr>
      <td>SVG + HTML Canvas</td>
      <td>Visualization rendering</td>
    </tr>
    <tr>
      <td rowspan="4"><strong>Backend</strong></td>
      <td>Node.js + Express</td>
      <td>HTTP API layer</td>
    </tr>
    <tr>
      <td>TypeScript</td>
      <td>Shared types across the stack</td>
    </tr>
    <tr>
      <td>Prisma ORM + PostgreSQL</td>
      <td>Type-safe database access</td>
    </tr>
    <tr>
      <td>Supabase</td>
      <td>Hosted Postgres + auth in production</td>
    </tr>
    <tr>
      <td><strong>Testing</strong></td>
      <td>Jest</td>
      <td>Backend unit tests with mocked Prisma</td>
    </tr>
    <tr>
      <td><strong>CI/CD</strong></td>
      <td>GitHub Actions</td>
      <td>Automated test and build pipeline</td>
    </tr>
  </tbody>
</table>

---

## 🏗️ Architecture in Brief

The core design principle is **separation of algorithm logic from rendering**.

```mermaid
flowchart LR
    User[User Browser] --> UI[React + Vite Frontend]

    subgraph Frontend
      UI --> Routes[Pages and Router]
      UI --> Stores[Zustand Stores]
      UI --> Hooks[Visualizer Hooks]
      Hooks --> Components[Visualizer Components]
      UI --> AIClient[AI Service Client]
      UI --> Auth[Supabase Auth and Profile]
    end

    AIClient --> API[Express AI Backend]
    API --> Providers[Gemini or Groq or OpenAI]

    Auth --> Supabase[(Supabase)]

    subgraph AI Flow
      Key[User API Key in localStorage] --> AIClient
      AIClient --> ChatEndpoint["/api/chat"]
      AIClient --> IntentEndpoint["/api/intent"]
      AIClient --> NarrateEndpoint["/api/narrate"]
    end
```

Every algorithm is a **pure function** — it takes input, returns a flat array of step objects, and never touches the DOM. Rewind is O(1): just decrement the step index. The animation engine is a single hook shared by every visualizer.

Read the full breakdown in the [Architecture wiki page](https://github.com/dsviz/Data-Structures-Visualizer/wiki/Architecture).

---

## 🚀 Quick Start

```bash
# Clone
git clone https://github.com/dsviz/Data-Structures-Visualizer.git
cd Data-Structures-Visualizer

# Install and run
npm install
npm run dev
```

Open `http://localhost:3000`. No backend required for core visualizations.

Full setup guide including the backend → [Getting Started](https://github.com/dsviz/Data-Structures-Visualizer/wiki/Getting-Started)

---

## 🗺️ Roadmap

| Status | Feature |
|---|---|
| ✅ | Array, Linked List, Stack, Queue visualizers |
| ✅ | Tree visualizer (General, BST, AVL) |
| ✅ | Graph visualizer (Directed, Undirected, Weighted) |
| ✅ | Sorting visualizer (5 algorithms) |
| ✅ | Recursion visualizer with call stack |
| ✅ | Backend API + authentication |
| ✅ | GitHub Actions CI pipeline |
| 🔲 | Code editor integration (highlight executing line) |
| 🔲 | Algorithm comparison mode (side by side) |
| 🔲 | Custom user input support |
| 🔲 | Hash table + Trie visualizers |
| 🔲 | More sorting algorithms (Heap, Radix, Counting) |
| 🔲 | Frontend test suite (Vitest) |
| 🔲 | LeetCode problem visualization mode |

---

## 🤝 Contributing

DSViz is actively looking for contributors. Whether you want to add a new algorithm, improve the UI, write tests, or fix a bug — all contributions are welcome.

**How to get started:**

1. Read the [Contributing Guide](https://github.com/dsviz/Data-Structures-Visualizer/blob/main/CONTRIBUTING.md)
2. Read [Adding a New Algorithm](https://github.com/dsviz/Data-Structures-Visualizer/wiki/Adding-a-New-Algorithm) if you're adding a visualizer
3. Browse [open issues](https://github.com/dsviz/Data-Structures-Visualizer/issues) for `good first issue` and `help wanted` tags
4. Fork → branch → PR against `main`

```bash
git checkout -b feature/your-feature-name
# make your changes
git commit -m "Add your feature"
git push origin feature/your-feature-name
# open a Pull Request
```

All contributors are expected to follow the [Code of Conduct](https://github.com/dsviz/Data-Structures-Visualizer/blob/main/CODE_OF_CONDUCT.md).

---

## 📖 Wiki

Full documentation lives in the [GitHub Wiki](https://github.com/dsviz/Data-Structures-Visualizer/wiki):

| Page | Description |
|---|---|
| [Home](https://github.com/dsviz/Data-Structures-Visualizer/wiki/Home) | Project overview and quick links |
| [Getting Started](https://github.com/dsviz/Data-Structures-Visualizer/wiki/Getting-Started) | Full installation and setup guide |
| [Architecture](https://github.com/dsviz/Data-Structures-Visualizer/wiki/Architecture) | System design and key decisions |
| [Project Structure](https://github.com/dsviz/Data-Structures-Visualizer/wiki/Project-Structure) | Directory map and folder responsibilities |
| [Data Structures](https://github.com/dsviz/Data-Structures-Visualizer/wiki/Data-Structures) | Every data structure and its supported operations |
| [Algorithms](https://github.com/dsviz/Data-Structures-Visualizer/wiki/Algorithms) | Sorting and advanced algorithms with complexity tables |
| [Adding a New Algorithm](https://github.com/dsviz/Data-Structures-Visualizer/wiki/Adding-a-New-Algorithm) | Step-by-step contributor guide |
| [API Reference](https://github.com/dsviz/Data-Structures-Visualizer/wiki/API-Reference) | Backend endpoints and auth flow |
| [Testing](https://github.com/dsviz/Data-Structures-Visualizer/wiki/Testing) | Running tests and writing new ones |
| [Deployment](https://github.com/dsviz/Data-Structures-Visualizer/wiki/Deployment) | Production setup and environment variables |
| [Roadmap](https://github.com/dsviz/Data-Structures-Visualizer/wiki/Roadmap) | What's done and what's planned |
| [Contributing](https://github.com/dsviz/Data-Structures-Visualizer/wiki/Contributing) | PR workflow and coding standards |
| [Code of Conduct](https://github.com/dsviz/Data-Structures-Visualizer/wiki/Code-of-Conduct) | Community guidelines |

---

## 📄 License

Released under the [MIT License](https://github.com/dsviz/Data-Structures-Visualizer/blob/main/LICENSE).
Free to use, modify, and distribute.

---

<div align="center">

Built with ❤️ for learners and developers

**[dsviz.app](https://dsviz.app)** &nbsp;·&nbsp;
**[Repository](https://github.com/dsviz/Data-Structures-Visualizer)** &nbsp;·&nbsp;
**[Wiki](https://github.com/dsviz/Data-Structures-Visualizer/wiki)** &nbsp;·&nbsp;
**[Issues](https://github.com/dsviz/Data-Structures-Visualizer/issues)** &nbsp;·&nbsp;
**[Contributing](https://github.com/dsviz/Data-Structures-Visualizer/blob/main/CONTRIBUTING.md)**

© 2026 DSViz · MIT License

</div>


