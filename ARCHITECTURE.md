# ARCHITECTURE — speech-mcp

## Deep Modules — Mikrofon → speech-engine (STT)

Der Hauptflow nimmt über ALSA vom USB-Mikrofon auf, schickt das Audio an die speech-engine (`POST :8770/transcribe`, der eine STT-Client des Hauses, pma#209) und gibt den Text zurück. Text-to-Speech ist seit 2026-12-24 entfernt (maintenance#19, der Endpoint antwortete nicht mehr). Ein Einstieg: `server.py` (MCP stdio); die HTTP-Kopie `http_server.py` ist seit 2026-11-30 entfernt (pma#483 W5). Registry-Absicht: `dormant` (`~/repos/monitor-mcp/registry.yaml`). Jede Innenleben-Zelle ist datei:zeile und muss per grep -n treffen.

## Flow

> Stand 2026-12-24 15:15 · geprüft gegen den Code dieses Commits · NG-Bullseye/maintenance#19

**Sequenz** (MCP: `server.py:119 async def call_tool`)

| # | Modul | Eingang | Ausgang | Bedingung | Stellschraube | Innenleben |
|---|---|---|---|---|---|---|
| 1 | Aufnahme | Mikrofon | WAV in `RECORD_DIR` | ≤ 30 s | `MIC_DEVICE`, `MAX_RECORD_SECONDS` | `server.py:225 async def _record_sync` |
| 2 | Transkription | Audio-Datei | Text | — | `SPEECH_ENGINE_URL` | `server.py:242 async def _transcribe_file` |

**Parallel**

| Modul | Eingang | Ausgang | Bedingung | Stellschraube | Innenleben |
|---|---|---|---|---|---|
| Telegram-Voice | `file_id` | Text | — | — | `server.py:295 async def _handle_transcribe_telegram` |

## Schnittstellen

- Konfiguration nur über Env (`.env.example`).

## Standard: Deep Modules + Flow

Kanon: `~/repos/speech-engine/ARCHITECTURE.md` § Standard (R1–R5).

<!-- services:begin -->
## Aktive Services

> Stand 2026-12-29 00:14 · generiert von `~/repos/maintenance/bin/repo_inventory.py` (Skill `repo-inventar`), nicht von Hand editieren

| Art | Name | Wofür | Zustand | Zuletzt benutzt |
|---|---|---|---|---|
| mcp | `speech` | MCP-Server `speech` (stdio) | registriert | — |

<!-- services:end -->
