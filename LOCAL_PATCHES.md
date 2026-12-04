# Local patches (Andrei)

Copie locală a https://github.com/sandraschi/handbrakemcp, rulată în loc de arhiva main.zip.

- Bază upstream: commit b7874ece0c87b07cc57b4f0b48d7e832966b8587 (2026-12-02)
- Branch local: `local-patches`

## Modificări (services/handbrake.py, pyproject.toml, presets/)
1. Limita de dimensiune: 10 GB fix -> variabila de mediu `HANDBRAKE_MCP_MAX_FILE_SIZE_GB` (implicit 200).
2. Preset din fișier: presetul „Hardware Arhivare” e inclus în pachet (src/handbrake_mcp/presets/Hardware_Arhivare.json) și importat automat cu `--preset-import-file`;
   variabila `HANDBRAKE_MCP_PRESET_FILE` îl poate înlocui cu alt fișier.
3. Opțiuni CLI permise în plus: encoder-preset, vfr, crop-mode, auto-anamorphic, hdr-dynamic-metadata,
   audio-copy-mask, audio-fallback, mixdown, first-audio, subtitle-lang-list, first-subtitle, all-subtitles, markers.

4. Log HandBrake: stderr-ul (logul complet) și începutul transcriptului --json (setările efective ale jobului)
   se salvează în `<folder output>/.handbrake-logs/<nume>.log` și `<nume>.json.log`; stderr e citit în paralel
   (înainte rămânea în pipe și se pierdea la succes). Opțiuni noi permise: start-at, stop-at (pentru teste scurte).

## Actualizare din upstream
Compară commit-ul de bază cu ultimul commit de pe main; dacă s-a schimbat ceva, se aplică branch-ul
`local-patches` peste noul main (rebase) după ce discutăm modificările.
