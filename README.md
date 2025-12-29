# 🧊 Fridge Vision RAG: Smart Fridge + Recipe Generator

Multimodal item recognition (webcam → ingredient label) + RAG-based recipe generation grounded on a recipe corpus.

This is a full-stack application that **simulates a smart fridge sensor**. Using your **webcam**, it detects items going **in and out of the fridge** and updates the **fridge inventory** accordingly.

Behind the scenes, the app captures a camera frame and uses a powerful **LLM** (Large Language Model) to identify the item shown. Based on user input (`Add` or `Delete`), the inventory is updated in **Firebase Firestore**. Additionally, it generates personalized recipes based on the user's preferences and fridge inventory using **recipe generation models**.

## 🧠 Overview (Tech Stack)

* **Vision LLM:** `LLaMA 3.2 Vision 11B` (via Replicate)
* **Retrieval (RAG):** FAISS top-k recipe retrieval
* **Embeddings:** `all-MiniLM-L6-v2` (SentenceTransformers)
* **Generator LLM:** `Mistral-7B-Instruct-v0.1` (personalized recipe generation)
* **Frontend:** Next.js + Tailwind + Material UI
* **Backend:** Flask (vision inference, Firestore updates, RAG + generation)
* **Database:** Firebase Firestore (stores fridge inventory)
* **Recipe Corpus:** FAISS index + metadata CSV (`recipe_faiss.index`, `recipe_metadata.csv`) loaded via `FAISS_PATH` and `RECIPE_METADATA_PATH`


## 👩‍💻 My Contributions

This project was originally developed as a team collaboration; bullets below reflect my contributions:

- Built the **RAG pipeline**: SentenceTransformers embeddings + FAISS indexing + top-k retrieval over a recipe corpus.
- Implemented **hybrid ranking** (semantic similarity + ingredient overlap + preference alignment) to improve relevance.
- Created a **prompted generation layer** (structured templates + hard constraints) using `Mistral-7B-Instruct`.
- Developed **data preprocessing** for the recipe dataset (cleaning + normalization + reduction for faster retrieval).
- Integrated **preference filters** (meal type, dietary needs, cuisine) into retrieval + generation flow.
- Supported **backend integration + end-to-end testing** for the `/recipe` generation workflow.


## 🌐 Web Pages

| Route | Description |
|-------|-------------|
| `/` | Landing page with introduction and description |
| `/fridge` | Live fridge simulation with webcam, item detection, and inventory tracking |
| `/recipe` | Generates personalized recipe based on preference and fridge inventory |

## ⚙️ Features

- ✅ Simulates a fridge sensor using your webcam
- ✅ Uses an **LLM to identify items visually**
- ✅ Captures frame when **Add** or **Delete** is clicked
- ✅ Dynamically **updates fridge inventory in Firebase Firestore**
- ✅ **Generates personalized recipes** based on fridge items and user preferences
- ✅ Clean UI built with Material UI + Tailwind
- ✅ Auto-refresh and status popups for detected items

## Prerequisites

- Python **3.12+** (tested on 3.12.3)
- Node.js **22+** (tested on 22.17.1) + npm 10+
- Browser with webcam support (recommended: Chrome)
- Replicate API token (vision model) — set in `flask-backend/.env`
- Hugging Face Hub token (Mistral generation) — set in `flask-backend/.env`
- Firebase service account JSON (Firestore access):
  - Download from Firebase Console → Project Settings → Service accounts → Generate new private key
  - Save it at: `flask-backend/key/fridge-app-d9238-firebase-adminsdk-<...>.json`
  - (Or update the path in `flask-backend/app.py` if your filename differs)

## 🛠️ Setup Guide

### Default Ports
- **Frontend (Next.js):** http://localhost:3000
- **Backend (Flask):** http://localhost:8000

### 🔌 Backend (Flask API)

1. `cd flask-backend`

2. Create a virtual environment:
   * **Mac/Linux**:
     ```bash
     python -m venv venv
     source venv/bin/activate
     ```
   * **Windows**:
     ```bash
     python -m venv venv
     venv\Scripts\activate
     ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Create a `.env` file and add the following variables:
   ```env
   REPLICATE_API_TOKEN=<Your Replicate API Token>
   HUGGINGFACE_HUB_TOKEN=<Your HuggingFace Hub API Token>
   FAISS_PATH=./scripts/recipe_faiss.index
   RECIPE_METADATA_PATH=./scripts/recipe_metadata.csv
   ```
Note: paths are relative to flask-backend/ (because .env lives there).

5. Run the Flask server:
   ```bash
   python app.py
   ```

### 💻 Frontend (Next.js)

1. `cd ts-frontend`

2. Install dependencies:
   ```bash
   npm i
   ```

3. Start the dev server:
   ```bash
   npm run dev
   ```
   Open http://localhost:3000 in your browser.

## 📂 Files to Add in `/scripts` Folder

Ensure that the following files are in the `flask-backend/scripts` folder for the backend to function properly:

* `recipe_faiss.index`: FAISS index file used for fast recipe searches based on the available fridge ingredients.
* `recipe_metadata.csv`: A CSV file containing metadata for all available recipes (e.g., ingredients, steps, tags).

These files are essential for the backend to search recipes based on your fridge items and preferences.

## 📸 Example Workflow

1. Go to `/fridge`
2. Your webcam activates
3. Hold an item in front of the camera
4. Click **Add** ➕ or **Delete** 🗑️
5. The LLM identifies the object (e.g., "Tofu")
6. The inventory is updated in Firebase Firestore

Once inventory is updated, go to `/recipe` to generate a personalized recipe based on your fridge items and dietary preferences.

## 📦 Technologies Used

* **React / Next.js**
* **Material UI**
* **Tailwind CSS**
* **Flask**
* **Firebase Firestore**
* **Replicate (LLM API)** for item detection
* **FAISS** for recipe search
* **Hugging Face (LLM)** for recipe generation

## 🧪 Credits

Built with ❤️ for a fridge that's smarter than your roommate.  
This project was originally developed as a team collaboration — special thanks to [@gohweihan1](https://github.com/gohweihan1) for the initial architecture and implementation.

---