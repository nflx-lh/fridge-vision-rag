# Fridge Vision RAG — AI-Powered Meal Decision Support

> A multimodal AI prototype that identifies fridge contents via webcam, maintains a live ingredient inventory, and generates personalized recipe suggestions using a retrieval-augmented generation (RAG) pipeline.

**[Watch the demo on YouTube](https://youtu.be/1sPbwOcPELw)**

---

## Overview

Fridge Vision RAG is an end-to-end AI product prototype addressing two common friction points: not knowing what is in your fridge, and not knowing what you can realistically cook with it.

A user points their webcam at a food item; a vision-enabled LLM identifies it and updates a live cloud inventory. When ready to cook, the user specifies dietary preferences and the system retrieves relevant recipes from a curated corpus, re-ranks them using a hybrid scoring model, and generates a personalized recipe grounded in available ingredients — delivered through a clean, three-page user interface.

---

## Why This Project Matters

Daily meal planning is a high-frequency decision problem affecting dietary habits, food waste, and household efficiency. Most recipe tools assume the user already knows what they have. This system instead makes the fridge the starting point.

The architecture pattern — combining real-time user context, structured retrieval, and constrained generation — reflects a broader class of applied AI problems where outputs must adapt to live inputs and user preferences, such as recommendation systems, context-aware assistants, and operational decision-support tools.

---

## Problem and Decision Context

**The core friction:**
People often do not act on what is already available in their fridge. Translating raw ingredients into a meal that fits personal preferences requires effort, leading to repeated meals or unnecessary takeout.

**The decision gap:**
The challenge is not access to recipes, but bridging the gap between *current inventory* and *what can realistically be prepared*. This system closes that gap by using real-time inventory as the foundation for personalized recipe generation.

---

## Solution Overview

The system connects four stages into a continuous workflow:

1. **See** — A vision-enabled LLM identifies items from a webcam without requiring manual entry
2. **Track** — Items are stored in a live cloud inventory that persists across sessions
3. **Retrieve** — A pre-indexed recipe corpus is queried using inventory and user preferences
4. **Generate** — A generative LLM produces a recipe constrained to available ingredients and user-defined preferences

The frontend presents this through a structured three-page experience: landing, inventory management, and recipe generation.

---

## Key Capabilities

* **Webcam-based item detection** — identifies food items from live camera input without structured entry
* **Real-time inventory tracking** — Firebase Firestore persists and updates ingredient counts
* **RAG-based retrieval** — FAISS enables fast semantic search over a curated recipe corpus
* **Hybrid re-ranking** — combines ingredient availability, preference alignment, and semantic similarity
* **Constrained generation** — ensures recipes only use available ingredients and match user preferences
* **Structured outputs** — recipes are parsed into ingredients, instructions, and a nutritional note
* **User interface** — interactive workflow with inventory tracking and preference selection

---

## System Workflow

```
User holds item in front of webcam
        ↓
Frontend captures frame → sends to backend
        ↓
Vision LLM identifies item
        ↓
Item written to Firebase Firestore inventory
        ↓
User selects preferences (meal type, diet, cuisine)
        ↓
Inventory + preferences form RAG query
        ↓
FAISS retrieves top candidate recipes
        ↓
Hybrid re-ranking selects best match
        ↓
Mistral-7B generates constrained recipe
        ↓
Output parsed and rendered in UI
```

---

## Architecture

| Layer      | Component                    | Role                          |
| ---------- | ---------------------------- | ----------------------------- |
| UI         | Next.js frontend             | User interaction and workflow |
| API        | Flask                        | Request orchestration         |
| Vision     | LLaMA 3.2 Vision (Replicate) | Item identification           |
| Storage    | Firebase Firestore           | Inventory persistence         |
| Retrieval  | FAISS + SentenceTransformers | Recipe search                 |
| Generation | Mistral-7B                   | Recipe generation             |

### Design Considerations

* **RAG over fine-tuning** — allows flexible updates to the recipe corpus without retraining
* **Hybrid ranking** — prioritizes ingredient availability to ensure practical results
* **Structured prompting** — enforces usable, consistent outputs
* **Cloud-backed state** — ensures inventory persists beyond a single session

---

## Tech Stack

| Layer      | Technology                        |
| ---------- | --------------------------------- |
| Frontend   | Next.js, TypeScript, Tailwind CSS |
| Backend    | Python, Flask                     |
| Vision     | LLaMA 3.2 Vision (Replicate API)  |
| Retrieval  | FAISS, SentenceTransformers       |
| Generation | Mistral-7B (HuggingFace)          |
| Database   | Firebase Firestore                |

---

## Demo

**[Watch the full demo →](https://youtu.be/1sPbwOcPELw)**

The demo walks through the end-to-end user flow: detecting items with the webcam, updating the live inventory, selecting preferences, and generating a recipe grounded in available ingredients.

---

## Repository Structure

```text
fridge-vision-rag/
├── flask-backend/
├── ts-frontend/
└── README.md
```

---

## Setup (Local)

**Prerequisites:**

* Python 3.12+
* Node.js 22+
* API credentials (Replicate, HuggingFace)
* Firebase service account JSON

Create `.env`:

```env
REPLICATE_API_TOKEN=...
HUGGINGFACE_HUB_TOKEN=...
FIREBASE_CREDENTIALS_PATH=...
FAISS_PATH=...
RECIPE_METADATA_PATH=...
```

> Note: The FAISS index and recipe metadata files are not included in the public repository and must be added locally for the recipe retrieval flow to run end-to-end.

Run backend:

```bash
cd flask-backend
pip install -r requirements.txt
python app.py
```

Run frontend:

```bash
cd ts-frontend
npm install
npm run dev
```

Open `http://localhost:3000` in your browser once both services are running.

---

## Current Limitations

* Local-only deployment
* Missing runtime artifacts for full reproducibility
* No automated test suite

---

## Future Improvements

* Cloud deployment (Vercel / containerized backend)
* Data pipeline for rebuilding FAISS index
* Evaluation framework for recommendation quality
* Multi-user support with authentication
* Streaming generation output
* Expanded preference modeling

---

## Team Context and Contributions

This project was developed as a team collaboration, with the contributions below reflecting my individual ownership areas:

**Individual contributions:**

* RAG pipeline design and implementation
* Hybrid ranking logic
* LLM prompt design and response parsing
* Dataset preprocessing
* Backend integration for recipe workflow

---

## What This Project Demonstrates

* **Problem-first thinking** — starting from a real user decision rather than model capability
* **Applied AI design** — combining retrieval, ranking, and generation into a usable workflow
* **System integration** — connecting vision, storage, retrieval, and generation components
* **User-focused output design** — structuring model outputs for practical consumption
* **Clear architecture** — modular system with defined responsibilities across layers
* **Execution** — working application with frontend, backend, and demo