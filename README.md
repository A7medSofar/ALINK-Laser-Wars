# ALINK Laser Wars — Prototype 0.1

Early Android project scaffold for a local-network multiplayer lobby.

## Included
- Arabic starter screen
- Player nickname and red/green team selection
- Host room over local Wi-Fi
- UDP room discovery and basic TCP join handshake
- No cloud service or internet dependency at runtime

## Not implemented yet
- Camera preview and human pose/person tracking
- Reliable player-to-person visual identity matching
- Shot ray-casting, hit validation, health synchronization, game rounds
- Production-grade multiplayer protocol, reconnects, host migration and security

## Build
The GitHub Actions workflow expects this ZIP to be uploaded to the repository root as `ALINK_Laser_Wars_Prototype_0.1.zip`. Create `.github/workflows/build-apk.yml` in GitHub and paste the workflow from the project ZIP's `.github/workflows/build-apk.yml` file. Then run it from Actions.

All phones must be on the same Wi-Fi network. Disable AP/client isolation on the router. Some routers block broadcast discovery; a manual IP join screen will be needed in that case.

This is an early test project, not a finished game. Test the lobby on two phones before adding camera tracking.
