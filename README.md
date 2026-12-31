# GATE CH PYQ & CBT Mock Simulator

- **Live (Render — Full Stack + MongoDB):** https://gate-ch.onrender.com/
- **Live (GitHub Pages — Guest Mode, always awake):** https://abhinavm71.github.io/gate-ch/
- **Repository:** https://github.com/AbhinavM71/gate-ch

A full-featured **GATE Chemical Engineering (CH)** Previous Year Question bank (**2007–2025**, 19 papers, **1,223 questions**) with a realistic TCS iON-style CBT Mock Exam simulator, subject-wise PYQ practice, cropped WebP question images for every question (including equations, tables, and diagrams), Light/Dark themes, and User ID/Password login backed by MongoDB Atlas (`GateCH`).

## Features
- **1,223 PYQs across 19 GATE CH Papers (2007–2025)** categorized across 10 canonical GATE Chemical Engineering subjects:
  - Process Calculations and Thermodynamics
  - General Aptitude
  - Chemical Reaction Engineering
  - Fluid Mechanics and Mechanical Operations
  - Heat Transfer
  - Engineering Mathematics
  - Mass Transfer
  - Instrumentation and Process Control
  - Chemical Technology
  - Plant Design and Economics
- **Crisp Cropped Question Images (`images/`)**: All 1,223 questions include lightweight grayscale WebP crops (~24 MB total) so formulas, integrals, P&IDs, and diagrams render faithfully with no external CDN required.
- **Official Answer Keys**: 413 embedded official answer keys extracted directly from the PDFs (2012, 2014, 2015 NAT, 2016, 2017, 2018, 2020), with automatic MCQ/MSQ/NAT grading and negative marking.
- **CBT Mock Test Simulator**: 180-minute official paper mocks or custom subject/count mocks with section switching (`GA` / `CH`), question palette, virtual scientific calculator, NAT keypad, Question Paper overview, Pause & Resume, and Light/Dark themes.
- **Works Out of the Box (Guest Mode)**: No login or database required—mock attempts, practice status, bookmarks, and filters persist automatically in `localStorage`.
- **Optional MongoDB & Google Sign-In**: Configure `.env` (from `.env.example`) to enable multi-device sync, accounts, Settings, and Admin panel.

## Quick Setup (Standalone JSON Mode)
```bash
python3 server.py
```
Open `http://127.0.0.1:8000/`.

## Optional Setup (With MongoDB Sync)
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Copy `.env.example` to `.env` and fill in `MONGODB_URI`, `MONGODB_DB_NAME=GateCH`, and `PORT`.
3. Seed MongoDB:
   ```bash
   python seed_mongo.py
   ```
4. Run the server:
   ```bash
   python server.py
   ```

## Deploy to Render
This repo includes `render.yaml` for one-click deployment on [Render](https://render.com/) (similar to `gate-cse.onrender.com`).

---
Inspired by [Vamp-Niklaus/gate-cse](https://github.com/Vamp-Niklaus/gate-cse).
