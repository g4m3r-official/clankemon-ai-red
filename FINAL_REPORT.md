# Clankemon: AI Red — FINAL REPORT

## Deliverable
- ROM: `clankemon-ai-red-FINAL.gba` (1048576 bytes, 1 MiB)
- SHA-256: `0243a9ef20e6ad1e18b95034fe45f5c0ab3e33cc54f60a4df7168d6b24fbfd66`
- Previous v4 ROM/checkpoint kept unchanged.
- Contact sheet: `final_contact_sheet.png`; all-maps preview: `final_maps_preview.png` (reference render of the 56 maps, not a game asset).

## What the game is
A complete English GBA adventure inside The Owner's computer. Clanker wakes in Prof. BIOS's lab,
learns viruses escaped quarantine, earns 8 Access Keys from component-town Administrators,
fights Team Trojan, then reaches the BIOS Core Secure Boot choice and the Windows Update finale.

## Controls
- D-pad: move / menu cursor (tap = turn, hold = walk)
- A: talk, confirm, read signs, use terminal
- B: back / cancel evolution at its start
- START: iPhone Duo menu (Viruses / iPhone Duo Dex / Bag / Save / Options / Close); skip intro
- L/R or Left/Right in shop: change quantity

## Campaign walkthrough / progression
1. Intro cutscene (Prof. BIOS + mysterious The Owner). Starter Bulbasaur.exe Lv5, iPhone Duo, 10 Floppies, 5 Patches, 500 coins.
2. Power Supply Town — gym trainer Watt, Administrator Voltan (Rattata Lv9, Pikachu Lv11) -> VOLT KEY. East gate opens.
3. Trace 01 -> RAM City — Memoria (Abra/Slowpoke/Kadabra) -> MEMORY KEY. Team Trojan grunt on Trace 02.
4. SSD Archive — Archivist (Geodude/Onix/Graveler) -> ARCHIVE KEY. Tux Linux static encounter here.
5. Cooling — Frostbyte (Seel/Dewgong/Cloyster) -> FROST KEY. Articuno static.
6. Network Port — Netta (Magnemite/Magneton/Electrode) -> NET KEY. Team Trojan grunt in town; Lapras + Zapdos statics.
7. GPU City — Pixela (Ninetales/Arcanine/Alakazam) -> PIXEL KEY. Moltres static.
8. CPU Capital — Kernel (Machoke/Rhydon/Machamp) -> KERNEL KEY. Team Trojan Admin on Trace 06; Porygon static.
9. BIOS Core — Biosh (Haunter/Hypno/Gengar) -> BOOT KEY. East gate (8 keys) -> Windows Update finale room.
10. Finale terminal: SECURE BOOT choice.
    - YES: update 25% Patch -> 50% Restart -> 75% Driver -> 99% Final Boss (Elite Four), good ending, credits, postgame free roam in BIOS Core. Mewtwo/Mew statics wait in the finale room.
    - NO: Blue Screen / overheat bad-ending cutscene, credits, then return to before the choice (no softlock).

Every town has 5 interiors (lab/house, Repair Center, Data Shop, house, gym), residents with English
dialogue, signs, a brown-grey dust patch (dirt in the computer) with wild viruses, an item pickup,
and east/west Trace gates gated by Access Keys. Routes have 2 trainers, dust fields, signs and pickups.

## Systems
- 152 species: all 151 Gen-1 viruses (computer names) + Tux Linux #152, front/back 64x64 sprites,
  party icons, dual types, base stats, catch rates, EXP yields, learnsets, evolutions
  (level / evolution chips / Link Cable trade substitute; Eevee branches by chip).
- Dex on the held iPhone Duo: 152 entries, seen/caught, types, evolution info.
- Party max 4; HDD storage 96 (4 folders x 24) at PC terminals: deposit / withdraw / swap.
  Catching with a full party sends the virus to HDD automatically.
- Battle: 151 moves with PP, full Gen-1 type chart with dual types, status
  (poison/paralysis/burn/sleep/freeze/confusion), stat stages, drain/recoil/heal,
  priority moves, speed order, Struggle, trainer AI, EXP (active full, rest of party half),
  level-up move learning, post-battle evolution animation (B cancels).
- Catching: Floppy / HD Disk / Pendrive / SSD (guaranteed), status and HP bonuses, 3 shakes.
- Items (19): catch disks, Patch/Super+/Hyper+, Antivir, Restart (revive), Full+, Escape,
  Repel, Overclk, Fire/Water/Thunder/Leaf/Moon chips, Link Cable. Shops stock more per town.
