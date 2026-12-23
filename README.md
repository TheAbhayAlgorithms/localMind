# localMind

100% offline, local-first AI code generator powered by Google Gemma via Ollama / llama.cpp.

## Key Features

- **Zero Network Egress**: Runs inference strictly on-device with local models.
- **AST Syntax Validation**: Validates generated code with Tree-Sitter before returning output.
- **Offline Code Editor**: Built-in Monaco editor frontend with sandboxed execution support.
- **One-Command Lifecycle**: `Makefile`, `start.sh`, `stop.sh`, and `docker-compose.yml` for local setup.

## Tech Stack

- **Backend**: FastAPI (Python), Ollama / llama.cpp, Tree-Sitter
- **Frontend**: React, Monaco Editor
- **Orchestration**: `Makefile`, Docker Compose

## Prerequisites

- Python 3.10+, Node.js & npm, and Ollama (or Docker)

## Installation & Running

```bash
git clone https://github.com/TheAbhayAlgorithms/localMind.git
cd localMind
cp .env.example .env
make start
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000). To stop services, run `./stop.sh` (or `make stop` if defined in `Makefile`).

## Environment Variables

See `.env.example` for model, port, and runtime configuration variables.

## Folder Structure

```text
.
├── backend/            # FastAPI server, Gemma/Ollama integration, AST validation
├── frontend/           # React + Monaco Editor UI
├── bin/                # Local helper binaries
├── scripts/            # Setup and utility scripts
├── Makefile            # Start/build targets
├── docker-compose.yml  # Containerized local stack
├── start.sh / stop.sh  # Start and stop scripts
└── .env.example        # Environment variable template
```

## Design Decisions & Known Limitations

- **Local-only inference**: Requires local hardware capable of running quantized Google Gemma weights.

## Contributing

1. Fork the repository and create a feature branch.
2. Test changes locally before opening a pull request.
