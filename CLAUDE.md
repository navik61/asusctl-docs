# CLAUDE.md – kontext

## Účel
Dokumentace k asusctl/asusd (Aura podsvícení) mimo repo s nastavením
notebooku. Jen texty, nic se nespouští. Vzniklo 2026-12-06 přesunem z
`~/Projects/rog-zephyrus-g14-ga403wm-arch-niri/docs/`.

## Klíčové soubory a cesty
- `docs/asusctl-aura-devices*.md` – přehled modelů + příkazy (cs+en).
- `docs/asusctl-aura-ga403wm*.md` – starší GA403WM analýza (cs+en).
- Související repa: `~/Projects/asusctl-aura-ga403wm` (upstream záznam, PR
  #494), `~/Projects/rog-zephyrus-g14-ga403wm-arch-niri` (override
  `system/etc/asusd/asusd_user_ledmodes.ron`).
- HowTo verze přehledu (generovaná): `~/Projects/HowTo/Arch/
  asusctl-aura-devices.md` – upravovat zvlášť.
- Kopie README: `~/Projects/HowTo/asusctl.md`.
- Git: `~/Projects/asusctl` → veřejné repo
  https://github.com/navik61/asusctl-docs (větev `main`). Pozor: fork
  `navik61/asusctl` je upstream, ne tohle.

## Záludnosti
- GA403WM = jedna zóna: `asusctl aura effect --zone N` → NotSupported;
  surové `5d b3` zóny řadič ignoruje; per-key `5d bc` (odhad paketů)
  klávesnici zhasl, nepotvrzeno → efekty bez `--zone`, `rainbow-cycle`
  chce `--speed`. Obnova: `asusctl aura effect rainbow-cycle --speed med`.
- `rainbow-wave` na GA403WM nehýbe (statická žlutozelená, všechny směry i
  rychlosti; asusd bez chyby) → používat `rainbow-cycle --speed med`.
- Oficiálně (rog.asus.com G14 2025 spec, GA403WM-QS048X/QS049X) je
  klávesnice „Backlit Chiclet Keyboard 1-Zone RGB“ → per-key ani zóny
  nehledat (ověřeno 2026-12-06).
- `laser`, `stars`, `rain`, `ripple`, `comet`, `flash`, `highlight` na
  GA403WM → NotSupported (v `basic_modes` jsou jen Static, Breathe,
  RainbowCycle, RainbowWave, Pulse).
- `breathe` bere `--colour` a `--colour2` (ne `-c`/`-C`/`--color`); `-c` je
  jen u `static`.
- Popisy modelů v přehledu jsou z paměti, orientační.
- Soubory v rog repu odkazovaly na tyto docs → po přesunu odkazy odstraněny,
  `tipy-a-problemy*.md` míří na GitHub repo asusctl-aura-ga403wm.

## Stav
- Git, pushnuto na `origin/main` (asusctl-docs). 1 zóna potvrzena i oficiálně
  (2026-12-06), zapsáno do `docs/asusctl-aura-devices*.md` + poznámka o
  RainbowWave ve starých `asusctl-aura-ga403wm*.md`. Další krok: rozhodnout, zda
  staré GA403WM texty zaktualizovat na asusctl 6.5 nebo smazat.
