# Homelab Dashboard

## Goal
A web dashboard to manage a future homelab (AI assistant, cameras, storage, cloud gaming).
The hardware doesn't exist yet, so each module runs on mock data behind an adapter
interface and gets swapped for the real thing later.

## Stack
- Backend: Python + FastAPI (backend/)
- Frontend: React or Svelte (frontend/)

## Background
Private plans and notes are in ../homelab-context/. Read context/vision.md when you need them.

## Working rules
- Keep modules independent: each has a mock adapter and a real adapter.
- Never commit secrets; use .env (gitignored).
- Explain CLI and git commands briefly, since I'm learning them.
