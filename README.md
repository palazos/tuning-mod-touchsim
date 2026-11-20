# tuning-mod-touchsim

Winlator Tuning **Touch Screen Simulation** module (Modularization Context v3).

## Dual purpose

1. **Development / sync** — Kotlin implementation of absolute touch-to-pointer for strategy games.
2. **On-demand install** — users install `touchsim-module.zip` from GitHub Releases via **Tuning Modules**.

## Installable package (`touchsim-module.zip`)

```
module.json
runtime.jar          # classes.dex (TouchSimSession, TouchSimSidebar, plugin)
```

No native libraries. Layout IDs (`LLTouchSim`, switches, SeekBar) stay in the product APK; the module attaches via `findViewById` when installed.

Package version stays **0.1.0** unless the product explicitly bumps it.

## Product wiring

- Catalog id: `touchsim`
- Install path: `files/tuning-modules/touchsim/`
- APK keeps SPI (`touchsim-api`) and `TouchSimBridge` only
