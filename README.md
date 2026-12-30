# ai-skills

Sammlung von Agent-Skills für OpenCode und VS Code (GitHub Copilot / Agent
Skills Standard).

## Struktur

```
opencode/skills/<skill-name>/    # Variante für OpenCode
vscode/skills/<skill-name>/      # Variante für VS Code (Agent Skills Standard)
```

Jeder Skill ist ein eigenständiges Verzeichnis mit `SKILL.md`, Skripten und
Assets.

## Enthaltene Skills

### `local-container-pentest`

Strukturierter, nicht-destruktiver Pentest gegen eine lokal containerisierte
Anwendung in einem isolierten Testnetz:

1. Labor per Docker/Podman Compose starten (`up-lab.sh`)
2. Deterministische, read-only Recon-/Web-/Static-Checks ausführen
   (`run-checks.sh`)
3. Findings bewerten und Report mit PoC und Remediation schreiben
4. Labor sauber abbauen (`tear-down.sh`)

**Sicherheitsgrenzen:** Nur `localhost` und private Netze; `guard.py` lehnt
andere Ziele ab. Veröffentlichte Ports müssen an Loopback gebunden sein.
Keine Exploits, keine Schreibzugriffe, kein Brute-Force, keine DoS-Aktionen.
Nur für freigegebene lokale Testziele verwenden.

**Voraussetzungen:** Linux/macOS/WSL/Git Bash, `bash`, `python3`, `curl`,
Docker oder Podman mit Compose. Optional: `nmap`, `nuclei`, `openssl`, `gosec`,
`npm`.

## Installation

### OpenCode

Skill-Verzeichnis kopieren:

```bash
# Persönlich (alle Projekte)
cp -r opencode/skills/local-container-pentest ~/.config/opencode/skills/

# Oder pro Projekt
mkdir -p .opencode/skills
cp -r opencode/skills/local-container-pentest .opencode/skills/
```

### VS Code

Die VS-Code-Variante nutzt das Agent-Skills-Standardformat mit angepasstem
Frontmatter und portablen Skriptpfaden (`$SKILL_DIR`).

```bash
# Persönlich (alle Workspaces, Copilot)
mkdir -p ~/.copilot/skills
cp -r vscode/skills/local-container-pentest ~/.copilot/skills/

# Oder pro Projekt
mkdir -p .github/skills
cp -r vscode/skills/local-container-pentest .github/skills/
```

Hinweis: Die Skripte benötigen eine Bash-Umgebung. Unter Windows in WSL oder
Git Bash ausführen.

## Verwendung

Nach dem Kopieren in einer neuen Session den Skill in der Skill-Liste prüfen
und z. B. schreiben:

> Starte einen lokalen Pentest gegen das Docker-Labor in
> `./docker-compose.pentest.yml`, Ziel `http://127.0.0.1:8080`.

Der Skill führt durch Laborstart, Checks, Report (`./pentest-reports/<run-id>/`)
und Teardown. Details stehen in der jeweiligen `SKILL.md`.
