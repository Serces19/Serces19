# Sergio Céspedes
### **Cloud Pipeline TD & AI Infrastructure Engineer**
*Optimizing distributed compute, serverless GPU pipelines, and intelligent automation systems for VFX & Creative Technology.*

---

## 🛠️ The Architecture Mindset
I operate at the convergence of **VFX pipelines, generative AI orchestration, and high-performance cloud infrastructure**. Rather than treating AI as an isolated black-box API, I build the systems that compile, deploy, and scale models inside hybrid production environments—connecting the creative DCC desktop (Foundry Nuke, ComfyUI) with serverless cloud infrastructure (AWS, serverless GPU clusters).

> **Core Philosophy:** Minimize creative latency through robust engineering. Elevate the artist pipeline from static files to dynamic semantic indexers and serverless rendering brokers.

---

## ⚡ Flagship Architectures

```mermaid
graph TD
    %% Colors & Styles
    classDef cloud fill:#0f172a,stroke:#38bdf8,stroke-width:2px,color:#fff;
    classDef dcc fill:#1e1b4b,stroke:#818cf8,stroke-width:2px,color:#fff;
    classDef ai fill:#022c22,stroke:#34d399,stroke-width:2px,color:#fff;
    classDef storage fill:#1c1917,stroke:#a8a29e,stroke-width:2px,color:#fff;

    %% Nodes
    A[Foundry Nuke DAG]:::dcc
    B[ComfyBridge Client]:::dcc
    C[Hybrid API Broker]:::cloud
    D[Serverless GPU Cluster - ComfyUI Cloud]:::ai
    E[Scope Search API]:::ai
    F[CLIP + FAISS Index]:::storage
    G[S3 Asset Bucket]:::cloud

    %% Connections
    A -->|Frame Pipe| B
    B -->|Payload Delivery| C
    C -->|Dynamic Scaling| D
    D -->|Processed Latents| A
    A -->|Asset Query| E
    E -->|Similarity Match| F
    F -->|Fetch Vector| G
    G -->|Stream Asset| A
```

---

## 🪐 Flagships

### 1. [ComfyBridge Cloud](https://github.com/Serces19/ComfyBridge_Cloud)
*Foundry Nuke to ComfyUI Cloud Orchestrator • Python, PySide, AWS, Serverless*
* **The Problem:** VFX artists cannot run massive generative AI models (Depth, Inpainting, Upscaling) locally due to VRAM limits.
* **The Solution:** A zero-config native Nuke node that compiles local frames, uploads to ComfyUI Cloud serverless runners, executes workflows, and streams latents directly back into the Nuke DAG in real-time.
* **Key Tech:** Nuke C++ SDK/Python API, multi-threaded REST payloads, cloud state machines.

### 2. [Scope Search](https://github.com/Serces19/scope-search)
*Semantic Asset Retrieval Pipeline • CLIP, FAISS, PyTorch, LoRA/PEFT*
* **The Problem:** Studios waste hundreds of hours manually searching for visual assets based on rigid, missing metadata tags.
* **The Solution:** A semantic media search engine that indexes assets using a fine-tuned CLIP encoder (via LoRA/PEFT for specific studio styles) and utilizes a GPU-accelerated FAISS index for sub-millisecond similarity lookups.
* **Key Tech:** PyTorch, HuggingFace, FAISS Vector DB, CLIP, Python.

### 3. [Nuke Render Queue](https://github.com/Serces19/nuke-render-queue)
*Desktop Render Queue & Subprocess Manager • Python, PyQt, Nuke SDK*
* **The Problem:** Rendering heavy Nuke comps freezes the main UI thread, interrupting compositors and causing untracked local queue failures.
* **The Solution:** An offline, multi-threaded render manager that schedules, logs, and processes `.nk` files via subprocess background workers, providing real-time telemetry and desktop alerts.
* **Key Tech:** PyQt/PySide, Python Subprocess, Nuke Command Line.

### 4. [Nuke Pipeline Manager](https://github.com/Serces19/nuke-pipeline-manager)
*Automated VFX Assembly & Production Sync • Python, SQL, Google Sheets API*
* **The Problem:** Manual scene setup and status updates lead to naming convention discrepancies and missing project files.
* **The Solution:** A structured manager that automates the setup of Nuke scripts, sets up resolution structures, handles database revisions, and updates sheets/SQL databases automatically upon write callbacks.
* **Key Tech:** Nuke API, SQLite, Google Sheets REST API.

---

## 🧬 Technical Specialties

* **Pipeline Engineering:** Foundry Nuke scripting, ComfyUI customized node architectures, custom C++ plugin compilation, asset resolution pipelines (USD, EXR).
* **AI & Compute Orchestration:** PyTorch, model quantization (GGUF, ExLlama), model fine-tuning (LoRA, PEFT), latent space interpolation, vector database tuning (FAISS, Chroma).
* **Cloud Infrastructure:** Serverless GPU orchestration, AWS (S3, Lambda, Fargate), hybrid compute workflows, secure webhook architecture.
* **Systems & UI:** PyQt / PySide desktop automation, multi-threaded background workers, subprocess management, C++ integration.

---

## 🔮 2026 Focus & Roadmap

* [ ] **Dynamic Latent Streaming:** Building an optimized protocol to stream live diffusion steps directly into the Nuke viewer cache (reducing feedback loops to < 500ms).
* [ ] **Distributed FAISS Pipelines:** Scaling semantic indices to multi-node hybrid networks capable of searching petabyte-scale studio vaults.
* [ ] **USD Scene Assembly:** Bridging generative AI layouts directly into USD (Universal Scene Description) pipeline components for Houdini and Maya.

---

## 📡 Get In Touch
* **Email:** sergioces19@gmail.com
* **GitHub:** [@Serces19](https://github.com/Serces19)
* **Focus Areas:** Let's discuss cloud TD architectures, hybrid GPU scaling, and AI-native creative pipelines.
