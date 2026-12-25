# VEXORIS

VEXORIS is a robotics telemetry replay prototype for investigating what happened around a failure. It gives engineers a browser workspace for inspecting recorded signals together instead of switching between separate logs and viewers.

## What it supports

- A simulated telemetry stream for exploring the interface without a recording.
- Local recording uploads, timeline playback, and topic filtering.
- A Three.js viewport and camera overlay for inspecting streamed telemetry.
- PDF audit report export from the playback workspace.

The Next.js interface connects to a Python FastAPI engine over HTTP and WebSockets. Recording support depends on the messages and topics the parser recognizes.

## Run locally

Install Node.js and Python, then start the engine from the repository root:

```sh
python -m venv .venv
python -m pip install -r engine/requirements.txt
python -m uvicorn main:app --app-dir engine --host 127.0.0.1 --port 8000
```

Activate the virtual environment before installing the requirements. In a second terminal, run:

```sh
npm ci
npm run dev
```

Open http://localhost:3000 to try the simulation, then upload a supported recording to inspect your own data.

## Deployment status

The frontend currently connects to a loopback engine. A hosted version requires a reachable HTTPS/WSS engine and a deployment configuration for its origins. The local prototype accepts uploads without authentication, so keep its engine on loopback while using this setup.