- Money from wild/trainer wins; Repair Centers heal HP/PP/status free and set respawn;
  blackout heals, halves money, respawns at last Repair Center.
- Gifts: Charmander (1 key), Squirtle (2), Omanyte + Kabuto (3), Hitmonlee + Hitmonchan (4), Eevee (5).
- Statics: Snorlax, Lapras, Porygon, Articuno, Zapdos, Moltres, Mewtwo, Mew, Tux Linux.
- Save SRAM v5: map/position/facing, story+trainer+gift+static+pickup flags, keys, party, HDD,
  items, money, dex seen/caught, repel, play time, options; checksum + range validation;
  CONTINUE/NEW GAME on title; v4 saves migrate.
- Audio: GBA square-wave music (town/battle loops) and jingles (menu/heal/catch/evolution/etc.),
  mutable in Options. Title screen, options (sound, text/evolution speed), credits, postgame.

## Species availability (wild dust tables)

- **Power Supply Town**: Caterpie Bug Lv3-6, Weedle.exe Lv3-6, Pidgey Drone Lv3-6, Rattata Mini Lv3-6, Pikachu Volt Lv4-6, Ekans.py Lv4-6, Sandshrew SSD Lv4-6, Vulpix Firefox Lv4-6
- **Trace 01**: Metapod ZIP Lv6-9, Kakuna LAN Lv6-9, Spearow.exe Lv7-10, Fearow Turbo Lv7-10, NidoranM AI Lv7-10, NidoranF AI Lv7-10, Zubat Sonar Lv6-9, Oddish.exe Lv7-10
- **RAM City**: Abra VPN Lv9-13, Machop Gym Lv9-13, Bellsprout.exe Lv9-13, Tentacool USB Lv10-13, Geodude SSD Lv9-13, Ponyta Turbo Lv10-13, Slowpoke AFK Lv9-13, Magnemite USB Lv10-13
- **Trace 02**: Clefairy RGB Lv12-16, Jigglypuff MP3 Lv12-16, Paras Bug Lv12-16, Venonat Pixel Lv12-16, Diglett Drill Lv13-16, Meowth Coin Lv12-16, Psyduck.exe Lv13-16, Mankey Rage Lv13-16
- **SSD Archive**: Growlithe K9 Lv15-19, Poliwag.exe Lv15-19, Kadabra.exe Lv16-19, Machoke Pro Lv16-19, Weepinbell RAM Lv15-19, Tentacruel Pro Lv16-19, Graveler RAM Lv15-19, Magneton RAID Lv16-19
- **Trace 03**: Farfetch'd Pro Lv18-22, Doduo Dual Lv18-22, Seel.exe Lv18-22, Grimer.exe Lv18-22, Shellder ZIP Lv19-22, Gastly Glitch Lv18-22, Onix SSD Lv19-22, Drowzee.exe Lv18-22
- **Cooling**: Krabby.exe Lv21-25, Voltorb.exe Lv21-25, Exeggcute RAM Lv21-25, Cubone.exe Lv22-25, Lickitung.exe Lv22-25, Koffing.exe Lv21-25, Rhyhorn Tank Lv22-25, Chansey Medic Lv22-25
- **Trace 04**: Tangela.exe Lv24-28, Kangaskhan Pro Lv25-28, Horsea.exe Lv24-28, Goldeen RGB Lv24-28, Staryu Pixel Lv24-28, Mr. Mime.exe Lv25-28, Scyther Turbo Lv25-28, Jynx.exe Lv25-28
- **Network Port**: Electabuzz Volt Lv27-31, Magmar RTX Lv27-31, Pinsir Pro Lv27-31, Tauros Turbo Lv28-31, Magikarp.exe Lv25-30, Eevee OS Lv27-31, Porygon AI Lv27-31, Ditto Ctrl+C Lv27-31
- **Trace 05**: Omanyte.exe Lv30-34, Kabuto.exe Lv30-34, Aerodactyl Jet Lv31-34, Snorlax AFK Lv31-34, Dratini.exe Lv30-34, Dragonair Pro Lv32-35, Lapras Pro Lv31-34, Chansey Medic Lv30-34
- **GPU City**: Charmander RTX Lv33-37, Squirtle H2O Lv33-37, Bulbasaur.exe Lv33-37, Raichu OC Lv34-37, Clefable Neo Lv34-37, Ninetales VPN Lv34-37, Arcanine Turbo Lv34-37, Alakazam AI Lv35-38
- **Trace 06**: Gengar Trojan Lv36-40, Machamp Ultra Lv36-40, Golem CPU Lv36-40, Magneton RAID Lv36-40, Dodrio Triple Lv36-40, Dewgong Frost Lv36-40, Muk Toxic Lv36-40, Cloyster Armor Lv36-40
- **CPU Capital**: Hypno AI Lv39-43, Kingler Ultra Lv39-43, Electrode Boom Lv39-43, Exeggutor RAM Lv39-43, Marowak Pro Lv39-43, Hitmonlee Turbo Lv40-43, Hitmonchan Pro Lv40-43, Weezing Toxic Lv39-43
- **Trace 07**: Rhydon Ultra Lv42-46, Seadra Turbo Lv42-46, Seaking Ultra Lv42-46, Starmie RGB Lv42-46, Gyarados Ultra Lv43-46, Dragonite Turbo Lv44-47, Venusaur Pro Lv43-46, Charizard Ultra Lv43-46
- **BIOS Core**: Blastoise SSD Lv45-49, Butterfree WiFi Lv45-49, Beedrill Turbo Lv45-49, Pidgeot Mach Lv45-49, Raticate Max Lv45-49, Arbok Virus Lv45-49, Sandslash Pro Lv45-49, Golbat Radar Lv45-49

