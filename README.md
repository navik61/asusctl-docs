# asusctl

Poznámky a dokumentace k `asusctl` / `asusd` (ovládání ASUS ROG notebooků,
hlavně podsvícení klávesnice Aura) mimo repo s nastavením notebooku. Žádný
spustitelný kód.

## Obsah
- `docs/asusctl-aura-devices.md` (+ `.en.md`) – přehled 140 modelů z
  `/usr/share/asusd/aura_support.ron` (třídy, režimy, zóny) a příkazy
  `asusctl aura`.
- `docs/asusctl-aura-ga403wm.md` (+ `.en.md`) – starší analýza Aura podpory
  GA403WM a HID reportu Fn+F4 (asusctl 6.3.8).

## Rychlé použití
    asusctl aura effect static -c ff0000
    asusctl aura effect rainbow-cycle --speed med
    asusctl aura effect --next-mode

## Související
- Záznam GA403WM do upstreamu: `~/Projects/asusctl-aura-ga403wm`
  (PR OpenGamingCollective/asusctl#494).
- Nastavení notebooku (override `asusd_user_ledmodes.ron`, `aura-key-watch`):
  `~/Projects/rog-zephyrus-g14-ga403wm-arch-niri`.
- Kopie přehledu zařízení: `~/Projects/HowTo/Arch/asusctl-aura-devices.md`
  (generovaná, ručně nesynchronizovaná).

## Řešení problémů (GA403WM)
- `--zone 1..4` → `NotSupported`: klávesnice má jednu zónu.
- `rainbow-wave` se nehýbe (statická žlutozelená): použít `rainbow-cycle`.
- `rainbow-cycle` vyžaduje `--speed`.
