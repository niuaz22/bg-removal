# BG Removal API (High Quality)

This is a background removal API based on `rembg` for high‑quality images.

Deploy on Render / Railway by using:

- Build command: `pip install -r requirements.txt`
- Start command: `uvicorn app:app --host 0.0.0.0 --port $PORT`

API endpoint:
- `POST /remove-bg` (image from body, returns transparent PNG)