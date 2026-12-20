# ZhorikClient

Minecraft Fabric client for 1.21.4 / Java 21. The only module is Combat: KillAura and Target ESP.

## KillAura
- Toggle in the panel (Combat → KillAura) or with R.
- Range 1.0–3.0, FOV 30–360, target players/hostile, priority, crit jump assist.

## Target ESP
- After every KillAura hit, white glowing ghost strips orbit the target and rise along its body, then fade.
- Settings: strips, radius, duration, glow, spin. Each is a click-to-cycle row.

## Build
    cd AetherPanel-1.21.4
    gradle --no-daemon build
