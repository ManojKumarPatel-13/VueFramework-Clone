# 🛠️ VueFramework Clone

A mini, architectural reconstruction of the **Vue.js core framework internals** built from the ground up in pure vanilla JavaScript. This project breaks down the "magic" of modern front-end frameworks by explicitly implementing the three primary pillars of a declarative runtime engine: a reactive reactivity system, an abstract template compiler, and an optimized update scheduler loop.

This repository serves as an advanced deep-dive exercise into JavaScript engine patterns, metaprogramming interfaces, and Virtual DOM synchronization mechanics.

---

## 🚀 Architectural Core & Engine Pillars

The internal framework architecture is structured into four highly decoupled, specialized engine layers inside the `core/` directory:

* **The Observer Engine (`observer.js`):** The beating heart of the reactivity pipeline. It leverages modern JavaScript metaprogramming interfaces (`Proxy` or `Object.defineProperty`) to intercept object mutations, dynamically track dependencies (`Dep`), and notify subscriber watchers (`Watcher`) when active states change.
* **The Template Compiler (`compiler.js`):** Parses standard HTML DOM template structures and text interpolations (e.g., `{{ variable }}`). It transforms declarative directive syntaxes into executable render functions, matching state nodes directly to live DOM text leaves.
* **The Batching Scheduler (`scheduler.js`):** Optimizes performance by preventing immediate, back-and-forth DOM writes. When multiple reactive states change simultaneously, the scheduler intercepts the update tasks and batches them into a single microtask queue pass, ensuring fluid rendering loops.
* **The Root Bootstrapper (`main.js`):** The central framework entry orchestrator. It instantiates the core application context, initializes the reactivity observer on raw state data objects, and triggers the initial compiler parsing pass against the root DOM mounting node.

---

## 📂 Project Architecture Blueprint

```text
└── VueFramework/
    ├── 📂 core/
    │   ├── 📄 compiler.js     # Dom template parser and directive engine
    │   ├── 📄 main.js         # Framework application mounting and lifecycle bootstrapper
    │   ├── 📄 observer.js     # Proxy-driven reactivity and dependency tracking hub
    │   └── 📄 scheduler.js    # Microtask queue task-batching pipeline
    │
    ├── 📄 index.html          # Declarative application template container
    └── 📄 style.css           # Core viewport presentation styles