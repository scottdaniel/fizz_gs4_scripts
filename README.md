# fizz_gs4_scripts
Ruby scripts for Lich5 for the game known as Gemstone 4

This is the `scripts/custom` folder of a Lich5 GemStone IV install. This README is the map: what each
script is for, which character it belongs to, and how it plugs into [Bigshot](#bigshot-integration) and which ones are published to the Lich public repo.

- [Naming conventions](#naming-conventions)
- [1. Character-specific scripts](#1-character-specific-scripts) — Brayis, Felixopedes, Fizzleworth, Fizzlestiks, Picko, Salvi
- [2. General scripts by category](#2-general-scripts-by-category) — Hunting, Gems, Utility, Magic, Profession Guild, Quest, Events
- [3. Bigshot integration](#bigshot-integration)
- [Shared settings and outside dependencies](#shared-settings-and-outside-dependencies)
- [Published scripts and share candidates](#published-scripts-and-share-candidates)
- [Adding a new script](#adding-a-new-script)

## Naming conventions

| Pattern | Meaning |
|---|---|
| `Charname-suffix.lic` | Belongs to one character (the prefix is the in-game name, e.g. `Salvi-prep.lic`). Capitalized, regular hyphen. Module names drop the hyphen and CamelCase (`SalviPrep`). |
| `Felix-*.lic`, `Htrow-*.lic` | Short prefixes by request, for Felixopedes and Htrowelzzif. `fizzdusk` finds arena scripts as `#{Char.name}-duskattack`, so a duskattack script for either must use the full name (Felixopedes already does). |
| `fizzsomething.lic` (lowercase) | Forks being developed for public release to the GemStone IV community (`fizzfuse` is already published; see [Published scripts](#published-scripts-and-share-candidates)). Their `;command` names, header metadata and the `UserVars.fizzdusk` settings namespace are public API, so **don't rename them** to match the character pattern. |
| Anything else | Utilities named for what they do (`buyitems`, `sellgem`, `orb_check`, ...). A few were named by hand on purpose (`tackle-bot`, `bard-bot`, `charge_me_up_scotty`, `orb_check`); leave those alone. |

Standard per-character suffixes:

| Suffix | Role |
|---|---|
| `-attack*` | Bigshot hunting-command routine (see [Bigshot integration](#bigshot-integration)) |
| `-duskattack` | Duskruin arena attack routine, loaded by `fizzdusk` as `#{Char.name}-duskattack` (the name is required) |
| `-prep` | Gear up before a hunt: stop the town music (`playsongs`), clear hands, scroll buffs for casters, then the rubs last (any whose spell is already up is skipped, and the 3 s pause only follows a rub that actually ran; the cube and orb last only minutes), ready weapon, start `eloot_guard` |
| `-prerest` | Chores chained before resting, in a fixed order (see [Rest-chain scripts](#5-rest-chain-scripts)): unmapped-room check, herbs, sell loot with the eloot helpers, bounty, shopping, waggle, quit-on-schedule, then `playsongs` if you're at the keyboard |
| `-disarmguard` | Always-on watcher that goes after a weapon knocked out of your hand mid-hunt (see [Fizzlestiks](#fizzlestiks-bard)) |
| `-rest` | Position weapons for resting |

## 1. Character-specific scripts

Bigshot column: **cmd** = goes in a bigshot hunting-commands list, **companion** = always-on watcher that
pauses/steers bigshot, **config** = reads bigshot's profile settings, **-** = no bigshot link.

### Brayis (Warrior)

| Script | What it does | Bigshot |
|---|---|---|
| `Brayis-attack.lic` | Stamina-gated `cman tackle`, then a plain attack; falls back to plain attack when stamina is low or the creature can't be knocked down. One decision per call. Won't fight bare-fisted: with both hands empty (disarmed) it prints a DISARMED banner and sets bigshot's rest flag. | cmd |
| `tackle-bot.lic` | Standalone group-hunt loop: tackles any living, un-prone NPC in the room while someone else's bigshot runs the hunt. Same stamina gate as `Brayis-attack`. Start/stop by hand. | reads resting room |
| `Brayis-prep.lic` | Warrior version of `Fizzleworth-prep`: clear hands, rub items, ready the katana two-handed. If `ready weapon` leaves both hands empty it stops bigshot rather than let him walk out unarmed. | - |
| `Brayis-prerest.lic` | Warrior version of `Salvi-prerest`: `unlost`, eherbs, `eloot_guard`, `diskwait`, `stow_the_shiny sell`, `unburden`, buyitems (the `timequit` and `undead_bounty` lines are commented out). | - |

### Felixopedes (Empath)

| Script | What it does | Bigshot |
|---|---|---|
| `Felixopedes-duskattack.lic` | Duskruin arena routine (trip/attack, prays when mana or stamina is low). | - |
| `Eepo-attack.lic` | Rogue (two longswords): Surge of Strength when `CMan.buff_active?` says it is down and `CMan.available?` says it is usable, then one plain attack (the old `surge(!surge s30), attack (xx)`). Right hand empty -> READY WEAPON once, else rest as disarmed. One decision per call. Not run live yet. | - |
| `Eepo-prep.lic` | Rubs a small statue, moonstone cube, white crystal and black crystal (each only while its effect is down), takes out both swords (GIRD; stops bigshot if a hand is still empty), starts `eloot_guard` and `child_watch`. No spells. | - |
| `Eepo-prerest.lic` | `unlost`, `bounty_chooser deliver` (a rescue child goes to the guard first), `go4heal`, eherbs, `eloot_guard`, `sell_extras`, then `store all`, `diskwait` and `tablepick` (once his mind is down to 50%, since picking gives exp, picks his own boxes with `;fizzpick solo` at an empty Thrak Inn table, before the sell so eloot sells what came out of them; his profiles rest until 50% too, so the wait costs almost no hunting), `;eloot load` if his eloot.yaml sell lists changed since eloot loaded them (eloot only re-reads the file on `;eloot load`; since 12/20 his locksmith's toolkit, his STOW LOCKPICK container, is not an eloot sell container, so the sell can't take his picks), `diskwait`, `stow_the_shiny sell`, `unburden`, `bounty_chooser` (12/20: turns in, then takes darkwoode / werebear / greater orc tasks in Upper Trollfang or Landing gem orders, from `data/GSIV/Eepo/bounty_chooser.yaml`; on his ghoul_master profile, ghoul master / tomb wight in the Graveyard), `store all` again (Eepo-prep GIRDs the swords), then `buyitems` (his rub items: white crystal, small statue, black crystal, moonstone cube; one of each; his eloot sell_exclude keeps them from being sold). | - |
| `Felix-attack.lic` | Replaces the `zombies_landing` profile's `incant 118, trip, attack` with one hunting command: Web (118) once per target (retried until it lands, skipped if already webbed), Trip unless the target is already down or CMan isn't available, then an attack that paces bigshot's next call. Reads down/webbed from live creature status. | cmd |
| `Felix-prep.lic` | Empath version of `Fizzleworth-prep`: clear hands (`store weapon` returns the lance to its harness), the rubs, ready weapon, start `eloot_guard`. No scrolls and none of the caster steps. | - |
| `Felix-prerest.lic` | Empath version of `Salvi-prerest`: `unlost`, `ecure` (instead of eherbs), `eloot_guard`, `diskwait`, `stow_the_shiny sell`, `unburden`, `undead_bounty kill zombie`, buyitems, ewaggle. No wands and no instrument. | - |
| `fortune.lic` | Flavor: recites a random healing quote the moment `;ecure` heals someone. Quotes come from `data/GSIV/<Char>/quotes.yaml`. | - |
| `quotes.yaml` | Source copy of the quote list `fortune.lic` reads. Copy it to the character's data folder. | - |

### Fizzleworth (Sorcerer)

Attack routines (pick one per bigshot profile):

| Script | What it does | Bigshot |
|---|---|---|
| `Fizzleworth-attack-base.lic` | Baseline Web, Energy Maelstrom, Tenebrous Tether rotation. | cmd |
| `Fizzleworth-attack-cat.lic` | Variant opening with Grasp of the Grave (709) only when enough targets are in the room; returns at the flee threshold so bigshot flees. | cmd |
| `Fizzleworth-attack-ultima.lic` | `-base` plus a creature-specific disable step and a one-shot animate (`reanim`) per hunt (not on minotaurs or `plane5`), using a once-a-hunt shadow-essence grind (needs the animate up, except on minotaurs; OFF since 12/11 via `essence_run_below`). In Reim there is no Web (they go berserk out of it): Grasp (709), Maelstrom (710), Tether (706) once per creature, then Mana Disruption (702) on any survivor. Grasp is not recast just because something is still standing: none while the arms last (about 40 s), and for creatures already reached only when swarmed (3 or more). Rift Plane Five: any vaespilon in the room gets Corrupt Essence (703) before anything else, recast until it lands and again when the 15 s haze runs out, with Web as the fallback; n'ecare and lost souls get Web. | cmd Lost souls get 703 too (they cast Elemental Dispel) and no Web (it falls through). |
| `Fizzleworth-attack-reim.lic` | Attack script for `;treim` in the Settlement of Reim (`;treim fizzleworth-attack-reim.lic`): runs `-ultima` pass after pass until the room is clear, because treim starts a custom attack script once per wave and a rare spawn takes 80+ s. Rare spawns (Patrol Leader, Guard Captain, the Emperor ...) are opened with Curse (715) once from guarded stance (that is the Hex, -24 TD; from defensive it's a Pox that only hurts), then Pain (711) and Mana Disruption (702) in turns to save mana; `;vars set reim_pain=off` / `reim_curse=off` / `reim_pain_max=N` / `reim_pain_reserve=N`. `refill` argument = just the mana refill; `sphere` argument = the Emperor/Empress fight (Empress first, heals with `reim boost heal`, bails out via the door). Runs `;eloot` once when a fight clears (`reim_loot=off` to skip): Reim corpses carry only silver and the ethereal hands take them within seconds. | no |

Between-hunt chain:

| Script | What it does | Bigshot |
|---|---|---|
| `Fizzleworth-prep.lic` | Pre-hunt: tidies the staffs, clears hands, casts the scroll spell-up first (`scrollbuff3`; only while `prep_scrollbuff=on`, when started as `;Fizzleworth-prep here scrolls`, or for `here` preps while `reimshot` runs), then does the rubs last plus Crooked Intent (thumb-ring), and readies the weapon. Also starts the companions below and `eloot_guard`, re-arms the per-hunt flags, tells the demon to follow, buys a spare animate weapon (not with the `minotaurs` or `plane5` profile loaded), syncs `ewander`'s boundaries to the loaded bigshot profile, and logs starting mind. Encumbrance gate (11/08): logs the load after `buyweapon` and, at `prep_max_encumbrance` (default 45) or over, deposits silver and otherwise stops the walk to the hunting ground: with `afk_now` on it asks `deadexit` to send the Discord line and quit; at the keyboard it holds the hunt (bigshot waits on prep) with one Discord line. Modes: `here` / `arena` (no walking; `fizzabyss` runs it before each arena entry) and `sever` (see below). | starts companions |
| `Fizzleworth-prep-sever.lic` | Prep for a spell-sever area (the Rift), where every spell outside the 100s, 400s, 700s and 1700s is stripped. Now a one-line wrapper for `;Fizzleworth-prep sever`: the full prep with the scroll spell-up limited to the 1700s and no white-crystal rub, and it starts `Fizzleworth-witchguard`. Put `script Fizzleworth-prep-sever` in the profile's hunting prep commands. | starts witchguard (via prep) |
| `Fizzleworth-buyweapon.lic` | Makes sure the minor demon carries a spare weapon for `reanim`; buys one if not. Run from `-prep`. | - |
| `Fizzleworth-prerest.lic` | Pre-rest: `unlost`, restarts companions, `reanim die` fallback, eherbs, `clumpbreak`, `eloot_guard`, `diskwait`, `stow_the_shiny sell`, `unburden`, `-rest`, `bounty_chooser kill` for the loaded profile's creatures (`plane5`: n'ecare, lost soul, vaespilon; otherwise minotaur warrior and magus; cull, boss, heirloom or rescue tasks, plus gem orders), buyitems, ewaggle, timequit, then `playsongs` if you're at the keyboard. As `Fizzleworth-prerest reim` (`reimshot`'s rests) it skips buyitems and runs `bounty_chooser gem` instead. | restarts companions |
| `Fizzleworth-rest.lic` | Tidies the staffs (runestaff to the cloak, scepter to the sling, routed by name rather than `store` category), then readies the two-handed weapon (`ready 2weap`) for resting boosts. `;Fizzleworth-rest away` only tidies, fetching the scepter from wherever it got filed (`fizzarts` runs it on its first trip of each run). | - |

Always-on companions (started from `-prep` / `-prerest`):

| Script | What it does | Bigshot |
|---|---|---|
| `Fizzleworth-lifeguard.lic` | Health safety net: Symbol of Restoration at low health, Symbol of Return when critical, Sacrifice Shift if stunned/webbed. Pauses bigshot/go2/attack scripts so Return isn't interrupted, then tells bigshot to rest. `;vars set lifeguard=off` disables it. Also counts damaging Krag Slopes landslide climb falls (`lifeguard_climb_cap`, default 4 in 10 min, 0 = off): pauses go2 and asks `deadexit` to alert Discord and quit. Also stops go2 BEFORE a landslide climb when encumbrance is at `lifeguard_climb_enc` (default 50) or over (same alert/quit; unpausing by hand is respected). | companion |
| `child_watch.lic` | Rescue-child watcher for every character, started by every character's prep script (Fizzleworth, Salvi, Picko, Fizzlestiks, Felix, Davu, Htrow, Brayis, Noebbly, Eepo) (was `Fizzleworth-child.lic`). When the bounty reads "made contact with the child" and she is in your room while bigshot is hunting, it stops the hunt where you stand (waits out eloot, pauses bigshot, kills any `<Prefix>-attack*` / `<Prefix>-duskattack*` script and go2; inline-command characters just get bigshot paused), runs `bounty_chooser deliver stay` (echild to the guard + reward), then tells bigshot to rest. Retries 90 s apart, 3 times, and posts a Discord line through `deadexit`. Written because plain `;bigshot` has no stop-on-child rule (only `;bigshot bounty` does) and 11/07 two children died to minotaurs while he hunted on. `;vars set child_rescue=off` disables it. | companion |
| `Fizzleworth-anim-cleanup.lic` | The moment bigshot decides to rest, dismisses the `reanim` animate in the field and recovers its weapon, and sacrifices weakened creatures for shadow essence, before the walk home. On the minotaur hunt (resting room 1259) the animate instead stays up for the walk and is dismissed at room 420, outside the Landing gates. | companion |
| `Fizzleworth-webward.lic` | Clears stationary sticky-web hazards during travel; bigshot and go2 only wait webs out. | companion |
| `Fizzleworth-witchguard.lic` | Rift hazards: while a witch, warlock, caedera, csetairi, worm or black void is around, sets bigshot's own global flee flag (`$bigshot_flee`) every poll so bigshot leaves through its normal flee path, whatever profile is loaded. Started by `Fizzleworth-prep` in `sever` mode, stopped by it in any other mode. | companion |
| `Fizzleworth-manalog.lic` | Debug aid: logs mana/health every 10s (the same percent bigshot compares against `oom`) so rest decisions can be checked against the log. | reads same mana % |

Other Fizzleworth scripts:

| Script | What it does | Bigshot |
|---|---|---|
| `Fizzleworth-duskattack.lic` | Duskruin arena routine; optional boost redemption at "must rest" (`UserVars.fizzdusk[:boost_lte]`, `[:boost_absorb]`). | - |
| `Fizzleworth-attack-arena.lic` | One attack pass for the Ebon Gate Arena of the Abyss, run by `fizzabyss` (not a bigshot command): Pain / Disintegrate / Mana Disruption by live mana, topping up mana with Symbol of Mana, then sacrifice. | - |
| `orb_check.lic` | Finds orb (pure) gems by casting Phase (704) at each gem, handles gem jars, moves orbs to another container. See [Gems](#gems). | - |

The Sorcerer toolkit (`reanim`, `fizzsac`, `sac4mana`, `mdemon_refresh`, `summond`, `mdemon_stats`) is
class-specific rather than character-specific, so it is listed under [Hunting](#hunting) and [Magic](#magic).

### Fizzlestiks (Bard)

He plays the one-handed **tambourine** while hunting (an instrument in hand strengthens some of his monster-directed
songs, and the mace stays in the right hand) and the two-handed **drum** in town. The hand-off happens at the
`-prerest` / `-prep` boundaries, not by `playsongs` guessing where he is.

| Script | What it does | Bigshot |
|---|---|---|
| `Fizzlestiks-attack.lic` | Replaces the old `feint (s9), attack (xx)` commands. Feints (CMAN) when Lich says it's usable (known, 9 stamina, off cooldown), otherwise a plain attack. Refuses to punch with an empty right hand (the left holds the tambourine) and defers to the disarm guard. One decision per call. | cmd |
| `Fizzlestiks-prep.lic` | Pre-hunt: stops the town drum, clears hands, rubs gold coin / small statue / moonstone cube / white crystal / black crystal (skipping any whose spell is up), readies the mace, starts the disarm guard, then starts `playsongs tambourine` if you're at the keyboard and the weapon is actually in hand. | starts companion |
| `Fizzlestiks-prerest.lic` | Pre-rest: `unlost`, stops the hunting tambourine, `store weapon`, eherbs, `eloot_guard`, `diskwait`, `stow_the_shiny sell`, `bounty_chooser` (darkwoode / greater orc / werebear in Upper Trollfang), ewaggle, then `playsongs drum` if you're at the keyboard. | - |
| `Fizzlestiks-disarmguard.lic` | Always-on. When the game prints `[Use the RECOVER ITEM command ...]` (every kind of disarm, including a death dirge's song) it pauses bigshot and the music, goes back to that room, kneels and searches up to 10 times like `ecleanse` does, then re-runs `-prep`. Retreats (rest flag) if health drops under 40% mid-search; stops bigshot if the weapon is never found. Leave `ecleanse`'s own `recover_disarmed` off so they don't both try. | companion |
| `bard-bot.lic` | Standalone group-hunt loop: alternates Feint (CMAN) and Stunning Shout (1008), falling back to Holding Song (1001) when both stamina and mana are low. Keeps a mana reserve. Start/stop by hand. | reads resting room |
| `playsongs.lic` | Keeps an instrument playing and tracks Play skill. Shared with the other characters; see [Utility](#utility). | opt-in pause |

All seven Fizzlestiks bigshot profiles use `resting_commands: script Fizzlestiks-prerest`,
`hunting_prep_commands: script Fizzlestiks-prep` and `hunting_commands: script Fizzlestiks-attack`.

### Htrowelzzif (Sorcerer, sword and shield)

Free account (can't hunt while carrying 5,000+ silver) and no Magic Item Use, so no wands. Scripts use the short
prefix `Htrow-`.

| Script | What it does | Bigshot |
|---|---|---|
| `Htrow-attack.lic` | Built on `Brayis-attack`: stance guarded, then Blood Burst (701) and Mana Disruption (702), each only if live mana covers it, then stance offensive and a longsword swing. A script because bigshot's `hunting_stance` re-sends `stance offensive` before every command, so a guard stance never lasted to the casts. Checks the free-account silver cap so a refused swing can't make bigshot re-run it in a tight loop. | cmd |
| `Htrow-prep.lic` | `store all`, the five rubs that work without Magic Item Use, `gird` the longsword and shield. Stops bigshot if the sword isn't in the right hand afterwards. Starts `eloot_guard`. | - |
| `Htrow-prerest.lic` | `unlost`, eherbs, `eloot_guard`, `diskwait`, `stow_the_shiny sell`, `unburden`, buyitems (seeds her `items_to_buy` once), banks leftover silver to stay under the free-account cap, ewaggle, `timequit` (quit hour 8). | - |

### Picko (Wizard)

| Script | What it does | Bigshot |
|---|---|---|
| `Noebbly-attack.lic` | Paladin (falchion and greatshield): Templar's Verdict (1603) gated on live mana, a shield bash gated on `Shield.available?`, then three plain attacks, tracked across calls in `$noebbly_attack_rhythm` (the old `1603 (m3), shield bash (s10), kill (x3)` line). Right hand empty -> READY WEAPON once, else rest as disarmed. One decision per call. Not run live yet. | - |
| `Noebbly-prep.lic` | `store weapon`, `store shield`, `stow all`, then `ready weapon` and `ready shield`; stops bigshot if the weapon hand is still empty. Starts `eloot_guard` and `child_watch`. The profiles' spell prep (prep 1604 ...) stays after it in `hunting_prep_commands`. | - |
| `Noebbly-prerest.lic` | `unlost`, eherbs, `eloot_guard`, `diskwait`, `stow_the_shiny sell`, `unburden`, ewaggle, then weapon and shield put away. The glaise profiles keep `eherbs on bench` in `resting_scripts`. | - |
| `Picko-attack.lic` | Incant 903 in the stance dance while mana allows; low mana falls back to Symbol of Mana, then a wand. | cmd |
| `Picko-attack-fire.lic` | Fire-focused variant: incant 908; the wand fallback is restricted to fire-damage wands. | cmd |
| `Picko-prep.lic` | Wizard version of `Fizzleworth-prep`: stop `playsongs`, clear hands, scroll spell-up first (once), rubs last (a missed rub just leaves that spell off), ready weapon, log starting mind, start `eloot_guard`. | - |
| `Picko-prerest.lic` | `unlost`, eherbs, `eloot_guard`, `diskwait`, eloot sell, `stow_the_shiny`, `unburden`, `sell_extras`, `reservecheck`, `bounty_chooser`, buyitems, sweeps wands into the active bigshot profile's fresh-wand container, ewaggle, timequit, `playsongs` if you're at the keyboard. | config `;Picko-prerest reim` (what `reimshot` runs at the inn): no `sell_extras`, bounties or shopping, plus `clumpbreak`. |
| `Picko-attack-reim.lic` | Picko's attack script for `reimshot`: Minor Steam (903 evoked, 5 mana, needs 20 Elemental Lore, Fire) as the everyday attack to save mana; when swarmed (3 or more creatures on their feet) Tremors (909, at most every 15 s, never with another player in the room), otherwise Major Fire (908); with under 6 mana the pass goes to `Picko-attack-leech` (Symbol of Mana, scrolls, wands, the rest flag). Then `reimchest`. No Mana Leech; Picko-attack-leech leeches servants and uses Major Fire on the Marsh Keep chimeras and snakes. First live run still to come. |
| `reimchest.lic` | The "search ONE chest when fried" step of `reimshot` for any character's Reim attack script (same logic as `fried_chest` in `Fizzleworth-attack-reim`): only while `reimshot` runs, the mind is at the profile's fried value, nothing hostile is left and health is over 80%; stows what the chest leaves. |
| `Picko-duskattack.lic` | Duskruin routine: evoke 903, pray up to 3 times, Symbol of Mana, then wands (mirrors bigshot's wand handling). | - |
| `charge_me_up_scotty.lic` | Recharges spent wands and magic items with Charge Item (517). See [Magic](#magic). | config |

### Salvi (Cleric)

| Script | What it does | Bigshot |
|---|---|---|
| `Salvi-attack.lic` | Prayer of Holding (301) then Condemn (309), holding while the DoT ticks; low mana falls back to Symbol of Mana, then a wand. Tracks banked empowered-Condemn charges with `condemn_charges`. | cmd |
| `Salvi-attack-web.lic` | Variant for living targets (Holding doesn't affect them): Web (118) then Condemn. Same `condemn_charges` tracking. | cmd |
| `Salvi-attack-reim.lic` | Salvi's attack script for `reimshot`: `Salvi-attack`, then `reimchest`. | cmd |
| `Salvi-prep.lic` | Cleric version of `Fizzleworth-prep`: stop `playsongs`, clear hands, rub items, ready weapon, run `condemn_charges` to sync the banked Condemn count, start `eloot_guard` and `holdguard` (snake holds, Marsh Keep). (Sanctify moved out to `sanctify_runestaff`, run during the rest.) | - |
| `Salvi-prerest.lic` | `unlost`, `backtorest` (again before ewaggle), `bounty_chooser deliver` (hands in a rescued child first), eherbs, `eloot_guard`, `stow_the_shiny sell`, `unburden`, `bounty_chooser` (list in `data/GSIV/Salvi/bounty_chooser.yaml`), buyitems, sweeps wands into the bigshot profile's fresh-wand container, ewaggle, timequit, `sanctify_runestaff`, `playsongs` if you're at the keyboard. | config |
| `Salvi-rest.lic` | Keeps Elemental Defense I up before resting (reads the live Active Spells timer). | - |
| `Salvi-duskattack.lic` | Duskruin routine: Smite (302) / Holy Bolt (306) stance dance, pray, Symbol of Mana, then incant 1700 as a no-mana fallback. | - |

## 2. General scripts by category

Scripts here are not tied to one character's name, though some need a particular class (noted).

### Hunting

| Script | What it does | Bigshot |
|---|---|---|
| `reanim.lic` | Sorcerer: kills a target with repeated Pain (711), reanimates the corpse with Animate Dead (730), puts the animate to work. `;reanim` uses your target; bigshot can pass `;reanim <#id>`. `;reanim die` dismisses the animate. | callable with a target |
| `fizzsac.lic` | Sorcerer: harvests shadow essence from creatures in the room by sacrifice. Pauses bigshot/go2 while it works, or takes a bigshot-supplied target and spell (`script fizzsac target 719`). | callable with a target |
| `sac4mana.lic` | Sorcerer: watches mana and does `sacrifice mana` when low. When shadow essence runs short it pauses bigshot, wanders to a fresh room and runs `fizzsac` to rebuild it, then backs off and lets bigshot's rest carry on if essence bottoms out. Meant to run alongside `fizzsac` during a hunt. | companion (pauses bigshot) |
| `undead_bounty.lic` | **Published.** Rerolls Adventurer's Guild bounties until the creature is undead (for Voln favor), then stops so you can take over. Chained from the `-prerest` scripts with a creature filter, e.g. `;undead_bounty kill moaning spirit`; it suits a bigshot hunt/rest loop calling it. | called from the rest chain |
| `bounty_chooser.lic` | Fork of `undead_bounty` that takes lists of allowed creatures, areas and gem towns instead of "must be undead" (put `undead` in the list to keep any undead kill or dangerous-creature task as well). Also accepts heirloom, rescue-child and gem orders, and delivers a rescued child to the guard (`;bounty_chooser deliver`, via `echild`; `deliver stay` skips the walk back to where it started). `;bounty_chooser gem` goes after a gem order only and never gives up a task you already hold. Arguments or `data/GSIV/<char>/bounty_chooser.yaml`. v1.10. | called from the rest chain |
| `condemn_charges.lic` | Cleric: reads how many empowered Condemn (309) charges are banked and how far along the next one is, and stores them in `$condemn_charges` / `$condemn_progress` for the Salvi attack scripts. `Salvi-prep` runs it once per hunt. | feeds attack scripts |
| `fizzanim.lic` | Sorcerer, for interactive hunts: kills the target with Pain (711), checks the corpse is suitable, animates it (730), arms it and starts `animate_refresher`. Doesn't touch `reanim`'s state, so `Fizzleworth-anim-cleanup` doesn't know about an animate raised here. | - |
| `wander_safe.lic` | `;ewander` on a leash: runs it as a child and kills it after 60 s (`wander_safe_limit`). What `fizzsac` and `sac4mana` call instead of `ewander`, as a backstop against a wayto that hangs. | backstop for companions |
| `deadexit.lic` | Unattended-death safety net: if you die while bigshot, fizzcycle or reimshot is (or just was) running, quits the game instead of leaving a decaying, rezzable corpse. Gated by `UserVars.afk_now` (default on; flip it with `;afk`). Before it quits it posts the cause of death / low health to the `exp_check` Discord webhook (`death: false` in `exp_check.yaml` mutes it); scripts can ask it for an exit (`$deadexit_request`) or a no-quit heads-up (`$deadexit_notice`, `notice: false` mutes). After a login that finds `afk_now` still set ON, it runs `;afk resume` the first time bigshot runs. Autostart it for every character. | companion |
| `unlost.lic` | First line of every `-prerest`: if Lich can't tell which room you're in (an unmapped room makes every `;go2` fail), walks exits until it recognises one. If it can't, stops bigshot and posts to the Discord webhook. Silent when you're on the map. | called from the rest chain |
| `stow_the_shiny.lic` | Called from the `-prerest` scripts right after `;eloot sell` (`;stow_the_shiny sell` does both): puts valuables eloot refused to sell (appraised above your limits) in the locker, but only while you're over bigshot's encumbrance limit. | called from the rest chain |

### Healing

| Script | What it does | Bigshot |
|---|---|---|
| `healtable.lic` | Empath healbot (written for Hylotic, F2P): `;healtable` walks her to the Raging Thrak Inn dining room (1194) once, takes an empty table (the last one used first, then the quiet ones), sits, and heals your own characters when they come to the table: INVITE when one of them waves (strangers are ignored), TOUCH <name> LINK (free accounts need it before TRANSFER), then TRANSFER and CURE one body part at a time, worst first, only what she can cure on the spot with the mana she has, never a part with a scar she can't cure, and blood only if she keeps half her health. Every 10 s it writes `data/<game>/healtable/healer-<Name>.json` (status, table, the room outside it, mana, the worst wound/scar she can cure per area, blood she'll take, who she served); `closed` when it stops. If she leaves the table it shows `away` and does not walk her back, except after two idle minutes in the dining room itself, when it takes another table. `;healtable status`; `;vars set healtable_clients=...` limits who she heals (default: every character with a data folder here, minus retired ones such as Healotic). Only Thrak Inn tables count as hers: at a Dreavening table she shows `away` and invites nobody. Free-account limit (gswiki F2P_subscription): one character at most twice in her last 10 heals, one link per heal; she links once per visit, keeps the list in `heals-<Name>.json` (shared with `fcure`, which adds the heals she does by hand), and her file says who is full (`;healtable status`, `;healtable forget`, `;vars set healtable_heals_per_player=4` with a healing pass). First real heal 12/09 (Brayis). Poison and disease: she casts Unpoison (114) / Undisease (113) on a patient whose go4heal reports either, up to 3 casts, before linking; it takes no link and no place on her heal list. | - |
| `go4heal.lic` | Patient side, run by the `-prerest` scripts right before eherbs (all but Felixopedes and Hylotic): when you have a wound or scar the healer can cure (or are missing 20%+ of your health and she's taking that much blood), her file is fresh and `open`/`busy`, and her table is in your town within 40 rooms, it walks to the room outside her table, GO <healer> TABLE until invited, writes your wounds/scars/health to `patient-<Name>.json`, waits up to 10 minutes for her answer, and walks back. Otherwise one line saying why not, and eherbs does the healing. Walks you there and back once; leave the table yourself and it stops without moving you. Skips her when she's full for you (healed you twice in her last 10). `;go4heal status`. First real visit 12/09 (Brayis, 51 seconds door to door). Also goes when you're poisoned or diseased and she can clear it, even if she's full for you. | rest chain |
| `fcure.lic` | `ecure` for a free-account (F2P) empath, forked 12/13 from ecure 2.0.4 for Hylotic. `;fcure <name>` appraises them, takes only what her Empath Base ranks let her cure (gswiki Wound descriptions give each wound's rank), TOUCH <name> LINKs when the game asks for it (a free account can't TRANSFER without a link; ecure never links and still says "You healed"), waits the 30 s for it to form, takes the wounds and the blood, UNLINKs and says what really moved and what's left for herbs. Each link goes on her heal list (`data/<game>/healtable/heals-<Name>.json`, shared with `healtable`), with a warning for someone already there twice. With no wound she can take it doesn't link (a link is a heal) unless you add `blood`. `;fcure` alone heals her: like ecure, but it skips what she can't cure yet (no head/nerve-scar hang) and a cure she can't pay for. Own settings (`;fcure setup`, `;fcure --list`). Hylotic-prerest runs it since 12/13. `;fcure <name> disease` (or `poison`) casts Undisease / Unpoison on them first. | rest chain |
| `fizzpick.lic` | Fork of Dreaven's `tpick` (v37) for picking boxes, written for Eepo at Hylotic's Thrak Inn table (12/20). Plain `;fizzpick` runs `;boxrun stay` (walks to her table and drops his own boxes there), then picks every box on the table he can and leaves them open for whoever loots them (`;eloot ground`), passing over boxes already open; a lock too hard for him stays on the table, locked. If she isn't at her table it stops. Otherwise the same commands as tpick (`;fizzpick ground`, and `;fizzpick show` for the window that waits for you to choose a mode, which plain `;tpick` gives) and the same `Tpick Settings.json`, so tpick setups carry over. Adds **Text Size** (Normal 100% to Huge 200%) in the Information Window's Settings tab, which grows only fizzpick's own windows and tooltips and is saved at once. When STOW's container is full, loot goes into the worn containers in eloot's Overflow Containers setting; it only pauses when those are full too. **Rub For 403** / **Rub For 404** (setup, Spells tab; 12/29): a worn item that casts Lock Pick or Disarm Enhancement when rubbed, for a picker who doesn't know the spell. Eepo's wiregrass bracelets are rubbed once a try has failed on a lock over 200 (or failed with a roll over 80), his silver stickpin for a trap within 40 of his skill or up to 19 over it, and after a failed disarm; `never` in the 403 / 404 setting turns either off. At a table, Ground Picking + Loot no longer sends `CLEAN TABLE` (whose sweeper takes everything on the table) until no other box is left there. `;fizzpick solo` works only closed boxes (an open box in your containers is one you kept; solo would loot it and, at a table, leave it for `CLEAN TABLE` to sweep away); `tablepick` runs it at an empty table. | - |
| `boxrun.lic` | Drops your boxes at the healer's table for Eepo (`fizzpick`) to pick. `;boxrun` finds every box you carry (hands, your disk, the STOW LIST containers, your eloot overflow containers, any container Lich has seen into; LOOK IN where it hasn't), walks to her table like `go4heal` (only if her healer file says she's sitting there, and only inside her town), drops them, and walks back. `;boxrun stay` stays at the table; `;boxrun list` only shows the boxes and where her table is. With no boxes it doesn't walk. Both hands full: puts one thing away first and takes it back after. | - |
| `tablepick.lic` | Picks your own boxes at an EMPTY private table in the Raging Thrak Inn, never in a public room where a trap would hurt everyone. `;tablepick` LOOKs IN each box in your worn containers and on your disk (only closed ones count; an open one is one you kept, like Eepo's registered case), disbands your group if you lead one (they'd follow you to every table; bigshot has them join again before the next hunt), walks to the dining room (1194), takes the first table it gets into with nobody at it (a table with people only gets a wave, and the table a `healtable` healer sits at is never tried), runs `;fizzpick solo`, and walks back to where it started. With a closed box to pick it first waits until your mind is down to 50% (picking gives exp); if you walk off meanwhile it picks once you are back in that room, never walking you back. It doesn't wait (and a wait already going stops) while `go4dreavening` has an announced Dreavening it would go to, since it won't walk you to Dreaven until your prerest is done. `;tablepick now` skips the wait, `;tablepick 75` waits for 75%. No closed boxes, no reachable dining room or no empty table: one line, no picking. Eepo-prerest runs it before the sell (12/20). | - |

### Gems

| Script | What it does |
|---|---|
| `orb_check.lic` | Sorcerer: finds orb (pure) gems in a container with Phase (704), including gems in jars, and moves them to another container (orbs feed Charge Item 517 and Holy Receptacle 325). When every jar is checked it runs `;eloot reset gem` so eloot's full/not-full jar table isn't stale. |
| `sellgem.lic` | Workaround for gems that won't sell with `;eloot sell`: goes to the gemshop, sells, deposits everything at the bank, returns to town. |
| `orb_jars.lic` | Sorcerer: moves the gem jars most likely to hold orb gems from the locker's deep chest into the trunk, so `orb_check` and `charge_me_up_scotty` can use them. Stand in your locker with it open. |
| `sell-ingot.lic` | Sells every bright gold ingot in your stow containers to the gem dealer, banks the silver and walks back; `eloot` doesn't sell them. In no prerest; run it by hand. |
| `dusk_locker.lic` | Manual test of the appraise-and-locker logic `fizzdusk` runs when you get encumbered: appraises lootsack contents (jewelry at the gemshop, the rest at the pawnshop) and lockers anything above eloot's per-character sell limit. |

### Utility

| Script | What it does | Bigshot |
|---|---|---|
| `buyitems.lic` | Withdraws silver, buys the rub-items in `UserVars.items_to_buy` that you are short of (it keeps one of each) from the pawnshop, banks the change, returns to the starting room. One copy serves every character. | config (fresh-wand container) |
| `timequit.lic` | Called at the end of the `-prerest` scripts: quits the game if the current hour is the character's quit hour (5 by default; Fizzleworth, Picko, Salvi and Htrowelzzif 8; the `quit_hours` hash at the top of the script), otherwise sits, rests and meditates. A one-off deadline is set by hand: `;timequit in 4h`, `;timequit at 16:45`, `;timequit off`, `;timequit status` (stored in `UserVars.quit_at`; the next rest after it quits, and a deadline that passed more than 3 hours ago while logged out is dropped). | - |
| `4hourquit.lic` | Exits the game N minutes after starting (default 240). `;4hourquit 90`. | - |
| `eloot_guard.lic` | Unsticks `eloot` when it pauses because nothing it stows into has room: moves the stuck item to another container or the disk and unpauses eloot. If nowhere has room while hunting, it drops the item (posting to the webhook), stops eloot instead of unpausing it (an unpaused eloot's LOOT ROOM picked the same chest back up 18 times on 12/20), clears eloot's stale full-container list, readies the weapon eloot put away, and tells bigshot to rest ("Too many items") so the rest can empty the containers. Every `-prep` / `-prerest` starts it; it stays running. Pauses bigshot while it works things out in the field. | companion |
| `clumpbreak.lic` | Opens the excrement clumps and dusty glass jars from Reim chests and picks up what's inside (`BREAK`, then `GET COINS`; a gem is stowed). `eloot` breaks them but leaves the coins on the floor, so `Fizzleworth-prerest` runs this before the sell. | - |
| `diskwait.lic` | Run right before `;eloot sell`: waits (up to a limit) for your floating disk to catch up and show in the room, so eloot sees it. Works around an eloot 2.14.1 race that stored closed boxes in the cloak. | - |
| `unburden.lic` | Run right after `;eloot sell`: if a locksmith-pool box is still in hand, sells again (a few attempts), and posts to the Discord webhook if it's still stuck. | - |
| `sell_extras.lic` | Run after `;eloot sell`: sells whatever is over your keep limits in the default stow container (for items on eloot's exclude list) and, if asked, every wand in bigshot's dead wand container, then banks the silver. Limits are in `data/GSIV/<char>/sell_extras.yaml`; without that file it does nothing, and it only walks when there is something to sell. `;sell_extras check` lists what it would sell. | called from Picko-prerest |
| `incarceration.lic` | Answers the city official's questions (race, month, profession) while you sit in the stocks after choosing INCARCERATION, one ANSWER per part within the two minutes; exits when you're freed. | - |
| `lumdonate.lic` | Pays for the boosted Gift of Lumnis (`lumnis donate`): walks to the nearest Lumnis representative for the price, withdraws it at the bank and confirms. Pays nothing if you've already donated, the price is over 250,000, you're in Reim or dead, or both hands are full. Not yet run in the game. | no |
| `meditate.lic` | Stores the weapon and meditates. | - |
| `playsongs.lic` | Keeps an instrument playing in the background (default tambourine; cycles soft / fast / slow, or pin one). See [playsongs](#playsongs) below. | opt-in |
| `afk.lic` | `;afk off` = you're at the keyboard (music plays, `deadexit` won't quit on death), `;afk on` = away, `;afk` = show the setting. Sets `UserVars.afk_now` so you don't have to remember its name on every character, and flips `voicemail`'s AFK auto-reply and Discord relay to match, never auto-replying to Dreaven and his Dreavening alts (those are in-memory flags that reset to off when `voicemail` restarts; left alone if `voicemail` isn't running). Also starts / stops `go4invoker`. `;afk resume` (run by `deadexit` after a login) starts `go4invoker` again if `afk_now` was left ON, in a mode that only acts while bigshot runs. | - |
| `weeklycap.lic` | Picko and Salvi (the service characters): while bigshot runs, reads RESOURCE every 5 minutes; when the weekly Essence / Devotion count is full (50,000), Lumnis and Fash'lo'nae's Tutelage are both used up, and `afk_now` is on, bigshot rests, finishes its rest chores, then `deadexit` posts to Discord and quits for the week. `afk_now` off: a Discord line only. Started by `;afk on` / `;afk resume` for those two; `;weeklycap status` reads the count, `;weeklycap test` sends a test Discord line. |
| `exp_check.lic` | Posts to a Discord webhook when Lumnis / Fash'lo'nae's Tutelage starts, changes tier or ends, and when the session ends. `;exp_check setup` saves the webhook. | - |
| `raffle_watch.lic` | Posts to the same Discord webhook when a raffle you'd want appears (RAFFLE LIST every half hour plus the Town Crier thoughts stream). | - |
| `fizzlevel.lic` | Fork of the auto-leveler: takes a new character to level 20 (13 outside Icemule) via shops, sprite quest, Thrak intro and messages. | - |

#### playsongs

Background script that keeps an instrument going and tracks Play skill. Use `;playsongs [instrument] [soft|fast|slow|cycle]`.
It picks the instrument in this order: the command line, then `;vars set instrument=<name>`, then tambourine.

- **Styles.** Unless one is pinned (`;playsongs drum fast`), each completed song moves to the next style (soft, fast, slow,
  soft, ...), as the wiki author did so each got about equal playtime. The position is saved per instrument in the stats
  file, so it survives restarts. A song that was cut short repeats its style; one that timed out or hit a style the
  instrument rejects ("That isn't a valid style for a ...") moves on, so the cycle can't get stuck.
- **Tuning.** An out-of-tune instrument plays a random message instead of the one you asked for (wiki). Before the first
  song of each day it sends `TUNE <instrument>` and prints the game's answer, counting it as tuned only if the reply
  looks like a tuning (the percussion line is on <https://gswiki.play.net/Instrument_messaging_percussion>); otherwise
  it retries in an hour. A "not skilled enough ... to tune it" reply (too few ranks in the class) backs off to once a day.
  Verified live for the tambourine and the drum. `playsongs tune` forces one. **Bards only**: other professions skip tuning entirely ("Only bards can tune instruments.").
- **Hands.** The instrument lives in the **left** hand so the right stays free for a weapon. It re-checks before every
  song (other scripts stow things), swaps it over if it landed in the right hand, and stows whatever else is blocking the
  left hand before fetching it. If the game says an instrument "requires two hands" (drum, lute, piccolo), it stows the
  right hand and retries. When the script dies for any reason, `before_dying` stows the instrument.
- **Songs and stats.** Each song is timed from its start line to any of the known end messages (soft / fast / slow endings, plus the drum's and others), with a 7-minute timeout for ending lines nobody has seen yet, counting the
  "sense of accomplishment" rank-up line. A song that ends under 285 s (300 s target minus a 15 s grace) counts as
  aborted: it's skipped in the totals. Stats per instrument (songs, rank-ups, time played, last played) live in
  `data/GSIV/<Char>/playsongs_stats.yaml`. Every 5 songs it runs `PLAY SKILL` and saves the real tier per instrument
  family. The rank-up line fires once per rank (20 ranks total, exponentially longer each), so a low count over a few
  hours is expected. `playsongs stats` also prints a for-fun estimate of rank from tracked time alone, using the
  checkpoints on <https://gswiki.play.net/Instrument_learning>.
- **Commands** (type them with no leading semicolon while it runs; `stats` and `help` also work as `;playsongs stats`):
  `playsongs stats`, `pause` (stow the instrument after the current song and wait), `resume`, `tune`, `help`. Abbreviations of
  three or more letters work.
- **Auto-pause.** It pauses and stows the instrument for as long as `;eloot sell` or `;fizzarts` (guild work needs
  both hands) runs; it checks between songs, so a song already playing is not interrupted. For casters that need a hand
  free while hunting, `;vars set playsongs_pause_for_bigshot=true` also pauses it while bigshot is hunting
  (`$bigshot_status` other than ready / resting / rest_stop), but not while bigshot is resting in town.
- **Who starts it.** The `-prerest` scripts start it, and the `-prep` scripts always kill it first (which stows the
  instrument), but it only starts when `afk_now` is `false`. An unset `afk_now` counts as away, so a character with no `afk_now` saved gets no music.
  Use `;afk off`.

### Magic

| Script | What it does | Bigshot |
|---|---|---|
| `fizzfuse.lic` | Unlocks and infuses scrolls (`name: infuse`); can also fuse runestones (`;fizzfuse rune vakra`). **Published** for general use. | - |
| `scrollbuff3.lic` | Casts non-attack spells from scrolls, vellums and parchments. Reads every scroll once, supports reserve slots and vibrant-ink scrolls. Called by the `-prep` scripts with `UserVars.scroll_buff_spells`. | - |
| `scrollinv.lic` | Reads every scroll in your scrollsack and prints a collated table of the spells. | - |
| `scrollbro.lic` | Scans tables in the room for scrolls and lists the spells found with clickable names; saved spell filter. | - |
| `total_recall.lic` | RECALLs every worn and held item and tables the spells and enhancives found. | - |
| `charge_me_up_scotty.lic` | Wizard (Picko): recharges spent wands and magic items with Charge Item (517); takes wands from bigshot's dead-wand container and returns them to the fresh-wand container. | config |
| `summond.lic` | Sorcerer: summons a Minor Summoning (725) demon of the valence or archetype you ask for, at the nearest summoning chamber, re-rolling wrong archetypes. | - |
| `mdemon_refresh.lic` | Sorcerer: keeps the Minor Summoning demon refreshed by rubbing a vakra runestone when the duration drops below a buffer. It only rubs somewhere safe (nothing alive in the room, and it is the bigshot resting room, a sanctuary, supernode or town room, or a Reim vortex room); elsewhere it waits and warns before the spell runs out. It keeps its hands off while `<Name>-prerest`, `eloot`, `stow_the_shiny`, `unburden`, `scrolltender` or `fizzfuse` runs (eloot would put the stone back in your hand from where it saw it, out of the kit), and sets `$mdemon_kit_busy` while the stone is out, which `Fizzleworth-prerest` waits for. With no stone left it fuses one only while you sit in town, pausing bigshot. Doesn't call a wandering demon back while you stand in the locker vaults, the pawnshops, the Mist Harbor Firefly Villa merchant lounge or the Wayside Inn dining room (the `quiet_rooms` list). While a called-back demon is on its way it prints progress lines (seconds and orders so far against a normal trip, "is slow" after a minute) and "is back after N s" when it shows up, since the game gives no ETA. Rooms where the demon runs past a minute (or you leave with it still missing) are kept in `data/<game>/<Char>/mdemon_rooms.yaml`, with ok/slow/never counts and the longest wait. Every trip is also kept with the demon that made it in `mdemon_trips.yaml` (seconds, orders, outcome, room, time in quiet rooms); the real demon behind an illusion is read from the summon and illusion lines. A trip still going after a minute gets one reset per trip (`tell mdem stop`, `follow`, `town on`, then the usual return; marked `reset: true` in the trip record). | companion |
| `mdemon_stats.lic` | Sorcerer: how slow your minor demons are, from the trips `mdemon_refresh` records. `;mdemon_stats` gives one line per demon and per archetype (trips, how many came, typical and worst time, trips over a minute, no-shows, total time waited); `;mdemon_stats trips` lists each one. Trips with a minute or more in a quiet room are left out of the totals. | - |
| `fizzport.lic` | Sorcerer: Planar Shift (740) to a pattern in your rune books by name (`;fizzport icemule`). Searches the books in your shiftsack by label, picks chalk by realm colour. v0.2. | - |
| `sanctify_runestaff.lic` | Cleric (Salvi): temporary Sanctify (330) on the runestaff, cast during a rest. Does nothing if LOOK already shows the flickering aura, if 330 isn't known, or if mana is short of the real cost. Run from `Salvi-prerest`. | - |
| `reservecheck.lic` | Wizard (Picko): reads the scrolls in the combat reserve slots and records which spells are still on them in `$reserve_spells`, so `Picko-attack-fire` only invokes spells that are still there. Run from `Picko-prerest`. | - |

### Profession Guild

| Script | What it does | Bigshot |
|---|---|---|
| `fizzarts.lic` | Fork of `blackarts.lic`: guild skill-training automation (alchemy and Illusions) with extras such as skipping audience illusions and Guild Night voucher handling. Needs bigshot, eherbs and eloot. | requires bigshot |
| `fizzcycle.lic` | Alternates guild work with single bigshot hunts: `;fizzarts alternate` until the guild asks you to come back later (or its next turn-in after 45 minutes), then, from the resting room and once mind, mana and spirit are at the profile's rest-till settings, `;bigshot single`; back to the guild when its wait is over. Holds around `go4invoker` visits and stops (with a Discord notice) if you die, bigshot ends away from the resting room, or 3 runs never hunt. A wait takes you to the resting room once and runs `<Name>-rest` there if there is one (Fizzleworth's takes the logic-boosting runestaff out, `ready 2weap`); walk off and nothing moves you or starts until you are back. It hunts the Village of Reim in the hunting half by default (`;fizzcycle noreim` for the loaded bigshot profile only; `;reimshot once` from the Thirsty Penguin, free daily entry only unless you add `orb`, which also spends an orb charge for a new quest, but only while `EXP` shows a Gift of Lumnis or Fash'lo'nae's Tutelage) and falls back to the loaded bigshot profile whenever Reim can't be hunted (quest over, entry used), asking again every 15 minutes; `;fizzcycle ... until 20:30` (or `8:30pm`) starts nothing new from 6 minutes before, wraps up what is running and stops. `fizzcycle finish`, typed while it runs, lets the current guild task or hunt end, then goes to the resting room and stops; `;kill fizzcycle` stops it at once (what it launched carries on). Once `fizzarts` reports everything it trains is mastered (Illusions rank 63 for a Sorcerer who trains only Illusions), the guild trips stop and it only hunts. Waits are spent on `;fizzfletch` (0.11; `;fizzcycle nofletch` turns it off). Before each hunt (0.13) it counts the defensive spells from your `ewaggle` cast list and, with fewer than half up, sends `MANA SPELLUP` (then `;ewaggle` if that isn't enough or the day's uses are gone, and stops rather than hunt without them). Since 0.14 `fizzfletch` stops when the next rank won't fit in your mind, and nothing new starts (guild work included) until it drains to 50%. | requires bigshot and reimshot |
| `pickocycle.lic` | Picko's `fizzcycle` (a copy without the demon parts): alternates `;fizzarts alternate` (Wizard Guild alchemy) with `;bigshot single`, resting between; waits are spent on `;fizzfletch` (`nofletch` off), and it hunts the Village of Reim through `;reimshot once` by default (`noreim` for the loaded profile only; `orb` allows a charge). Stops at the weekly Essence cap: `weeklycap` flags it, it goes to the resting room and `deadexit` posts to Discord and quits (`afk_now` on). `until HH:MM`, and `pickocycle finish` for a clean stop. A mind that fletching fills (no room for the next rank) drains to 50% before anything else starts (0.4). |
| `salvicycle.lic` | Salvi's `pickocycle` (a copy): alternates `;fizzarts alternate` (Cleric Guild alchemy) with `;bigshot single`; waits on `;fizzfletch`; same `noreim`, `orb`, `until` and `nofletch` arguments (Reim is the default), plus `nocap` (carry on past the weekly cap with `afk_now` on). A mind that fletching fills drains to 50% first, as in `pickocycle` (0.3). | config |
| `groupcycle.lic` | `fizzcycle` for a bigshot group, no guild half: run on both characters (`;groupcycle`: Fizzlestiks leads Brayis; or `lead <names>` / `follow <name>`). The leader waits in the resting room until he and every follower are rested by their own loaded profiles (fletching with `;fizzfletch` meanwhile, `nofletch` off), opens the group, the followers JOIN and start `;bigshot tail`, and he runs `;bigshot head <n> single`; after the hunt he disbands so his town walks don't drag them. They talk through `data/GSIV/<name>/groupcycle.yaml`. A follower who isn't ready is waited for up to 45 minutes, one whose `groupcycle` isn't running up to 5, then he hunts without it (Discord once). Holds for `go4invoker`/`go4dreavening` trips; `until HH:MM` and `groupcycle finish` on the leader stop both. A mind that fletching fills drains to 50% before the next hunt (0.2). | requires bigshot |
| `fizzfletch.lic` | Trains the Fletching artisan skill during downtime, a small fork of the learning mode of `fletchit.lic`: cuts arrow shafts from wood, pares one, cuts its nock and throws it away (no bow, glue or fletchings). Needs a handaxe, a dagger and somewhere to trash things; buys wood at the nearest fletcher when it runs out. Stops before a rank (worth its number in field exp) would take you past your maximum (`;vars set fizzfletch_mind=N` for another %). Stops before a `go4invoker` or `go4dreavening` trip, or on `;fizzfletch finish`. `;fizzfletch help` shows the settings and the lines a new character still has to type. Every rank up is logged; only every 100th rank and mastery are sent to the `exp_check` Discord webhook (`fizzfletch_discord off` mutes). v0.1. | - |
| `fizzlesson.lic` | Sorcerer Guild Illusions teaching tasks, as the teacher, the student or both (two sorcerers can teach each other in turns): lectures with `ILLUSION TEACH`, repeats inside the roughly one-minute window. v0.2. | - |
| `verlok_raven.lic` | Sorcerer: re-rolls the verlok's demon illusion until it comes up a raven (about 1 in 5), dispelling the others. Run separately from `fizzarts`, which strips it. v0.1. | - |
| `aishan_dog.lic` | Sorcerer: re-rolls the aishan's demon illusion until it comes up a dog (about 1 in 5; `;aishan_dog wolf`, `coyote`, `fox`, `jackal`, several names, or `any` pick other canine disguises). Dispels the others between casts; refuses while `fizzarts` runs, since that strips the disguise. v0.1, stub-tested only. | - |

### Quest

| Script | What it does |
|---|---|
| `fizzvoln.lic` | Completes the Voln stepping tasks and can check favor to the next step. Based on the community Voln step script by Jennora et al.; its in-script help still says `;volnstep task` / `;volnstep check`. |
| `son-puz.lic` | Sonreeva (Ebon Gate dungeon): works out which room you're in, does that room's puzzle, walks to the next spot and exits; run it again at the next puzzle. `pay` also gets you past the Mausoleum justicar and down the chute. Never fights. |
| `son-sell.lic` | Sells the Sonreeva puzzle-item leftovers (pumpkins, cubes, pentacles, vortexes ...) to the gem dealer, never the soulstone heart. `dry` previews, `max=` caps the price per piece. |
| `ppl.lic` | Sonreeva's last mob: Pain x3, Phase (704) until it takes, Limb Disruption (708) to blow off an arm, then Mana Disruption until it's dead. `phase`, `limb` and `kill` skip the earlier steps. |
| `brayquest.lic` | Does the opening quest of the Inquisition event. |
| `fizzreim.lic` | Fizzleworth in the Settlement of Reim (Icemule dungeon crawl): gets in (a running quest is re-entered free; a new run tries the free daily entry first and spends one orb charge from the boot only if the chains refuse), starts `treim` with `Fizzleworth-attack-reim` plus `stand` and `ecleanse` (`reim_helpers`) and `symbolz`, which keeps the Voln symbols up the whole time you're in Reim, and walks through each area's gate when `REIM INFO` says its rare is dead. Uses `boost longterm` / `boost absorb` when the mind is full, and `reim boost heal` / `reim boost mana` (250 quest energy each) when hurt or low on mana. Rests only when out of mana, or after handing in a Reim task with mana under 50% (`reim_turnin_rest`), and only until mana is full: in the area's vortex room (the map's green squares, wiki: "generally safe": Wind Tunnel 24895 / 25063, Barbican 25094, Narrow Ledge 25141; `reim_saferest=off` to skip) when there is one, else at the Thirsty Penguin parlour (room 3428). Once the flag says "throne room" it first goes to the Narrow Ledge (3 rooms away), casts `mana spellup` (free) then `ewaggle`, rests until mana and health are full, runs `Fizzleworth-prep here scrolls` (the scrollbuffs even while `prep_scrollbuff` is off, plus the rubs), then summons the Emperor and Empress (`go door` into the Vault Entry, `touch sphere`) with `Fizzleworth-attack-reim sphere`: Empress first, bails out through the door under 50% health (`reim_sphere_bail`) and heals at the ledge, two tries, needs 90% health and 85% mana (inn trip for the mana if there is time and the ledge fails); `reim_sphere=off` or `nosphere` leaves it to you. Leaves you alone in the Vault Entry/Treasure Vault. After a win it goes through the golden vault door, `get scrip`s until refused, leaves by the vault's vortex to the Village and walks forward again to fight in the Throne Room: the run only ends when the quest time does (a run started with the Treasury already open skips the vault). `status` previews, `noorb` never spends a charge, `notask` ignores the bounty board, `turnin` hands in the Base Camp task. Bleeding, health under 60% (`reim_retreat_below`) or a head, eye or nerve wound that stops casting sends you to the area's vortex room to heal (`eherbs --buy=off`; the servant and visitor wings use the courtyard's) and back; if the herbs don't fix it you stay there (`reim_retreat=off` never retreats). Starts the attack itself if `treim` misses a creature. Apart from those symbols, nothing spells up or buffs unless it is safe (outside Reim, or in a vortex room with nothing alive there): prep before each entry, `ewaggle` only in the sphere's safe-room rest, and either is killed if a creature shows up. |
| `reimshot.lic` | The Village of Reim hunted the bigshot way, as an alternative to `fizzreim`. Character-neutral since 12/01: it runs the character's own `<Name>-prep`, `<Name>-prerest reim` and `<Name>-attack-reim` (`;vars set reimshot_prep` / `reimshot_prerest` / `reimshot_attack` pick others) and says which is missing. Rests at the Thirsty Penguin until the mind is at 50% and mana full, runs `<Name>-prep here` (for Fizzleworth the scroll spell-up is included, whatever `prep_scrollbuff` says), keeps the Base Camp task board (35-creature and Village rare tasks kept, the Emperor's abandoned), climbs in and runs `;bigshot single` on its own `reimshot` profile (with `symbolz` keeping Courage, Protection and Supremacy up through the hunt), dodging traps, searching at most one glowing chest per rest, once you are fried and just before going to heal (`nochest` for none) and climbing out of pitfall traps. Takes one quest (free daily entry, else one orb charge; `noorb` never), calls bigshot home with 3 minutes left and stops. `;reimshot tutelage` (what `;fizzcycle reim orb` passes) spends a charge only on a Gift of Lumnis or Fash'lo'nae's Tutelage. `;reimshot repeat` (off by default: charges cost real money) instead rests until the mind is empty and starts the next quest, one charge each, only while `EXP` shows Fash'lo'nae's Tutelage. A rest takes you to the inn once; walk off and it waits for you. If you're AFK (`afk_now`) when it finishes, or stops itself, it waits 60 seconds (`;afk off` to stay) and has `deadexit` quit the game. `;reimshot status` / `notask`. `;reimshot once` is one trip for `fizzcycle reim` (ends quietly, never logs out); `;reimshot check` only says whether a trip could start; add `tutelage` to either and a charge is spent only while `EXP` shows the Tutelage (the free entry and a running quest need no check). | requires bigshot Before a trip that needs an orb charge it checks for an orb in your boot, and stops there if there is none. |
| `reimesc.lic` | Panic button for the Vault Entry (Emperor/Empress): `go rhimar door` (stands first if you're down), then walks you all the way out of Reim area by area through the gates (never through the vault's blocked golden door, which `go2` loves), fighting what's in each room first and healing under 75%; kills `fizzreim`/`treim` first so they don't walk you back in. `;reimesc stay` stops after the door. REIM CAMP is refused inside the castle. | no |

### Events

| Script | What it does | Bigshot |
|---|---|---|
| `fizzabyss.lic` | Ebon Gate Arena of the Abyss runner: fork of Hexbane's `abyssx`, but runs `Fizzleworth-attack-arena` directly each round instead of `;bigshot quick` (which re-ran the whole hunting setup every call and cost a minute mid-fight). Own settings file `fizzabyss.yaml`. | no bigshot |
| `fizzguide.lic` | Ebon Gate "Welcome to Evermore Hollow" guidebook tour: fork of `guidebookquest.lic` (v1.54.0). Accepts the quest itself if QUEST still lists it as Available, restarts Chapter 1 at the town hall clerk, and stops instead of looping when a chapter keeps reading as incomplete. Shares the original's per-character data files. | no bigshot |
| `fizzdusk.lic` | Duskruin arena runner: fork of Tysong's / Nylis' `tdusk`. Fights waves, loots, recovers from death, runs waggle / prep / rest between runs, appraises and lockers valuables. Setup: `;fizzdusk help`. Loads the per-character `*-duskattack.lic`. Shared by all characters. | can coexist (`using_bigshot`) |
| `bless_dreaven.lic` | During a Dreavening, keeps your weapons in hand so Dreaven's party blesses them (`;dreavening`'s eating stows the weapon and never readies it again). Kholac blesses the main-hand weapon twice, about 45 s apart; on his first whisper ("...move it to your main hand now.") it SWAPs a weapon in the left hand into the main hand, and on the second it swaps back, so a two-weapon fighter gets both blessed. Readies the READY list's secondary weapon (`ready 2weapon`) into an empty left hand once per visit. Characters who know Shield Bash (Noebbly) get their READY shield readied and swapped the same way, so it is blessed too; anyone else's shield is left alone. Lysandar (unarmed) gets his worn gloves, then his boots, blessed instead of his cestuses. A bow, which READY WEAPON puts in the left hand, is swapped into the main hand (Davu). Davu also whispers Dreaven `add 304` once ever, to opt in to the weapon bless. On only in Dreaven's room, does nothing elsewhere. Was `dreavening_weapon.lic` until 12/20. | `bless_gear` |
| `bless_gear.lic` | Puts back on what `bless_dreaven` took off to have blessed (Lysandar's gloves and boots), even after a relog. Run by `bless_dreaven`, `Lysandar-prep`, `Lysandar-prerest` and `Davu-prerest`; also restarts a `bless_dreaven` older than its file. Does nothing when nothing is off. | - |
| `*-duskattack.lic` | Per-character arena attack routines: `Fizzleworth-`, `Salvi-`, `Picko-`, `Felixopedes-` (see the character sections). | - |
| `dusk_locker.lic` | The locker logic `fizzdusk` uses, as a manual command. See [Gems](#gems). | - |
| `raffle_watch.lic` | Raffle alerts. See [Utility](#utility). | - |
| `brayquest.lic` | Inquisition event opening quest. See [Quest](#quest). | - |

## Bigshot integration

[Bigshot](https://gswiki.play.net/Lich:Script_Bigshot) (`;bigshot`, a community script that is not in this repo) runs the hunt: it picks a target, moves,
loots, rests when low, and walks home. Nothing in this repo replaces it. These scripts plug into it in five ways.

### 1. Hunting commands (`script <name>` in a bigshot profile)

Each one is a *custom attack routine*. Add it to a bigshot hunting-commands list as a single command, e.g.
`script Salvi-attack`. Bigshot pauses itself, runs the script once against the target it already has locked, then
resumes to loot, wander or retarget. The script makes **one attack decision per call and returns**; bigshot
re-invokes it every pass while the target is up. Death is read from `GameObj` status, the way bigshot does it.

| Script | Character |
|---|---|
| `Brayis-attack` | Brayis (Warrior) |
| `Fizzlestiks-attack` | Fizzlestiks (Bard) |
| `Felix-attack` | Felixopedes (Empath) |
| `Eepo-attack` | Eepo (Rogue) |
| `Fizzleworth-attack-base`, `-cat`, `-ultima` | Fizzleworth (Sorcerer); pick one per profile |
| `Htrow-attack` | Htrowelzzif (Sorcerer, sword and shield) |
| `Picko-attack`, `Picko-attack-fire` | Picko (Wizard) |
| `Noebbly-attack` | Noebbly (Paladin) |
| `Salvi-attack`, `Salvi-attack-web` | Salvi (Cleric) |

The Wizard and Cleric routines that run out of mana fall back to Symbol of Mana, then a wand, and if no wands are
left they set bigshot's rest flag (`$bigshot_should_rest`).

### 2. Callable by bigshot with an explicit target

`reanim` (`;reanim <#id>`) and `fizzsac` (`script fizzsac target 719`) accept a target from bigshot, and also work
by hand during a hunt without one.

### 3. Companions that watch, pause or steer bigshot

Started from the `-prep` / `-prerest` scripts (or autostarted) and left running. They pause `bigshot` and `go2` while
they act, or set bigshot's rest flag.

| Script | What it does to bigshot |
|---|---|
| `deadexit` | Quits the game if you die while bigshot is running. |
| `Fizzleworth-lifeguard` | Pauses bigshot/go2/attack scripts for Symbol of Return, then tells bigshot to rest. |
| `child_watch` | Pauses bigshot and kills the attack scripts/go2 to escort a rescue child out with echild, then tells bigshot to rest. |
| `Fizzleworth-anim-cleanup` | Fires the moment bigshot's status says "hunt over, heading to rest"; freezes bigshot/go2 while it dismisses the animate. |
| `Fizzleworth-webward` | Pauses bigshot/go2 to clear a web hazard. |
| `Fizzleworth-witchguard` | Sets bigshot's `$bigshot_flee` while a Rift hazard is in the room, so it flees through its normal path. |
| `eloot_guard` | Pauses bigshot while it puts a stuck item away out hunting, and unpauses eloot. |
| `wander_safe` | Not a companion, but what `fizzsac` and `sac4mana` call: kills a hung `ewander` after 60 s so bigshot isn't left waiting behind it. |
| `sac4mana`, `mdemon_refresh` | Pause bigshot while they refill mana or refresh the demon. |
| `playsongs` | Optional (`playsongs_pause_for_bigshot`): pauses only while bigshot is hunting (reads bigshot's `$bigshot_status`). |
| `Fizzlestiks-disarmguard` | On a disarm, pauses bigshot while it searches for the weapon, then resumes, sets the rest flag, or stops bigshot. |
| `fizzarts` | Drives a bigshot-based workflow; requires bigshot. |

### 4. Read bigshot's profile settings

These don't touch bigshot at run time; they look up its active profile (`UserVars.op`) so the two stay in sync.

| Script | What it reads |
|---|---|
| `Picko-prerest`, `Salvi-prerest`, `buyitems` | `fresh_wand_container`: where fresh wands are staged. |
| `charge_me_up_scotty` | `dead_wand_container` and `fresh_wand_container`. |
| `bard-bot`, `tackle-bot` | The character's bigshot `resting_room_id`, to tell whether they are in town. These are **not** hunting commands; they support someone else's bigshot group hunt. |
| `Fizzleworth-manalog` | Logs the same mana percent that bigshot compares against `oom`. |

### 5. Rest-chain scripts

A profile's `resting_commands` runs a `-prerest` script (the Fizzlestiks profiles do exactly that) and its
`hunting_prep_commands` run the `-prep`. The `-prerest` scripts share a set of helper steps, normally in this order:

| Step | Role |
|---|---|
| `unlost` | First line: if Lich can't tell which room you're in, walk exits until it does; stops bigshot if it can't. |
| `bounty_chooser deliver` | Salvi only: hand in a rescued child before the shopping walk. |
| `go4heal` | If you're hurt and the empath at her Thrak Inn table (`healtable`) can help, get healed there first (all but Felixopedes and Hylotic). |
| `eherbs` / `ecure` | Heal (outside script; Felixopedes uses `ecure`, Hylotic `fcure`); again after `ewaggle`, in case it overextended. |
| `clumpbreak` | Fizzleworth only: open Reim excrement clumps and take the coins before `eloot` can break them. |
| `eloot_guard` | Started (stays running): unsticks eloot when its containers are full. |
| `diskwait` | Wait for the floating disk before the sell. |
| `eloot sell` (or `stow_the_shiny sell`) | Sell loot; valuables over your limits go to the locker. |
| `unburden` | Sell again if a pool box is still in hand. |
| `sell_extras` | Sell loot kept past its limit, and spent wands. |
| `bounty_chooser` / `undead_bounty` | Take or keep a bounty that suits the hunting ground. |
| `buyitems` | Restock the rub items. |
| `ewaggle`, `timequit` | Spell up, then quit if it is the quit hour. |
| `playsongs` | Only if `afk_now` is false. |

### Not bigshot-related

The `*-duskattack` routines and `fizzdusk` run the Duskruin arena, where bigshot is not in the loop (`fizzdusk`
tracks `using_bigshot` only so the two don't fight over targets).

## Shared settings and outside dependencies

**UserVars used across scripts**

| Setting | Used by |
|---|---|
| `UserVars.fizzdusk` (hash) | `fizzdusk` and every `*-duskattack`, plus `dusk_locker`. Persisted per character; don't rename keys without a migration (see the `resting_script` / `fizzprep_script` migrations in `fizzdusk.lic`). |
| `afk_now` | `deadexit` and the `-prerest` / `-prep` scripts' `playsongs` gate. Unset counts as AFK (music off, `deadexit` armed). Set it with `;afk off` / `;afk on`. (A stray `afk_on` is read by nothing.) |
| `instrument`, `playsongs_pause_for_bigshot` | `playsongs`: default instrument (`;vars set instrument=lute`) and the opt-in bigshot pause. |
| `items_to_buy` | `buyitems`. |
| `scroll_buff_spells`, `scrollsack`, `vibrantscrollsack` | `scrollbuff3`, `scrollinv`, `fizzfuse`, the `-prep` scripts. |
| `lifeguard` | `;vars set lifeguard=off` disables `Fizzleworth-lifeguard`. |
| `lifeguard_climb_enc` | `Fizzleworth-lifeguard`: encumbrance % at which go2 is stopped before a landslide climb (default 50, 0 = off). |
| `lifeguard_climb_cap` | `Fizzleworth-lifeguard`: damaging landslide-climb falls in 10 minutes before it pauses go2 (default 4, 0 = off). |
| `prep_max_encumbrance` | `Fizzleworth-prep`: encumbrance % at which the hunt is held after prep (default 45, 0 = off). |
| `child_rescue` | `;vars set child_rescue=off` disables `child_watch` (default on). |
| `wander_safe_limit` | `wander_safe`: seconds before a running `ewander` is killed (default 60). |
| `data/GSIV/<Char>/bounty_chooser.yaml` | `bounty_chooser`: allowed creatures, areas, gem towns when run without arguments. |

**Globals shared between scripts**

| Global | Set by, read by |
|---|---|
| `$condemn_charges`, `$condemn_progress`, `$condemn_max`, `$condemn_every` | Set by `condemn_charges`; read by `Salvi-attack` and `Salvi-attack-web`. |
| `$reserve_spells` | Set by `reservecheck`; read by `Picko-attack-fire`. `nil` means unknown, so it tries everything. |
| `$bigshot_flee`, `$bigshot_should_rest` | Bigshot's own flags. `Fizzleworth-witchguard` sets the first; the Wizard and Cleric attack scripts, `Fizzleworth-lifeguard` and `child_watch` set the second. |
| `$reanim_animate_live`, `$ult_reanim_done` | Shared by `reanim`, `Fizzleworth-attack-ultima`, `Fizzleworth-prep` and `sac4mana`. |

**Scripts from outside this repo** that these depend on: `bigshot`, `eloot`, `eherbs`, `ewaggle`, `go2`, `qverb`,
`foreach`, `ewander`, `echild` (for `bounty_chooser`), `animate_refresher` (for `fizzanim`), `dreavening` (for
`bless_dreaven`), `ecure` (for `fortune`), `autostart` (for `deadexit`).

## Published scripts and share candidates

A script is published to the Lich public repo when it is symlinked one directory up
(`scripts/<name>.lic -> custom/<name>.lic`). Currently:

| Script | Note |
|---|---|
| `undead_bounty.lic` | v1.11 |
| `fizzfuse.lic` | v1.5 (`name: infuse`) |
| `summond.lic` | v0.7 |

Candidates to share next, based on whether the script has a full metadata header (author, name, game, tags,
requires, version) and how tied it is to Fizzleworth's own setup. This is a read-through of the code, not a test
on a fresh character.

**Closest to ready** (full header, no character-specific logic):

| Script | Why |
|---|---|
| `deadexit` | No character coupling at all; useful to any bigshot user hunting unattended. |
| `fizzsac` | v1.0, standalone or driven by a bigshot target. The ignore-list for your own demon and animate is generic. It now calls `wander_safe` (as does `sac4mana`), so publish that with it or make the call optional. |
| `fizzport` | v0.2, full header, verified READ/TURN text. Works for any Sorcerer with Planar Shift (740) and rune books in a shiftsack. |
| `bounty_chooser` | v1.9, full header. A fork of the published `undead_bounty` with its own yaml settings, so it could go out alongside it or be offered upstream as an option. |
| `orb_check` | v0.2, works for any Sorcerer with Phase (704). |
| `mdemon_refresh` | v0.2. Calls `fizzfuse` for runestones, which is already public, so it pairs well with it. |

**Nearly there:**

| Script | What's missing |
|---|---|
| `charge_me_up_scotty` | Full header, Wizard only. The Charge Item (517) orb and rub game text is not yet verified live (only the 405 text is), so hold until it is. |
| `brayquest` | Full header but v0.1 and event-specific. |
| `fizzlesson` | Full header, v0.2, but only useful to Sorcerer Guild members doing Illusions teaching tasks. |
| `verlok_raven` | Full header, v0.1, niche (one disguise on one demon type). |
| `aishan_dog` | Full header, v0.1, niche (one disguise on one demon type); not run live yet. |

**Needs work first:**

| Script | What's missing |
|---|---|
| `reanim`, `sac4mana` | Hard-coded to Fizzleworth's setup: `sac4mana` checks the `Fizzleworth-attack-*` script names, and both share globals (`$reanim_animate_live`, `$ult_reanim_done`) with the `Fizzleworth-*` scripts. Decouple before sharing. |
| `wander_safe`, `eloot_guard`, `diskwait`, `unburden`, `sell-ingot`, `incarceration` | Generic, but no metadata header. `eloot_guard`, `diskwait` and `unburden` work around eloot 2.14.1 behaviour, so check whether eloot itself has fixed it first. |
| `condemn_charges`, `reservecheck`, `sanctify_runestaff`, `fizzanim`, `bless_dreaven` | No metadata header. The first three exist to feed one character's scripts (Salvi, Picko), and `fizzanim` assumes the Sorcerer animate setup. |
| `orb_jars` | Full header (v0.1), but uses a fixed jar list and assumes Fizzleworth's locker layout (deep chest and trunk). |
| `son-puz`, `son-sell`, `ppl` | Built from your own Sonreeva logs for one dungeon; no metadata header. |
| `exp_check`, `raffle_watch` | Handy Discord-webhook notifiers, but no metadata header. `raffle_watch` defaults its prize regex to Sorcerer demon-rune prizes (configurable with `raffle_watch_regex`). |
| `total_recall`, `scrollinv`, `buyitems`, `4hourquit` | Generic utilities with no (or partial) metadata header. Check the public repo for existing equivalents first. |
| `fizzdusk`, `fizzarts`, `fizzlevel` | Forks of `tdusk`, `blackarts` and `auto-level`. `fizzdusk` lacks `game:` and `requires:` in its header; `fizzarts` and `fizzlevel` have no metadata block. Confirm the upstream credit and license before release. |

Not candidates: `scrollbro`, `scrollbuff3` and `fizzvoln` are other authors' work already public, and everything
named `Charname-*` is specific to one character.

## Adding a new script

1. **Name it.** Character-specific: `Charname-suffix.lic`. Community-release fork: lowercase project name. Otherwise a descriptive name.
2. **Header.** Line 1 is the filename; follow with a one-paragraph purpose and usage. Add `author`, `name`, `game: gemstone`, `tags`, `requires` and `version` for anything meant to be shared.
3. **Module.** Hyphen-less CamelCase of the filename (`Salvi-prep.lic` is `module SalviPrep`).
4. **Bigshot attack routines** do one decision per call and return; never loop waiting for the target to die.
5. **Add a row to this README** under the right character or category, and mark its bigshot link.
6. **Renaming a script?** `git mv` it, update the header and module, then grep for the old name in `Script.run`/`Script.start` calls, config defaults and help text (the old name often lives in a `UserVars` default).

License: GPL v3 (see `LICENSE`).
