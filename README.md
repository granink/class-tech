> [English version] · [Français](./README.fr.md)

# Class-Tech

Intelligent technical diagnostics, starting with phones and then expanding to PCs, powered by an AI model (LLM).

![Class-Tech banner](docs/img/banniere.png)

Class-Tech helps users understand what is wrong with a device: users describe the problem in their own words, and the AI guides them through the diagnosis step by step. The project starts with phones and will later expand to PCs.

> Note: this repository is under construction. The AI pipeline (the `backend/` directory) is planned for workstream B, and the interface (the `frontend/` directory) will come in a later phase.

## Prerequisites

> ⏳ TO BE FINALIZED after workstream B (draft below, to be checked against the actual code).

Draft, inspired by the classinus-backend source repository:

- A recent version of Python with `pip`
- An API key for at least one AI model provider
- A Supabase database (project URL and key)

## Quick start

> ⏳ TO BE FINALIZED after workstream B (draft below, to be checked against the actual code).

```bash
cd backend
pip install -r requirements.txt
uvicorn api.main:app --reload
```

Then open the interactive API documentation in your browser.

![Startup diagram](docs/img/schema-demarrage.png)

## Essential environment variables

> ⏳ TO BE FINALIZED after workstream B (draft below, to be checked against the actual code).

| Variable | Purpose |
| --- | --- |
| AI model API key | Allows the backend to call the model |
| Supabase project URL | Database address |
| Supabase key | Database access |

The exact names will be confirmed once the workstream B code is in place.

## Production at a glance

> ⏳ TO BE FINALIZED after workstream B.

Planned approach: the same backend runs in production with production keys, behind HTTPS. Deployment details (platform and commands) will be documented here once workstream B provides its deployment method, if applicable.

![Architecture diagram](docs/img/schema-architecture.png)

## Repository structure

> ⏳ TO BE FINALIZED after workstreams A and B. Draft based on the empty structure verified on 28/10/2026:

```text
class-tech/
├── backend/      AI pipeline: api/, core/, connexions/, indexers/, migrations/, scripts/, tests/
├── frontend/     interface (later phase, empty for now)
├── docs/         one file per project step, plus visuals in docs/img/
├── MUSE.md       working rules for this repository
└── README.md     this file
```

## Contributing

The project is new, and contribution rules have not yet been written. For now: read `MUSE.md` before making any change, touch only what has been requested, and never guess when in doubt.

## License

⏳ To be specified by Bourama: no license has been chosen for this repository yet.

## Place in the Classinus ecosystem

State on 7 December 2026. All repositories listed here are under `github.com/granink`. Some code and workflows still use the former owner name `petitboura`; GitHub redirects those addresses to `granink` (checked on 7 December 2026). Only what is written in the repositories is stated here: where a role or a link is not documented, the table says so.

**This repository:** Intelligent technical diagnostics, starting with phones and then PCs, powered by an AI model. Its README states that the repository is under construction.

| Repository | Role | Links with the others |
|---|---|---|
| `classinus-frontend` | The Classinus interface (Next.js 14, React 18, TypeScript). The same code base is used for the website, the Android and iOS apps (Capacitor) and the Windows app (Electron). | Calls `classinus-backend` (variable `NEXT_PUBLIC_API_URL`) and Supabase. Its workflow `ota.yml` publishes the Android over-the-air updates in `classinus-updates` on each push to `main`. Its workflow `publier-pc.yml` publishes the Windows installers in `classinus-updates-pc` when a `pc-vX.Y.Z` tag is pushed, and fetches `class-tech` to embed the phone relay in the installer. |
| `classinus-backend` | The FastAPI API behind Classinus: AI engines, tools, document processing and MCP services. It also contains the sealed-box service (`boites_service`) used for code execution and the browser tool. | Used by `classinus-frontend`, by `maame-frontend` and by `thonny-classinus`. The Thonny-specific instructions given to the AI live here, in `core/consignes_thonny.txt`. |
| `classinus-mobile` | Historical reference: the original native Android (Kotlin) and iOS (Swift) projects. Most capabilities were migrated to Capacitor plugins in `classinus-frontend` (status recorded on 26 August 2026). The code does not prove that a feature is deployed today. | Its capabilities now live mostly in `classinus-frontend`. |
| `classinus-updates` | Serves the over-the-air updates of the Android app: a `latest.json` file and one `bundle.zip` release per version. It contains no source code. | Filled automatically by the workflow `ota.yml` of `classinus-frontend`. Independent from `classinus-updates-pc`. Nothing is edited by hand here. |
| `classinus-updates-pc` | Hosts the Windows installers of the Classinus PC app (`Classinus-Setup-X.Y.Z.exe`) and the description files read by electron-updater. It contains no source code. | Filled automatically by the workflow `publier-pc.yml` of `classinus-frontend`. Independent from `classinus-updates`. Nothing is edited by hand here. |
| `thonny-classinus` | A Thonny plugin that adds a Classinus panel to the right of the editor, so a student can ask Classinus about their code and errors. | Talks to the Classinus server (`CLASSINUS_BACKEND_URL`) and to the sign-in service (`CLASSINUS_SUPABASE_URL`). The server adds the Thonny instructions itself (`core/consignes_thonny.txt` in `classinus-backend`). |
| `class-tech` | Intelligent technical diagnostics, starting with phones and then PCs, powered by an AI model. Its README states that the repository is under construction. | The workflow `publier-pc.yml` of `classinus-frontend` fetches this repository and runs its `relais/construire_exe.py` script to embed the phone relay in the Windows installer. Its other links with Classinus are not documented yet. |
| `maame-frontend` | Maame, a voice assistant in Bambara (installable web app) served at maame.classinus.com. It was split from `classinus-frontend` on 6 December 2026. | Uses `classinus-backend` and the Supabase project of Classinus. Its chat components are copies of those of `classinus-frontend`, so a fix made there does not arrive here by itself. |
| classinus-docs (private) | Private repository for the internal documentation of Classinus: work registers, session notes, archived originals and the migration inventory. Not readable by the public. | Receives the internal documents moved out of the repositories above. |
| classinus-update (without the final s) | A fork of `classinus-updates`. Its role is not documented. | Unknown. |
| the four `-ancien-fork` repositories | Forks of `classinus-backend`, `classinus-frontend`, `classinus-updates` and `thonny-classinus`, described in the migration inventory as historical snapshots. Their current use is not documented. | Unknown. |

