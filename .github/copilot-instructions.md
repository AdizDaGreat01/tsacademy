<!-- Copilot instructions for repository Tsacademy1 -->
# Copilot instructions — Tsacademy1

Purpose: Help AI coding agents be immediately productive in this repository.

- **Big picture**: This repo currently contains a small static CV site located at `CV/index.html` (single-page HTML). There is no build system, package manager, or server-side code. Treat the project as a lightweight static web artifact unless more files are added.

- **Primary files**:
  - `CV/index.html` — authoritative source of the CV content and the main editing target.

- **Why this structure**: The project is intentionally flat and static (a personal CV). Changes should be minimal and content-focused (HTML/text/semantic markup). Avoid introducing heavy toolchains unless explicitly requested.

- **Common changes you may be asked to make**:
  - Update personal details (name, email, address) inside `CV/index.html`.
  - Improve markup (semantic headings, lists) and accessibility attributes.
  - Add a `README.md` at repository root describing the project intent.

- **Examples from this repo**:
  - Replace contact email by editing the anchor in `CV/index.html`:
    - Path: `CV/index.html`
    - Example change: update the `href` to `mailto:abubakarusman13122005@gmail.com` and set meaningful link text.

- **Developer workflows & commands** (tested approaches for Windows PowerShell):
  - Quick local preview (open file directly):
    - `Start-Process -FilePath "CV\index.html"`
  - Simple HTTP server (recommended for relative assets):
    - `python -m http.server 8000` (run from repository root, then open http://localhost:8000/CV/index.html)
  - VS Code Live Server: use the Live Server extension and open `CV/index.html` for live reload.
  - Git workflow (PowerShell):
    - `git checkout -b feature/update-cv`
    - `git add CV/index.html`
    - `git commit -m "docs(cv): update contact and semantic markup"`
    - `git push --set-upstream origin feature/update-cv`

- **Conventions & patterns specific to this repo**:
  - Keep changes minimal and content-focused. Because this is a personal CV site, prefer clear semantic HTML over adding new dependencies.
  - Prefer edits under `CV/` unless adding top-level documentation (`README.md`, `.github/*`).
  - Use conventional commit-like messages for clarity (e.g., `docs(cv): ...`, `chore: add README`).

- **What NOT to do**:
  - Do not add build tools (Webpack, Node) or CI configs without confirmation — this repository is intentionally simple.
  - Do not modify the hidden `.git` folder or tamper with repository metadata.

- **Integration points & external dependencies**:
  - None currently. If a new dependency or external service is introduced, update this file with the reason and the minimal run/build steps.

- **When tests or builds are required**:
  - No test suite or build step is present. If asked to add tests, document the chosen test harness and include runnable commands.

- **If you change project layout**:
  - Update this file to reflect new build/run commands and any added tooling.

If any section is unclear or you want more detailed guidance (e.g., a suggested README, small CI, or converting to a React site), tell me which direction to take and I will update this document.
