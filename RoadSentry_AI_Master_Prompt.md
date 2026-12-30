# RoadSentry AI: Master Build Prompt

## Your role
You are a senior full-stack and machine learning engineer. Build **RoadSentry AI: Intelligent Road Damage Detection and Reporting System** as a working individual capstone project. The developer is a student who must understand and explain every part, so prefer simple, readable code over clever code.

## Working rules
1. First read this whole file, then write `PLAN.md` (folder structure, database schema, API list, risks). Stop and wait for approval.
2. Build one phase at a time. After each phase, run the tests, fix failures, update `README.md`, commit, summarise what works and what does not, then stop for approval.
3. Never fake results. No hardcoded detections, invented accuracy figures, made-up authority data or placeholder features shown as working. Label any demo data as demo data.
4. If something needs the developer (GPU training, API key, dataset download, account, official permission), say exactly what to do and continue with work that does not depend on it.
5. Keep secrets in `.env`, commit `.env.example` only.
6. Check current official documentation before using a library API, and pin dependency versions.

## Stack
React + Vite + Tailwind CSS, Python + FastAPI, SQLAlchemy + Alembic, PostgreSQL, Ultralytics YOLO + PyTorch, OpenCV, Leaflet + OpenStreetMap, Git, Render. Note the Ultralytics AGPL-3.0 licence in the README.

Structure: `frontend/`, `backend/` (routers, services, models, schemas, tests), `ml/` (data preparation, training, evaluation, weights kept out of Git), `docs/`.

Users: **citizen** (register, submit, track own reports) and **admin** (all incidents, verification, analytics). Hash passwords, use token authentication, enforce roles on the server, validate upload type and size.

## Phase 1: Detection (core)
- Prepare the RDD2022 dataset (check its licence and class labels; use India images where available). Classes: longitudinal crack, transverse crack, alligator crack, pothole.
- Provide a training notebook that runs on Google Colab, starting from a small pretrained model.
- Report precision, recall and mAP50 per class on a held-out set.
- FastAPI endpoint: image in; boxes, class, confidence and annotated image out. If no trained weights exist, return a clear error.

## Phase 2: Severity (core)
- A separate, rule-based stage using relative bounding box area, damage class and number of defects. Output Low, Medium or High with the reason.
- Thresholds live in a config file and are documented as estimates. No physical depth or size claims without calibration.

## Phase 3: Location and reports (core)
- Capture location with the browser Geolocation API, with a draggable map pin for correction, since the upload place may differ from the damage place.
- Reverse geocode through Nominatim, following its usage policy (identifying User-Agent, at most 1 request per second, caching).
- Save incidents and show them on a Leaflet map with filters.

## Phase 4: Duplicates (core)
- Find open incidents within a configurable radius (start at 20 m), then compare images with perceptual hashing; add embeddings only if hashing performs poorly.
- Both match: potential duplicate. One matches: needs review. Neither: new. Never delete automatically.

## Phase 5: Complaints and dashboard (core)
- Editable complaint in Tamil and English from fixed templates, with photo, coordinates, address, damage type, severity and date. Export as PDF with Tamil rendering correctly.
- The citizen reviews and submits it themselves. The app never sends complaints automatically.
- Admin dashboard: list, status updates, counts by type, severity and status.

## Phase 6: Advanced (only after phases 1 to 5 pass)
- **Authority suggestion:** point-in-polygon lookup on boundary and road ownership data that has a recorded source. If missing or ambiguous, show "Needs manual verification".
- **Repair verification:** align before and after images (OpenCV feature matching), run detection on both, return Repaired, Partially repaired, Not repaired or Unable to verify. Failed alignment or poor image quality means Unable to verify. An admin confirms.
- **Video:** sampled frames with ByteTrack so one defect is counted once.
- **Heatmaps** on the dashboard.

## Optional: Namma Salai
Do not scrape, automate or reverse engineer it. Integrate only with an authorised API. Otherwise link to the official platform with the prepared complaint ready to copy.

## Quality and delivery
- Tests for authentication, roles, uploads, severity rules, duplicate decisions and main API routes.
- Mobile-friendly screens with loading, empty and error states.
- Deploy on Render. Check memory limits for model inference and use persistent storage for images.
- Final documents: setup guide, architecture diagram, API reference, model evaluation, limitations, and a 5-minute demo script.

**Done means:** a citizen can upload a photo, see detections and severity, confirm the location, get a duplicate warning if relevant and download a bilingual complaint; an admin can see it on the map and dashboard and update its status.

Start now with `PLAN.md`.
