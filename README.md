# Turing

Minimal optical-glass studio combining code inspection, real-time Python/PyTorch/C/C++ syntax checking, classic cryptography (Enigma M3, Turing Crib, Vigenère, Caesar), and PyTorch tensor execution.

## Structure
- `frontend/` — Next.js + React + TypeScript web app (`preview.html` runs standalone in any browser).
- `backend/` — FastAPI + PyTorch execution server (`POST /run`, `GET /health`) with `Dockerfile`.

## Run Backend Locally or Deploy (Hugging Face Spaces / Render / Railway)
```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000
```
> Note: Before exposing `/run` publicly, isolate execution inside a sandboxed container/VM (e.g. gVisor, Firecracker, or ephemeral worker) with strict CPU, memory, and network limits, and restrict `allow_origins` to your domain.

## Run Frontend
```bash
cd frontend
npm install
npm run dev
```
