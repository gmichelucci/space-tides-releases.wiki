# 📝 Patch Notes & Changelog

This page tracks significant updates, game balance tweaks, and feature drops for Space Tides.

---

### [v0.1.56] — Pre-Login Update Enforcer & Offline Mode Lock
* **Pre-Login Update Prompt**: Update check now triggers strictly before login so gameplay and menus are never interrupted with unexpected popups.
* **Main Menu Clean Up**: Removed lingering update badge buttons from the main menu.
* **Offline-Only Protection**: Players who defer an update can still access offline modes (Vs. AI, Deck Builder, Implants, Store), while online matchmaking is locked until the game is restarted and updated.

---

### [v0.1.55] — Quantum Warhead 5x, Nexus Overhaul & 8 New Implants
* **Gorgon Dreadfront Lv3 Perk**: Reflects 25% of damage taken directly back to attacker at any range.
* **Quantum Warhead Buff**: Damage multiplied by 5x with 100% mitigation penetration and standard ship death explosion VFX.
* **Nexus Faction 1.2x Buff**: Shield capacity and direct damage multiplied by 1.2x across all 15 Nexus vessels.
* **Orbital Plasma Beam**: Thermal beam now strictly damages hostile warships, bypassing Citadels and Turrets.
* **Sentry Protocol Renamed**: Renamed to Overcharge Protocol with updated combat notifications.
* **Archer Balancing**: Reduced hull armor slightly for tactical brawler counter-play.
* **Hyper-Focal Lens**: Range implant bonus now applies unconditionally to all ships.
* **8 New Implants**: Expanded module roster to 32 implants across all 4 slots.
* **Passive Regen Nerf & Buff Icon Fix**: Nerfed regenerative composite and prevented passive implants from displaying in-combat buff symbols.
* **Kamikaze Polish**: Removed AoE tooltip text and scaled impact damage with kamikaze ship's max health.

---

### [v0.1.54] — In-App Mobile Auto-Patching & Delta Patch System
* **In-App Mobile Patch Downloader**: Updates on Android now download with an integrated progress bar directly inside the APK without opening the browser.
* **Lightweight Delta Updates**: PC launcher and mobile now download only what changed (~500 KB delta patch) instead of re-downloading the entire ~200 MB game.
* **Fast Engine Patch Mounting**: Runtime .pck overlay system seamlessly loads differential patches on game start on both Desktop and Mobile.
* **Windows Desktop Launcher Sync**: Launcher extracts delta patch to local game directory instantly.

---

### [v0.1.42] — Cyberpunk Terminal & Performance Boost
* **Cyber-Grid Shader**: Upgraded login and terminal screen with animated matrix grid shaders.
* **Supabase Cloud Sync**: Integrated secure pilot registration, guest quick-play mode, and authenticated store transactions.
* **Launcher Enhancements**: Added automated integrity check to prevent corrupted downloads.
* **Engine Optimizations**: Strict static typing applied to critical battle loops in Godot 4 GDScript for smooth framerates during large fleet skirmishes.

---

### [v0.1.0] — Initial Web Alpha & Architecture Overhaul
* Public alpha web release deployed to [Itch.io](https://v0idgames.itch.io/space-tides).
* Initial fleet builder and automated tactical battle testing arena.
* Basic Outland and Solaris ship archetypes introduced.
