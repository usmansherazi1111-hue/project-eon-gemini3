# ⏳ Project Eon: The Multimodal Time-Machine

> **Transforming modern urban landscapes into speculative historical realities using Gemini 3.**

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_svg)](YOUR_STREAMLIT_LINK_HERE)
[![GitHub License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

---

## 📖 Overview
Project Eon is an AI-powered architectural "time machine." It performs a forensic audit of a modern photo (e.g., Toronto Waterfront) and logically reconstructs it into a specific speculative era, such as **Industrial Rome** or **Solarpunk Maya**. 

Instead of simple "style transfer," Eon uses Gemini 3’s deep multimodal reasoning to understand urban infrastructure—turning streetcar tracks into aqueducts and glass condos into limestone ziggurats.

## 🏗️ Gemini 3 Integration
This project leverages the cutting-edge capabilities of the **Gemini 3** ecosystem to bridge the gap between image analysis and logical world-building.

### Core Features Used:
* **Gemini 3 Flash (Native Multimodal Reasoning):** This is the "Brain" of Project Eon. We use Flash to ingest image data and generate "Timeline Logic." It identifies structural anchors in the modern photo and maps them to historically plausible equivalents.
* **Nano Banana (Gemini 3 Pro Image):** The logical blueprints created by Flash are fed into the Nano Banana model to synthesize a high-fidelity 4K visual representation of the alternate reality.
* **High-Reasoning Thinking Levels:** We utilize Gemini 3’s improved instruction following to ensure that the generated architecture respects the physical geometry of the original source photo.

## 🛠️ Tech Stack
* **Language:** Python 3.10+
* **Framework:** Streamlit (Frontend & UI)
* **AI Models:** Gemini 3 Flash, Gemini 3 Pro Image (Nano Banana)
* **APIs:** Google GenAI SDK (2026 Edition)

## 🧩 Technical Challenges & Resilience

### 1. Handling Global API Capacity (503 Service Overload)
**Challenge:** During peak usage, the Gemini 3 Pro Image (Nano Banana) model occasionally returns a `503 Service Unavailable` error due to high global demand.
**Solution:** We implemented a **multi-tier fallback mechanism**. Instead of allowing the app to crash, the system catches the overload exception and prioritizes the **Gemini 3 Flash Reasoning** output. This ensures that the user still receives the high-intelligence architectural audit (the "Timeline Logic"), which is the core innovative value of the project, even when visual synthesis is throttled.

### 2. Native Multimodal Alignment
**Challenge:** Ensuring the AI "Time Machine" respects the original photo's geometry.
**Solution:** We utilized **Thinking Level: High** in our API configuration. This allows Gemini 3 to spend more "compute-time" internally mapping the modern structural anchors to their historical equivalents before generating the final text and image prompts, preventing "hallucinated" layouts that don't match the source image.

## 📸 Case Study: Solarpunk Maya
**Input:** A modern photo of Queens Quay West, Toronto.
**Gemini 3 Logic:** > "The streetcar tracks serve as the foundation for a central turquoise canal (cenote-inspired aqueduct), while the glass towers are reshaped into stepped pyramids with vertical milpas."

## 🚀 Getting Started

1. **Clone the repo:**
   ```bash
   git clone [https://github.com/YOUR_USERNAME/project-eon.git](https://github.com/usmansherazi1111-hue/project-eon.git)
