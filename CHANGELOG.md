# Changelog

Playtest builds are published at [ZED-OTP/starfall-protocol-builds](https://github.com/ZED-OTP/starfall-protocol-builds/releases).

## 0.2.0 (2026-12-13)

The biggest update so far: a second class, a second destination and a lot more to do in every run.

### New
- **Specter class.** It's fast and fragile, and it hunts elites. Its kit:
  - Blink: two charges, and you vanish for a moment so enemies go for the spot you left.
  - Ricochet Knife: hits a close enemy and bounces to the next.
  - Last Rite Volley ultimate: marks the toughest enemies and shoots through them.
  - Focus passive: crits fill it, and at full Focus your next volley is a sure crit.

  Pick your class beside Deploy in the hub.
- **Cinder Foundry destination.** It opens after your first extraction, and you pick it on the Deploy screen. You fight the Cinderborn:
  - Cinderlings that leave burning ground.
  - Spitters that lob fire.
  - Sappers that mine your path.
  - Ironbacks you have to flank.
  - The Forge-Mother boss, who lights the furnaces around you and floods the map with Cinderlings.

  Furnaces across the map vent fire on their own, so keep moving.
- **Swarm events:** closing rings, stampede lanes and darkness surges (more enemies, more XP).
- **Overtime:** after the boss, stay to fight an escalating swarm for a Cipher Cache every 2 minutes, or step into the extraction zone to leave.
- **Protocols and Threat:** after your first extraction, Deploy opens a panel of optional run modifiers. More Threat means extra Cipher Caches on extraction, and each extraction raises your cap.
- **Challenges** unlock 8 weapons on a new save (older saves keep every weapon).
- **New incursions:** Escort the Core and Purge the Nest join Hold the Beacon.
- **Map shrines:** a Relay calls an elite for loot, a Calibration shrine gives +25% damage if you stand still, and an Altar trades health for Scrap.
- **Directives:** pick one run-shaping rule at the start, and another when the mid-run echo elite dies.
- **Research:** every run earns Data Shards (more for extracting). Spend them in the hub on small permanent bonuses (up to +10%), an extra reroll or banish, and a bigger pickup radius.
- **Accessibility and feel settings:** screen shake, hit flash, effect opacity, optional damage numbers, and rebindable Dash, Ultimate and Move keys.

### Changed
- The whole interface was rebuilt on one consistent design system: HUD, level-up cards, caches, hub, archive, settings and run summary.
- New music: a main theme for the hub and a new gameplay loop.
- The Driftline armor 4-piece now casts your class's melee.

### Under the hood
- Headless tests and Windows / macOS builds run on every change, including a launch test on a real Mac.
