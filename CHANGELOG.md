# Changelog

Playtest builds are published at [ZED-OTP/starfall-protocol-builds](https://github.com/ZED-OTP/starfall-protocol-builds/releases).

## 0.2.1 (2026-12-13)

Fixes and changes from the 0.2.0 playtest.

### New
- **Music that follows the fight.** A calm and an intense layer swap with how crowded things get, and the Conductor and the Forge-Mother each have their own boss track.
- **Menu sounds.** Buttons tick on hover, confirm on press, Esc plays a back sound and Deploy plays a launch stinger.
- **Dash and blink sounds** that you can hear over weapon fire.
- **App icon** for the Windows exe and the Mac app.
- **Borderless fullscreen by default.** Display settings have a Fullscreen switch, and F11 toggles it.

### Changes
- **Harder by default.** Standard had become a walk: the Orbital Yard has 50% more enemies, with 45% more health, hitting 40% harder and moving 8% faster. The Cinder Foundry, already the tougher one, gets about half that step. Every Threat tier is harder by the same amount.
- **Swarm events you can't miss.** Rings are now two or three enemies deep, stampedes come in four or five lines, and surges bring far more enemies. Event enemies are tougher and wear a red ring.
- **Weapon fusion is easier to find.** Get both weapons of a fusion to level 3 and the Fusion card shows up on your next level-up, every time. Weapon cards now say what they fuse with, and the missing half is offered more often.
- **Magnet** pulls every shard on the map toward you in a stream instead of collecting them instantly.
- **Bomb** is rarer, but now kills every regular enemy on screen and takes a quarter of the health of elites and bosses.
- **Objective markers stand out.** An off-screen objective gets a pulsing pointer on the screen edge with its glyph and distance, and in view it carries a name tag.
- **Directive screen reworked.** It has its own cards with the rule, when it applies and its cost, and two steps show where you are in the run. Active directives are listed beside the pause panel.

### Bug fixes
- Music no longer stops dead at loop points, when the boss arrives or at the end of a run.
- Supply caches open like a slot machine again: reels stop one by one on each upgraded item. Press confirm to skip.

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
