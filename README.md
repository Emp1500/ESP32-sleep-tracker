# Sleep Tracker Dashboard 🌙

A premium, glassmorphic editorial web application designed for tracking daily sleep metrics, detailed biometric analysis, and real-time sleep paralysis detection.

![Sleep Tracker Dashboard](https://img.shields.io/badge/Status-Active-brightgreen)
![Tech Stack](https://img.shields.io/badge/Stack-HTML5%20%7C%20TailwindCSS%20%7C%20Vanilla%20JS-blue)

## 🚀 Overview
This repository contains the frontend single-page application (SPA) for a next-generation Sleep Tracker. Designed with a high-end, dark-mode aesthetic, it visualizes complex neural rhythms, sleep stages, and real-time ESP32 biometric streams.

## 🧠 Development Workflow & Methodology
To achieve a rapid, highly aesthetic result while maintaining clean architecture, I designed a hybrid development workflow that combines advanced AI orchestration with precise manual engineering:

### AI Orchestration (Stitch + Antigravity MCP)
To accelerate the initial scaffolding, I established an AI-augmented pipeline:
- **MCP Server Integration**: I connected the **Stitch** Model Context Protocol (MCP) server directly with the **Antigravity** engine.
- **Generative Scaffolding**: By feeding the agent highly detailed architectural blueprints and design tokens, I orchestrated the AI to generate the foundational HTML layouts and configure the complex Tailwind CSS styling ecosystem.

### 🛠️ My Manual Engineering & Contributions
While AI provided the structural foundation, the transition from "generated code" to a premium, production-level interface required extensive manual intervention and specialized coding:
- **UI/UX Refinement & Alignment**: Manually hand-coded the intricate DOM structure modifications, guaranteeing pixel-perfect grid alignments, responsive behaviors across mobile/desktop, and perfect glassmorphic overlay transitions.
- **Logic & Routing**: I hand-coded the vanilla JavaScript SPA routing logic that powers the seamless, instantaneous transitions between the Home, Dashboard, Analytics, and Paralysis views.
- **Data Visualization**: I manually authored and tuned the complex inline SVG radial progress circles and continuous line-graph simulations, aggressively using `stroke-dasharray` and CSS keyframes for data representation.

## ⚙️ Tech Stack
- **Structure**: HTML5 (Semantic elements)
- **Styling**: Tailwind CSS (Custom themes, custom colors, dark mode overrides)
- **Interactivity**: Vanilla JavaScript (Zero bloated frameworks)
- **Typography & Assets**: Google Fonts (Manrope, Inter) & Material Symbols Outlined

## 💡 How to Run Locally
Because this project utilizes zero heavy dependencies and relies on pure Vanilla JS and CDN-based Tailwind, running it requires no build step!

1. Clone the repository:
   ```bash
   git clone https://github.com/Emp1500/ESP32-sleep-tracker.git
   ```
2. Start a local server (e.g., using Python):
   ```bash
   cd ESP32-sleep-tracker
   python -m http.server 8080
   ```
3. Open your browser to `http://localhost:8080`.
