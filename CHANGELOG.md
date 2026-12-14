# Changelog

Playtest builds are published at [ZED-OTP/starfall-protocol-builds](https://github.com/ZED-OTP/starfall-protocol-builds/releases).

## 0.3.2 (2026-12-14)

An art pass on the things you look at most: the gun icons, the two operatives and the smallest enemies.

### New
- **A walk cycle for both operatives.** Bulwark and Specter step while they move instead of sliding across the floor.

### Changes
- **All 26 weapon icons are redrawn.** They are shaded as solid objects instead of flat shapes, fill their frame, and each has one feature that sets it apart at a glance: the Revolver's drum, the LMG's box magazine and carry handle, the Hailstorm's drum. Ascended and fused weapons look like a bigger version of what they grew from.
- **Bulwark and Specter are redrawn.** Bulwark is wider and squarer with heavy pauldrons. Specter is a slim hooded figure with a trailing scarf and no longer a blob.
- **Ten enemies are redrawn** to be easier to tell apart when they are small, which matters most on a phone: Shardling, Lenskeeper, Chorister, Burster, Slagheap, Sapper, Spitter, Mote, Drifter and Fragment. The Spitter has an open glowing maw and a back plate so it no longer looks like a Burster.

### Bug fixes
- No bug fixes in this patch.

## 0.3.1 (2026-12-14)

A fix for the touch controls from the first playtest on a phone.

### New
- Nothing new in this patch.

### Changes
- **The movement stick stays put.** It still appears where your thumb lands, but it no longer slides along when the thumb drags past its edge. The knob stops at the rim, and you keep moving at full speed in the direction of your thumb, however far it strays.

### Bug fixes
- The movement stick drifted across the screen during a run, which made small movements hard to control.

## 0.3.0 (2026-12-14)

The first Android build. Starfall Protocol now runs on phones and tablets with touch controls, next to the Windows and macOS builds.

### New
- **Android build.** `StarfallProtocol-android.apk` installs on 64-bit Android phones and tablets. It plays in landscape and fills the whole screen. This is a first test build: feedback on how it feels and runs on your phone is very welcome.
- **Touch controls.** Put your left thumb anywhere on the left half of the screen and a stick appears under it. Dash and the ultimate are two large buttons under the right thumb, showing the same cooldown and charge as on PC, and a pause button sits beside the timer.
- **Touch menus.** Every screen works by tapping: level-up cards, supply caches, the hub, settings. The run summary closes on a tap, the Archive list scrolls by dragging, and a tap on a weapon in the top left shows what it does. Hints name the gesture instead of a key.
- **A phone layout for runs.** The world and the in-run HUD are drawn about a fifth larger on a phone, and health moves to the bottom centre so your thumbs never cover it.
- **The Android back button** closes whatever is open, or pauses a run. Leaving the app pauses the run and saves.
- **Performance readout** in Display settings on Android: shows the frame rate and how many enemies and shots are alive.
- A controller connected to the phone works as on PC; the touch controls step aside while you use it.

### Changes
- Touch laptops get the same touch controls the moment you touch the screen, and the keyboard HUD returns on the next key press.
- Phones draw at 60 frames per second even on faster screens, to keep heat and battery use down.
- The game log is now written on every platform.

### Bug fixes
- None this time: this build is about the Android version.

## 0.2.2 (2026-12-14)

A big content and feel update: a third destination with its own faction, new enemies and events, deeper builds, and a full pass on how weapons look, hit and sound.

### New
- **Shattered Meridian, a third destination**, home of the Unmoored. They play tricks with position: Drifters blink to your far side, Fragments circle and dive, Riftguards split when killed. The Surveyor is its mini-boss and the Cartographer its boss, who floods the arena, collapses the ground around you and folds across the map. It opens after your first extraction.
- **Three more enemies.** Bursters (Cinder Foundry) run at you and blow up unless you kill them first. Slagheaps (Cinder Foundry) break into three Cinderlings. Sharpeyes (Orbital Yard) keep their distance and snipe along a red aiming line.
- **Elite affixes.** From 2:30, a regular enemy can show up as a mini-elite with an outline and an icon: Molten leaves fire behind it, Charged discharges where it dies, Rimed slows you nearby. They have four times the health, pay five times the XP and can drop a pickup.
- **Provocation spires.** A new shrine: hold it for a Rare Supply cache now, and more affixed enemies for the rest of the run.
- **Formation events.** A wall that sweeps the arena with two gaps to find, a pincer from both sides, and passers that cross in single file and get away unless you shoot them down.
- **Dash augments.** The dash has a slot for one of three: Ember Trail burns your dash path, Cryo Burst freezes where you land, Mine Drop leaves a mine where you started.
- **Reaction mods** for two-element builds: Thermal Shock (Ember + Cryo), Conductive Frost (Volt + Cryo) and Arc Ignition (Ember + Volt).
- **Tally mods** that pay for spreading a status: Pyre Tally, Frost Tally and Shatter Point.
- **Capstones.** A third tier above ascensions and fusions: get two specific mods to level 3 and a capstone card appears, with a strong effect and a drawback.
- **Weapon tags and set bonuses.** Every weapon is Ballistic, Energy, Explosive or Deployable. Two, three or four of a tag give those weapons a bonus, shown on the HUD.
- **Overclocks.** The six common guns get a two-card choice at level 10 and again at 20 that changes how they behave, each at a cost.
- **Firing loops for the SMG, Hailstorm, LMG and beams.** They hold one continuous sound while they fire instead of ticking many times a second, and the LMG rises in pitch as it spins up.
- **Camera zoom** in Display settings: 100%, 125% or 150%.
- **Kills leave something behind.** Enemies burst into debris in their own colour and leave a faint stain on the floor for a few seconds. Elites and bosses burst bigger, and so does anything killed by a hit far stronger than it needed.
- **Guns flash and kick.** Every shot has a two-frame muzzle flash shaped by its weapon (a dot for pistols, a fan for shotguns and launchers, a spike for rifles and snipers, a ring for the Charge Projector), and the weapon in your hand kicks back with each shot.
- **Shots push enemies back** a little: a lot for the Revolver and the snipers, barely at all for the SMG. Blasts push outwards. Elites, bosses and nests don't budge.
- **Impact sparks** where a shot hits an enemy or dies on wreckage, and a larger amber star with its own sound on a crit, so crits read with damage numbers off.
- **A beat of stillness** on elite and boss kills and on heavy hits to you. It follows Screen shake: at 0% it is off.
- **A power-spike moment** on an ascension or fusion: time dips for a third of a second and a ring in the weapon's colour bursts from you.

### Changes
- **Every weapon has its own sprite in your hand** (22 new), and ascended and fused weapons look bigger and fancier than their base.
- **Shots have a shape per weapon class**: streaks, pellets, slugs, tracers and arrows instead of one round dot.
- **Red means danger.** Enemy shots, mines and enemy fire are all one magenta-red, so they never look like your own effects.
- **Enemy warnings always draw on top.** Lunge lanes, ring spawn marks and boss beams can no longer be hidden under your own blasts and beams. Sapper mines show their blast ring while arming.
- **Explosions have weight**: a white flash, the ring, fireballs that cool to smoke, and a scorch mark. Ember drifts up, Volt forks and jitters, Cryo shatters into shards.
- **Beams and blades.** Beams flare at the muzzle and splash where they hit; the Sweep Blade leaves a crescent smear across its arc.
- **Enemies feel alive**: they bob, squash when hit and face you. You stand on a faint ring so you are easier to find in a crowd.
- **Shards** hop back before flying to you, and each one in a quick streak sounds a note higher.
- **A breather after each peak.** Spawns ease off for a few seconds after a ring, a stampede or an elite kill.
- **Cleaner sound in big fights.** Effects go through a compressor so stacked shots and blasts don't clip or bury the music, and repeated shots vary more in pitch.
- **Crits, the Ricochet Knife and Last Rite Volley** have recorded sounds in place of placeholder beeps.

### Bug fixes
- Many sounds were close to silent: the Longbow, Launcher, mortars and beams when firing, hits on enemies, taking damage, mines, shard and health pickups, and some loot reveals. They now play at their intended level, and the SMG and Scattergun are louder.
- Two element tags on one card (two-element fusions) no longer overlap.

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
