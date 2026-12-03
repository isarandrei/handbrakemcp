# Local patches (Andrei)

Copie locală a https://github.com/sandraschi/handbrakemcp, rulată în loc de arhiva main.zip.

- Bază upstream: commit b7874ece0c87b07cc57b4f0b48d7e832966b8587 (2026-12-02)
- Branch local: `local-patches`

## Modificări (doar src/handbrake_mcp/services/handbrake.py)
1. Limita de dimensiune: 10 GB fix -> variabila de mediu `HANDBRAKE_MCP_MAX_FILE_SIZE_GB` (implicit 200).
2. Preset din fișier: variabila `HANDBRAKE_MCP_PRESET_FILE` -> se adaugă `--preset-import-file` la listarea presetelor
   și la fiecare conversie (presetul „Hardware Arhivare” din local/Hardware_Arhivare.json).
3. Opțiuni CLI permise în plus: encoder-preset, vfr, crop-mode, auto-anamorphic, hdr-dynamic-metadata,
   audio-copy-mask, audio-fallback, mixdown, first-audio, subtitle-lang-list, first-subtitle, all-subtitles, markers.

## Actualizare din upstream
Compară commit-ul de bază cu ultimul commit de pe main; dacă s-a schimbat ceva, se aplică branch-ul
`local-patches` peste noul main (rebase) după ce discutăm modificările.