Plus gifts, statics and evolutions above. Automated audit confirms every one of the 152 species is
obtainable (wild/gift/static/evolution) — `missing_obtainable=[]`.

## Tests performed
- Static audit (`engine/tools/audit_final.py`): 56 maps, 113 NPCs (<=8/map, none on solid tiles,
  no duplicates), doors/gates, BFS reachability of towns/routes/interiors/finale, reachable dust,
  pickups on item tiles, all 152 front/back/icon assets exist, all species obtainable,
  max save 1796+2 bytes. Result: AUDIT OK, no warnings.
- Build: clang ARM7TDMI + ld.lld, zero warnings, 1 MiB ROM, header checksum 0xD9.
- Emulator (VisualBoyAdvance 1.8 headless, Xvfb+xdotool, screenshots inspected):
  title/new game, intro cutscene pages, lab, town scrolling, iPhone Duo menu/Dex/bag,
  wild encounter + catch with full party -> HDD, gym trainer Watt battle, leader Voltan battle
  (moves/PP/damage/messages), shop purchase, locked east gate message, route walk + warp to next town,
  BIOS Core town, Thunder-chip evolution Pikachu->Raichu, HDD terminal deposit/withdraw,
  save -> restart -> CONTINUE, finale terminal Secure Boot choice, NO bad ending -> credits -> return,
  YES update dialog -> Elite 25% battle. Debug ROMs (CLANK_DEBUG 1-10) used for scenarios;
  final ROM contains no debug setup.
- Not fully playtested end-to-end by hand: every individual gym/route battle and the full
  Elite Four gauntlet to the good-ending credits were verified by code path + partial emulator
  runs (25% battle) and static audits, not by a complete manual playthrough. Balance (leader/Elite
  levels vs party-of-4 with EXP share) is tuned generously but not Monte-Carlo verified.

## Bugs found and fixed during final QA
- Finale terminal unreachable (PC/machine tiles swapped) — fixed, both endings retested.
- Item names truncated/overlapping in bag/shop — shortened names.
- Player HP text clipped at 3 digits — plate layout adjusted.
- Route floor rendered water-blue — changed to PCB green.
- Compiler warnings (misleading indentation, unused vars) — cleaned to zero.
- Earlier engine fixes: .data copy in crt0, save v5 sizing/bitsets, queue overflow guards,
  Struggle anti-softlock, speed/priority turn order, burn attack halving, status catch bonus.

## Known limitations
- Towns share building geometry (distinct floors/roofs/props/NPCs/wild tables/shops per town).
- NPCs stand in place (turn to face player); trainer sight triggers battles.
- Some exotic move effects are approximated (flinch/trap/charge/transform etc. act as plain
  damaging/status moves; fixed-damage/OHKO/self-faint/Rest are implemented).
- Music is simple square-wave loops, not composed tracks.
- Text-speed option affects evolution animation length; dialogue is A-advanced.
- Fossil/Hitmon gifts give both options instead of a choice.
