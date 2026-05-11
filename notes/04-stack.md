# 04 — Dependency stack and language layers

## 1. Python runtime stack

`pyproject.toml` declares `requires-python = ">=3.12"`; the Dockerfile runs on `python:3.13-slim`. Build system is plain `setuptools` (no Poetry/Hatch); top-level `.py` modules are exposed via `tool.setuptools.py-modules` (`agency`, `swarm`, `helpers`, `config`, `onboard`, `server`).

Dependency groups:

| Group | Packages |
|---|---|
| Agents core | `agency-swarm[fastapi,jupyter,litellm]>=1.9.7` (pulls OpenAI Agents SDK + LiteLLM provider shim), `composio==0.8.0`, `composio-openai-agents==0.8.0` |
| Web / server | `fastapi`, `uvicorn`, `httpx` |
| CLI / UX | `questionary`, `rich`, `python-dotenv`, `pytz` |
| Data / analytics | `pandas`, `numpy`, `scipy`, `statsmodels`, `scikit-learn` |
| Visualisation (server-side) | `matplotlib`, `seaborn`, `plotly` |
| Office / docs | `openpyxl`, `xlrd`, `python-pptx`, `python-docx`, `pdf2image`, `markitdown[pptx]`, `defusedxml`, `beautifulsoup4`, `tinycss2`, `html2text`, `cairosvg`, `weasyprint` |
| Notebook | `jupyter`, `ipython`, `nbformat` |
| Media | `pillow`, `opencv-python-headless`, `moviepy<2`, `imageio-ffmpeg`, `google-genai`, `fal-client` |
| Browser automation | `playwright` |
| Dev | `pytest>=8.0.0` (the entirety of `requirements-dev.txt`) |

`requirements.txt` mirrors the runtime list; `pyproject.toml` is the source of truth.

## 2. JS layer

`package.json` is published as `@vrsen/openswarm` and ships a Node CLI shim (`bin/openswarm`) that downloads/launches a Go-style `agentswarm` binary from GitHub releases — it is the user-facing TUI launcher, not application code. JS runtime deps are narrow:

- `@vrsen/agentswarm` (the TUI binary wrapper)
- `dom-to-pptx`, `pptxgenjs` — used by `slides_agent/pptx/scripts/html2pptx.js` to convert rendered HTML slides into real `.pptx` files (Python-side `BuildPptxFromHtmlSlides` tool shells out to Node)
- `playwright` — headless Chromium for the HTML→PPTX render step
- `sharp` — image processing
- `react`, `react-dom`, `react-icons` — pulled in by `dom-to-pptx`'s rendering needs, not a frontend SPA
- `patch-package` (+ `patches/dom-to-pptx+1.1.5.patch`, ~6 MB) applied via `postinstall`

Scripts: only `postinstall` (apply patch, chmod the bin). Dev: `turbo`. **There is no web frontend.** The JS layer is (a) a thin CLI launcher for the standalone TUI binary and (b) a slide-export subprocess invoked by the Python `slides_agent`. FastAPI on `:8080` serves the agency over HTTP/SSE; humans interact via the downloaded TUI or raw API.

## 3. Build / packaging / runtime entry points

- Python entry: `python server.py` (FastAPI on `:8080`, registers `create_agency` from `swarm.py`).
- Console script: `openswarm = "run_utils:main"` (Python).
- npm bin: `openswarm` → `bin/openswarm` (Node) — downloads and execs the TUI binary, talks to the Python server.
- Container: `Dockerfile` (python:3.13-slim + Node + LibreOffice + Poppler + Playwright Chromium), orchestrated by `docker-compose.yml` exposing `:8080` with `./mnt` and `./uploads` volumes.

## 4. Pinning, version discipline, surprises

Pinning is loose (`>=` floors) except for `composio==0.8.0`/`composio-openai-agents==0.8.0` (hard pin) and `moviepy<2` (cap before a breaking major). No `uv.lock`/`poetry.lock`; reproducibility depends on `package-lock.json` for JS and Docker base image for Python. `patches/` contains four runtime monkey-patches against `agency_swarm` internals (dual-comms, file-attachment refs, IPython interpreter for Composio, UTF-8 file reads) plus the 6 MB `dom-to-pptx` source patch — this codebase actively forks upstream behaviour.

## 5. Keep / adapt / replace for Learnsmith

**Keep:** `agency-swarm` (or successor) as the agents framework if Learnsmith stays multi-agent; `python-dotenv`, `rich`, `httpx`, `pytest`. Keep `beautifulsoup4` + `html2text` + `tinycss2` for HTML output post-processing.

**Adapt:** `fastapi`/`uvicorn` only if you need a server; a one-shot CLI pipeline likely doesn't. Templating: pull in `jinja2` (not present here) for HTML assembly.

**Drop:** `composio*`, `slides_agent` toolchain (`python-pptx`, `pptxgenjs`, `dom-to-pptx`, `cairosvg`, `weasyprint`, `pdf2image`, LibreOffice/Poppler), `moviepy`, `fal-client`, `markitdown`, the entire JS layer (no TUI, no PPTX bridge), Composio pin, the patches dir. D3/Three.js belong in the emitted HTML artifact via CDN — no npm install needed in the build chain. `playwright` only matters if Learnsmith renders/screenshots its own output for QA.
