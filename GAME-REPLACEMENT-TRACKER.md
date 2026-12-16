# NOVA Offline Game Replacement Tracker

> **Objective:** Find legally usable, self-contained local builds for every game in NOVA so the library can operate without depending on third-party game-hosting websites.

_Last updated: 15 December 2026_

## Dashboard

| Collection metric | Count |
|:--|--:|
| Total games tracked | **108** |
| Already local in NOVA | **30** |
| Still needing a replacement | **78** |
| Games with at least one source lead | **34** |
| Games without a recorded source lead | **44** |
| Candidate builds verified by file inspection | **4** |
| Replacements tested and confirmed offline | **0** |

**Current result:** 34 games have at least one possible source lead. Four candidates have passed file-level inspection. No replacement has yet been confirmed working offline.

## Status guide

| Status | Definition |
|:--|:--|
| **Already local** | NOVA already has a local game build or path. |
| **Not researched** | No replacement source has been recorded. |
| **Lead found** | A filename, folder, or possible title match exists; identity and functionality remain unverified. |
| **Candidate verified** | The game identity and expected files have been checked. Offline operation is not yet proven. |
| **Offline verified** | The build was tested locally without depending on the original hosted game site. |
| **Blocked** | A candidate exists but cannot currently be used because of missing files, dependencies, licensing, or another blocker. |
| **No match found** | Research was performed but no suitable candidate was located. |

## Research standards

1. Each NOVA game appears once in the collection inventory. Gifted calendar games are included as separate entries.
2. Every repository audit must compare against all **78 games needing replacements**—both regular NOVA games and Gifted games.
3. Record alternate repositories and paths on the existing game entry; do not inflate unique-game totals.
4. Filename and folder matches are leads only. Confirm game identity and inspect required files before marking a candidate verified.
5. Mark a replacement **Offline verified** only after a successful local test that does not depend on the original hosted game site.
6. Preserve repository links and exact paths so findings can be revisited.

## Collection inventory

The inventory combines the base catalog from [NOVA-8 `website/data/games.json`](https://github.com/conmanclos/nova-8/blob/main/website/data/games.json) with all 19 Gifted calendar entries from [`website/js/nova-gifted.js`](https://github.com/conmanclos/nova-8/blob/main/website/js/nova-gifted.js). The base catalog excludes the Vote placeholder and platform/directory launchers (Amazon Luna, Newgrounds, Steam, GeForce NOW, Two Player Games, and Windows 96). Gifted entries are separate from `games.json`.

A local NOVA path does not, by itself, prove that every dependency works offline.

| Game | Collection | Current NOVA URL / path | Current setup | Status | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Nova Eaglercraft | Main library | `https://main.nova-7.pages.dev/website/games/nova-eaglercraft/` | Local NOVA build | Already local | Existing local game folder/build |
| Burrito Bison | Main library | `https://burritobisononline.gitlab.io/file/` | Hosted / external | Not researched | Needs offline replacement |
| Escape Road 2 | Main library | `https://azgames.io/escape-road-2.embed` | Hosted / external | Lead found | Possible folder-name/franchise match in Jannes-Br/OfflineArcade: `games/escape-road/`; game identity and offline operation not verified. |
| Equinox | Main library | `https://equinox.space/` | Hosted / external | Not researched | Needs offline replacement |
| Basket Bros | Main library | `https://main.nova-7.pages.dev/website/games/basket-bros/` | Local NOVA build | Already local | Existing local game folder/build |
| Dune Dash | Main library | `https://playgroundfree.github.io/dune/` | Hosted / external | Not researched | Needs offline replacement |
| Super Liquid Soccer | Main library | `https://main.nova-7.pages.dev/website/games/super-liquid-soccer/` | Local NOVA build | Already local | Existing local game folder/build |
| Google Solitaire | Main library | `https://www.google.com/logos/fnbx/solitaire/standalone.4.html?hl=vi&origin=www.google.com` | Hosted / external | Not researched | Needs offline replacement |
| Wrestle Bros | Main library | `https://main.nova-7.pages.dev/website/games/wrestle-bros/` | Local NOVA build | Already local | Existing local game folder/build |
| FNAF 1 | Main library | `https://run3.io/popgame/fnaf/fnaf1/` | Hosted / external | Lead found | Possible filename/title alias in mtreasur0133-tech/gnmath-html-games: `games/Five Nights at Freddy's.html`; exact game identity, required files, and offline operation not verified. |
| Baseball Bros | Main library | `https://main.nova-7.pages.dev/website/games/baseball-bros/` | Local NOVA build | Already local | Existing local game folder/build |
| angry birds | Main library | `https://angrybirdsonline.gitlab.io/file/` | Hosted / external | Lead found | Filename matches in Hiberno/gameshub (`offline/angrybirds.html`) and mtreasur0133-tech/gnmath-html-games (`games/Angry Birds.html`); game identity, required files, and offline operation not verified. |
| Hollow Knight | Main library | `https://unblockedgames88.gitlab.io/h2/hollow-knight/` | Hosted / external | Not researched | Needs offline replacement |
| COD Zombies | Main library | `https://db.duck.theducklair.com/html/cod_zombies_portable/` | Hosted / external | Not researched | Needs offline replacement |
| Brawl Stars | Main library | `https://main.nova-7.pages.dev/website/games/brawl-stars/` | Local NOVA build | Already local | Existing local game folder/build |
| Brawl Guys | Main library | `https://main.nova-7.pages.dev/website/games/brawl-guys/` | Local NOVA build | Already local | Existing local game folder/build |
| Balatro | Main library | `https://55gms.com/misc/balatro/index.html` | Hosted / external | Not researched | Needs offline replacement |
| Escape Road 3 | Main library | `/website/games/escape-road-3.html` | Local NOVA build | Already local | Existing local game folder/build |
| Geo Dash | Main library | `https://web-dashers.github.io/` | Hosted / external | Lead found | Possible title/alias match in JeffreyHamilton6399/arcadia: `games/geometrydash/`; exact game identity, required files, and offline operation not verified. |
| Minecraft 1.12.2 Void | Main library | `https://avoids.surge.sh/game.html` | Hosted / external | Not researched | Needs offline replacement |
| StickWAR | Main library | `https://files.silvergames.com/flash/ruffle/player.php?id=382` | Hosted / external | Not researched | Needs offline replacement |
| Speed stars | Main library | `https://main.nova-7.pages.dev/website/games/speed-stars/` | Local NOVA build | Already local | Existing local game folder/build |
| Funny Shooter 2 | Main library | `https://html5.gamedistribution.com/rvvASMiM/a1b7ac4025214a5cb0bd01a4f675513a/index.html?gd_sdk_referrer_url=https%3A%2F%2Fsay.games%2Fen%2Faction%2Ffunny-shooter-2%2F&gd_zone_config=eyJwYXJlbnRVUkwiOiJodHRwczovL3NheS5nYW1lcy9lbi9hY3Rpb24vZnVubnktc2hvb3Rlci0yLyIsInBhcmVudERvbWFpbiI6InNheS5nYW1lcyIsInRvcERvbWFpbiI6InNheS5nYW1lcyIsImhhc0ltcHJlc3Npb24iOnRydWUsImxvYWRlckVuYWJsZWQiOnRydWUsImhvc3QiOiJodG1sNS5nYW1lZGlzdHJpYnV0aW9uLmNvbSIsInZlcnNpb24iOiIxLjUuMTgifQ%253D%253D` | Hosted / external | Lead found | Filename match in Hiberno/gameshub: `offline/funnyshooter2.html`; game identity, required files, and offline operation not verified. |
| 8 Ball Pool | Main library | `https://prod-web-pool.miniclip.com/mc?localmc` | Hosted / external | Not researched | Needs offline replacement |
| Coffee Shop | Main library | `https://culinaryschools.org/kids-games/coffee-shop/game.php` | Hosted / external | Not researched | Needs offline replacement |
| Helix Jump | Main library | `https://html5.gamedistribution.com/630d7b91a96145949f86128ce8f1c4eb/` | Hosted / external | Lead found | Filename match in Hiberno/gameshub (`offline/helixjump.html`) and folder match in JeffreyHamilton6399/arcadia (`games/helix/`); identity, required files, and offline operation not verified. |
| Snow Rider 3D | Main library | `/website/games/snow-rider.htm` | Local NOVA build | Already local | Existing local game folder/build |
| Territorial.io | Main library | `https://territorial.io` | Hosted / external | Lead found | Filename match in Hiberno/gameshub: `offline/territorialio.html`; game identity, required files, and offline operation not verified. |
| Stickman Hook | Main library | `https://main.nova-7.pages.dev/website/games/stickman-hook/` | Local NOVA build | Already local | Existing local game folder/build |
| Tunnel Rush | Main library | `https://main.nova-7.pages.dev/website/games/tunnel-rush/` | Local NOVA build | Already local | Existing local game folder/build |
| Tunnel Rush 2 | Main library | `https://main.nova-7.pages.dev/website/games/tunnel-rush-2/` | Local NOVA build | Already local | Existing local game folder/build |
| Minecraft Classic | Main library | `https://classic.minecraft.net` | Hosted / external | Not researched | Needs offline replacement |
| Learn to Fly | Main library | `https://main.nova-7.pages.dev/website/games/learn-to-fly/` | Local NOVA build | Already local | Existing local game folder/build |
| Learn to Fly 3 | Main library | `https://www.gameflare.com/embed/learn-to-fly-3/` | Hosted / external | Not researched | Needs offline replacement |
| YoHoHo.io | Main library | `https://yohoho.io/` | Hosted / external | Lead found | Filename match in CoolDude2349/Offline-HTML-Games-Pack: `offline/yohoho-io.html`; game identity, required files, and offline operation not verified. |
| Time Shooter 2 | Main library | `https://main.nova-7.pages.dev/website/games/time-shooter-2/` | Local NOVA build | Already local | Existing local game folder/build |
| Time Shooter 3: SWAT | Main library | `https://main.nova-7.pages.dev/website/games/time-shooter-3/` | Local NOVA build | Already local | Existing local game folder/build |
| Funny Shooter 3D | Main library | `https://ubgwtf.gitlab.io/funny-shooter/` | Hosted / external | Not researched | Needs offline replacement |
| Merge Fruit | Main library | `https://html5.gamedistribution.com/2dee9d404697435aa76111eb4015e1d5/` | Hosted / external | Not researched | Needs offline replacement |
| Jetpack Joyride | Main library | `https://main.nova-7.pages.dev/website/games/jetpack-joyride/` | Local NOVA build | Already local | Existing local game folder/build |
| DOOM | Main library | `https://arcader.com/roms/doom.html` | Hosted / external | Lead found | Filename/folder match in HTML5GameArchive/gfiles: games/doom/; not verified. |
| FNAF 2 | Main library | `https://main.nova-7.pages.dev/website/games/fnaf-2/` | Local NOVA build | Already local | Existing local game folder/build |
| FNAF 3 | Main library | `https://sussygamedeveloper.github.io/fnaf3/` | Hosted / external | Lead found | Filename matches in Hiberno/gameshub (`offline/fnaf3.html`) and mtreasur0133-tech/gnmath-html-games (`games/Five Nights at Freddy's 3.html`); exact version; game identity, required files, and offline operation not verified. |
| Run 3 | Main library | `https://www.coolmathgames.com/0-run-3/play` | Hosted / external | Lead found | Filename/folder matches in HTML5GameArchive/gfiles (`games/run3/`) and JeffreyHamilton6399/arcadia (`games/run3/`); game identity, required files, and offline operation not verified. |
| Subway Surfers: San Francisco | Main library | `https://main.nova-7.pages.dev/website/games/subway-surfers/` | Local NOVA build | Already local | Existing local game folder/build |
| Survivor.io | Main library | `https://html5.gamedistribution.com/rvvASMiM/f1c451e586c04b4c8cba01b0c50d9090/index.html` | Hosted / external | Not researched | Needs offline replacement |
| Slope | Main library | `https://main.nova-7.pages.dev/website/games/slope/` | Local NOVA build | Already local | Existing local game folder/build |
| Fortnite (Geforce NOW) | Main library | `https://play.geforcenow.com/mall/#/deeplink?game-id=46bfab06-d864-465d-9e56-2d9e45cdee0a` | Hosted / external | Not researched | Needs offline replacement |
| 1v1.LOL | Main library | `https://1v1-lolunblocked.gitlab.io/file/` | Hosted / external | Lead found | Filename/folder match in HTML5GameArchive/gfiles: games/1v1lol/; not verified. |
| Rocket Soccer | Main library | `https://main.nova-7.pages.dev/website/games/rocket-league/` | Local NOVA build | Already local | Existing local game folder/build |
| Among Us | Main library | `https://main.nova-7.pages.dev/website/games/among-us/` | Local NOVA build | Already local | Existing local game folder/build |
| Basket Random | Main library | `https://main.nova-7.pages.dev/website/games/basket-random/` | Local NOVA build | Already local | Existing local game folder/build |
| Bitlife | Main library | `https://main.nova-7.pages.dev/website/games/bitlife/` | Local NOVA build | Already local | Existing local game folder/build |
| BTD 4 | Main library | `https://en.gameslol.net/data/bloons-td-4/index.html` | Hosted / external | Lead found | Filename/folder match in HTML5GameArchive/gfiles: games/btd4/; not verified. |
| Chess.com | Main library | `https://chess.com` | Hosted / external | Not researched | Needs offline replacement |
| Cluster Rush | Main library | `https://clusterrush.io/game/cluster-rush/` | Hosted / external | Lead found | Filename/folder matches in HTML5GameArchive/gfiles (`games/clusterrush/`) and mtreasur0133-tech/gnmath-html-games (`games/Cluster Rush.html`); game identity, required files, and offline operation not verified. |
| Cookie Clicker | Main library | `https://main.nova-7.pages.dev/website/games/cookie-clicker/` | Local NOVA build | Already local | Existing local game folder/build |
| Crossy Road | Main library | `https://azgames.io/game/crossy-road/` | Hosted / external | Lead found | Filename/folder matches in HTML5GameArchive/gfiles (`games/crossyroad/`), sausi-7/games (`games/arcade/crossy-road/`), and JeffreyHamilton6399/arcadia (`games/crossyroad/`); identity, required files, and offline operation not verified. |
| Doge Miner | Main library | `https://dogeminer.se` | Hosted / external | Not researched | Needs offline replacement |
| Drift Boss | Main library | `https://www.mortgagecalculator.org/money-games/drift-boss/` | Hosted / external | Lead found | Filename matches in Hiberno/gameshub (`offline/driftboss.htm`) and mtreasur0133-tech/gnmath-html-games (`games/Drift Boss.html`); game identity, required files, and offline operation not verified. |
| Fallout 2 | Main library | `https://jonasz-o.itch.io/fallout2remake3d` | Hosted / external | Not researched | Needs offline replacement |
| Friday Night Funkin | Main library | `https://uploads.ungrounded.net/alternate/1528000/1528775_alternate_113347_r141.zip/` | Hosted / external | Lead found | Filename/folder match in HTML5GameArchive/gfiles: games/fridaynightfunkin/; not verified. |
| FNF - Lofi Mod | Main library | `https://fnf.kdata1.com/lofi-funkin/2/` | Hosted / external | Not researched | Needs offline replacement |
| FNF VS. Snorlax | Main library | `https://fnf.kdata1.com/snorlax/1/` | Hosted / external | Not researched | Needs offline replacement |
| JustFall.LOL | Main library | `https://just-fall-online.github.io/file/` | Hosted / external | Not researched | Needs offline replacement |
| Hole.IO | Main library | `https://hole-io.com/` | Hosted / external | Not researched | Needs offline replacement |
| Learn To Fly Idle | Main library | `https://www.gameslol.net/data/waflash/index.php?g=635` | Hosted / external | Not researched | Needs offline replacement |
| Monkey Mart | Main library | `https://main.nova-7.pages.dev/website/games/monkey-mart/` | Local NOVA build | Already local | Existing local game folder/build |
| Crazy Cattle | Main library | `https://crazy-cattle.co/game/crazy-cattle/` | Hosted / external | Not researched | Needs offline replacement |
| Moto X3M | Main library | `https://main.nova-7.pages.dev/website/games/moto-x3m/` | Local NOVA build | Already local | Existing local game folder/build |
| Online Soccer M. | Main library | `https://www.onlinesoccermanager.com/` | Hosted / external | Not researched | Needs offline replacement |
| Paper.io 2 | Main library | `https://main.nova-7.pages.dev/website/games/paper-2-io/` | Local NOVA build | Already local | Existing local game folder/build |
| Pixel Shooter | Main library | `https://ubgwtf.gitlab.io/pixel-shooter/` | Hosted / external | Not researched | Needs offline replacement |
| Google Baseball | Main library | `https://doodlebaseball.io/game/doodle-baseball/?v1` | Hosted / external | Lead found | Filename match in Hiberno/gameshub: `offline/googlebaseball.html`; game identity, required files, and offline operation not verified. |
| Deal or No Deal | Main library | `https://f.kbhgames.com/RS/game.php?r=//f.kbhgames.com/2018/swf/dondeal2.swf` | Hosted / external | Not researched | Needs offline replacement |
| Slither.io | Main library | `https://slither.io/` | Hosted / external | Lead found | Filename/folder matches in HTML5GameArchive/gfiles (`games/slitherio/`) and JeffreyHamilton6399/arcadia (`games/slither/`); game identity, required files, and offline operation not verified. |
| Smash Karts | Main library | `https://smashkarts.io/` | Hosted / external | Not researched | Needs offline replacement |
| Snowball.io | Main library | `https://games.crazygames.com/en_US/snowball-io/index.html` | Hosted / external | Lead found | Filename match in Hiberno/gameshub: `offline/snowballio.html`; game identity, required files, and offline operation not verified. |
| Stumble Guys | Main library | `https://www.stumbleguys.com/play` | Hosted / external | Not researched | Needs offline replacement |
| Supply Chain Idle | Main library | `https://chat.kongregate.com/gamez/0027/1653/live/index.html` | Hosted / external | Not researched | Needs offline replacement |
| Retro Bowl | Main library | `https://main.nova-7.pages.dev/website/games/retro-bowl/` | Local NOVA build | Already local | Existing local game folder/build |
| Kiomet | Main library | `https://kiomet.com` | Hosted / external | Not researched | Needs offline replacement |
| Vex 7 | Main library | `https://vex7.gitlab.io/file/` | Hosted / external | Lead found | Filename match in Hiberno/gameshub: `offline/vex7.htm`; game identity, required files, and offline operation not verified. |
| Happy Wheels | Main library | `https://html5.gamedistribution.com/55084fdaacba49cbaeeead2464733b72/` | Hosted / external | Lead found | Filename match in Hiberno/gameshub: `offline/happywheels.html`; game identity, required files, and offline operation not verified. |
| Google Snake Modded | Main library | `https://googlesnakemods.com/v/current/` | Hosted / external | Not researched | Needs offline replacement |
| Idle Startup Tycoon | Main library | `https://www.mortgagecalculator.org/money-games/idle-startup-tycoon/` | Hosted / external | Not researched | Needs offline replacement |
| Guess the Price | Main library | `https://guesstheprice.net/` | Hosted / external | Not researched | Needs offline replacement |
| Omega Nugget Clicker | Main library | `https://script.google.com/macros/s/AKfycbzjgnGGeTNL2DTjJzVx3WGvsLjEyA47O6xYss-ijTLWWwrQv9siK9Gn_QqNDlDkrc27/exec` | Hosted / external | Not researched | Needs offline replacement |
| Space Waves | Main library | `https://main.nova-7.pages.dev/website/games/space-waves/` | Local NOVA build | Already local | Existing local game folder/build |
| Cork7 | Gifted | https://cork7.com/ | Gifted calendar — hosted / external | Not researched | Gifted-only NOVA game (NOVA: GIFTED day 1); added from `website/js/nova-gifted.js`. Needs offline/local replacement research. |
| Ragdoll Hit | Gifted | https://game.azgame.io/ragdoll-hit-stickman/ | Gifted calendar — hosted / external | Not researched | Gifted-only NOVA game (NOVA: GIFTED day 2); added from `website/js/nova-gifted.js`. Needs offline/local replacement research. |
| Krillion | Gifted | https://krillion.io/ | Gifted calendar — hosted / external | Not researched | Gifted-only NOVA game (NOVA: GIFTED day 3); added from `website/js/nova-gifted.js`. Needs offline/local replacement research. |
| 17-0 | Gifted | https://perthirtysix.com/nfl/17-0 | Gifted calendar — hosted / external | Not researched | Gifted-only NOVA game (NOVA: GIFTED day 4); added from `website/js/nova-gifted.js`. Needs offline/local replacement research. |
| Drive Mad | Gifted | https://play.fancade.com/5F084A0BCE06B710?max_w=999999&max_h=9999999&istart=1 | Gifted calendar — hosted / external | Not researched | Gifted-only NOVA game (NOVA: GIFTED day 5); added from `website/js/nova-gifted.js`. Needs offline/local replacement research. |
| Mad Skills Motocross 2 | Gifted | https://pizzaedition.com/embed/madskillsmotocross2 | Gifted calendar — hosted / external | Not researched | Gifted-only NOVA game (NOVA: GIFTED day 6); added from `website/js/nova-gifted.js`. Needs offline/local replacement research. |
| Plants vs. Zombies | Gifted | https://emupedia.net/emupedia-game-pvz/ | Gifted calendar — hosted / external | Not researched | Gifted-only NOVA game (NOVA: GIFTED day 7); added from `website/js/nova-gifted.js`. Needs offline/local replacement research. |
| PolyTrack | Gifted | https://poly-track-online.github.io/polytrack/ | Gifted calendar — hosted / external | Not researched | Gifted-only NOVA game (NOVA: GIFTED day 8); added from `website/js/nova-gifted.js`. Needs offline/local replacement research. |
| Pokémon Emerald | Gifted | https://mkgamesdev.github.io/MKGBA2.0/launcher.html#pokemonemerald | Gifted calendar — hosted / external | Not researched | Gifted-only NOVA game (NOVA: GIFTED day 9); added from `website/js/nova-gifted.js`. Needs offline/local replacement research. |
| Undertale | Gifted | https://unblockedgames88.gitlab.io/u1/undertale-original/ | Gifted calendar — hosted / external | Not researched | Gifted-only NOVA game (NOVA: GIFTED day 10); added from `website/js/nova-gifted.js`. Needs offline/local replacement research. |
| Ragdoll Archers | Gifted | https://ragdollarchersonline.io/play/ragdoll-archers/ | Gifted calendar — hosted / external | Not researched | Gifted-only NOVA game (NOVA: GIFTED day 11); added from `website/js/nova-gifted.js`. Needs offline/local replacement research. |
| Doodle Jump | Gifted | https://doodlejump24.io/game/doodle-jump-gm/ | Gifted calendar — hosted / external | Lead found | Gifted-only NOVA game (NOVA: GIFTED day 12); added from `website/js/nova-gifted.js`. Filename match in stahllll/simple-games: `doodle-jump.html`; game identity, required files, and offline operation not verified. |
| Pong | Gifted | https://freepong.org/ | Gifted calendar — hosted / external | Lead found | Gifted-only NOVA game (NOVA: GIFTED day 13); added from `website/js/nova-gifted.js`. Filename match in stahllll/simple-games: `pong.html`; game identity, required files, and offline operation not verified. |
| Connect 4 | Gifted | https://www.calculators.org/games/connect-4/game.php | Gifted calendar — hosted / external | Lead found | Gifted-only NOVA game (NOVA: GIFTED day 14); added from `website/js/nova-gifted.js`. Filename match in stahllll/simple-games: `connect-four.html`; game identity, required files, and offline operation not verified. |
| Tetris | Gifted | https://www.edslap.com/amusements/Games/tetris/tetris.html | Gifted calendar — hosted / external | Lead found | Gifted-only NOVA game (NOVA: GIFTED day 15); added from `website/js/nova-gifted.js`. Filename match in stahllll/simple-games: `tetris.html`; game identity, required files, and offline operation not verified. |
| Tic Tac Toe | Gifted | https://tictactoe.ee/play | Gifted calendar — hosted / external | Lead found | Gifted-only NOVA game (NOVA: GIFTED day 16); added from `website/js/nova-gifted.js`. Filename match in stahllll/simple-games: `tic-tac-toe.html`; game identity, required files, and offline operation not verified. |
| 2048 | Gifted | https://play2048.co/ | Gifted calendar — hosted / external | Lead found | Gifted-only NOVA game (NOVA: GIFTED day 17); added from `website/js/nova-gifted.js`. Filename match in stahllll/simple-games: `2048.html`; game identity, required files, and offline operation not verified. |
| Asteroids | Gifted | https://html5.gamedistribution.com/rvvASMiM/52e833fa4f2545428cee62a2163025ef/index.html | Gifted calendar — hosted / external | Lead found | Gifted-only NOVA game (NOVA: GIFTED day 18); added from `website/js/nova-gifted.js`. Filename match in stahllll/simple-games: `asteroids.html`; game identity, required files, and offline operation not verified. |
| Whack-a-Mole | Gifted | https://plays.org/game/whack-a-mole/ | Gifted calendar — hosted / external | Lead found | Gifted-only NOVA game (NOVA: GIFTED day 19); added from `website/js/nova-gifted.js`. Filename match in stahllll/simple-games: `whack-a-mole.html`; game identity, required files, and offline operation not verified. |

## Candidate source register

This table consolidates candidate sources by NOVA game. Multiple repositories for the same game remain on the same game entry. A filename-only match is still a **Lead found**, not a verified replacement.

| NOVA game | Candidate / match | Repository | Exact file or folder path | Status | Verification notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Burrito Bison | Burrito Bison | https://github.com/Gams-Offline/Gams/tree/main | `g/g/burritobison/burritobison.html` plus bundled Unity data/scripts in `g/g/burritobison/` | Candidate verified | Complete game-specific HTML and large bundled data/loader files are present; offline behavior not independently tested. |
| Escape Road 2 | Escape Road (folder-name/franchise match) | https://github.com/Jannes-Br/OfflineArcade/tree/main/games/escape-road | `games/escape-road/` | Lead found | Folder name suggests the Escape Road series; exact version/game identity, required files, and offline operation not verified. |
| Equinox | — | — | — | Not researched | Current NOVA URL: https://equinox.space/ |
| Dune Dash | — | — | — | Not researched | Current NOVA URL: https://playgroundfree.github.io/dune/ |
| Google Solitaire | — | — | — | Not researched | Current NOVA URL: https://www.google.com/logos/fnbx/solitaire/standalone.4.html?hl=vi&origin=www.google.com |
| FNAF 1 | — | — | — | Not researched | Current NOVA URL: https://run3.io/popgame/fnaf/fnaf1/ |
| angry birds | — | — | — | Not researched | Current NOVA URL: https://angrybirdsonline.gitlab.io/file/ |
| Hollow Knight | — | — | — | Not researched | Current NOVA URL: https://unblockedgames88.gitlab.io/h2/hollow-knight/ |
| COD Zombies | — | — | — | Not researched | Current NOVA URL: https://db.duck.theducklair.com/html/cod_zombies_portable/ |
| Balatro | — | — | — | Not researched | Current NOVA URL: https://55gms.com/misc/balatro/index.html |
| Geo Dash | — | — | — | Not researched | Current NOVA URL: https://web-dashers.github.io/ |
| Minecraft 1.12.2 Void | — | — | — | Not researched | Current NOVA URL: https://avoids.surge.sh/game.html |
| StickWAR | — | — | — | Not researched | Current NOVA URL: https://files.silvergames.com/flash/ruffle/player.php?id=382 |
| Funny Shooter 2 | — | — | — | Not researched | Current NOVA URL: https://html5.gamedistribution.com/rvvASMiM/a1b7ac4025214a5cb0bd01a4f675513a/index.html?gd_sdk_referrer_url=https%3A%2F%2Fsay.games%2Fen%2Faction%2Ffunny-shooter-2%2F&gd_zone_config=eyJwYXJlbnRVUkwiOiJodHRwczovL3NheS5nYW1lcy9lbi9hY3Rpb24vZnVubnktc2hvb3Rlci0yLyIsInBhcmVudERvbWFpbiI6InNheS5nYW1lcyIsInRvcERvbWFpbiI6InNheS5nYW1lcyIsImhhc0ltcHJlc3Npb24iOnRydWUsImxvYWRlckVuYWJsZWQiOnRydWUsImhvc3QiOiJodG1sNS5nYW1lZGlzdHJpYnV0aW9uLmNvbSIsInZlcnNpb24iOiIxLjUuMTgifQ%253D%253D |
| 8 Ball Pool | — | — | — | Not researched | Current NOVA URL: https://prod-web-pool.miniclip.com/mc?localmc |
| Coffee Shop | — | — | — | Not researched | Current NOVA URL: https://culinaryschools.org/kids-games/coffee-shop/game.php |
| Helix Jump | — | — | — | Not researched | Current NOVA URL: https://html5.gamedistribution.com/630d7b91a96145949f86128ce8f1c4eb/ |
| Territorial.io | — | — | — | Not researched | Current NOVA URL: https://territorial.io |
| Minecraft Classic | — | — | — | Not researched | Current NOVA URL: https://classic.minecraft.net |
| Learn to Fly 3 | Learn to Fly 3 | https://github.com/Gams-Offline/Gams/tree/main | `g/learntofly3.html`; `g/g/Ruffle/swfs/learntofly3/data1.js`; `g/g/Ruffle/swfs/learntofly3/data2.js`; Ruffle player at `g/g/Ruffle/player.html` | Candidate verified | Wrapper loads both bundled game-data scripts and launches the local Ruffle player. Additional filename match in CoolDude2349/Offline-HTML-Games-Pack: `offline/learn-to-fly-3.html`; not inspected. |
| YoHoHo.io | YoHoHo.io (filename match) | https://github.com/CoolDude2349/Offline-HTML-Games-Pack/tree/master/offline | `offline/yohoho-io.html` | Lead found | Filename-only match; game identity, required files, and offline operation not verified. |
| Funny Shooter 3D | — | — | — | Not researched | Current NOVA URL: https://ubgwtf.gitlab.io/funny-shooter/ |
| Merge Fruit | — | — | — | Not researched | Current NOVA URL: https://html5.gamedistribution.com/2dee9d404697435aa76111eb4015e1d5/ |
| DOOM | — | — | — | Not researched | Current NOVA URL: https://arcader.com/roms/doom.html |
| FNAF 3 | — | — | — | Not researched | Current NOVA URL: https://sussygamedeveloper.github.io/fnaf3/ |
| Run 3 | — | — | — | Not researched | Current NOVA URL: https://www.coolmathgames.com/0-run-3/play |
| Survivor.io | — | — | — | Not researched | Current NOVA URL: https://html5.gamedistribution.com/rvvASMiM/f1c451e586c04b4c8cba01b0c50d9090/index.html |
| Fortnite (Geforce NOW) | — | — | — | Not researched | Current NOVA URL: https://play.geforcenow.com/mall/#/deeplink?game-id=46bfab06-d864-465d-9e56-2d9e45cdee0a |
| 1v1.LOL | — | — | — | Not researched | Current NOVA URL: https://1v1-lolunblocked.gitlab.io/file/ |
| BTD 4 | — | — | — | Not researched | Current NOVA URL: https://en.gameslol.net/data/bloons-td-4/index.html |
| Chess.com | — | — | — | Not researched | Current NOVA URL: https://chess.com |
| Cluster Rush | — | — | — | Not researched | Current NOVA URL: https://clusterrush.io/game/cluster-rush/ |
| Crossy Road | — | — | — | Not researched | Current NOVA URL: https://azgames.io/game/crossy-road/ |
| Doge Miner | — | — | — | Not researched | Current NOVA URL: https://dogeminer.se |
| Drift Boss | — | — | — | Not researched | Current NOVA URL: https://www.mortgagecalculator.org/money-games/drift-boss/ |
| Fallout 2 | — | — | — | Not researched | Current NOVA URL: https://jonasz-o.itch.io/fallout2remake3d |
| Friday Night Funkin | — | — | — | Not researched | Current NOVA URL: https://uploads.ungrounded.net/alternate/1528000/1528775_alternate_113347_r141.zip/ |
| FNF - Lofi Mod | — | — | — | Not researched | Current NOVA URL: https://fnf.kdata1.com/lofi-funkin/2/ |
| FNF VS. Snorlax | — | — | — | Not researched | Current NOVA URL: https://fnf.kdata1.com/snorlax/1/ |
| JustFall.LOL | — | — | — | Not researched | Current NOVA URL: https://just-fall-online.github.io/file/ |
| Hole.IO | Hole.io | https://github.com/Gams-Offline/Gams/tree/main | `g/holeio.html` | Candidate verified | A large standalone game HTML file (~24.7 MB) is present; offline behavior not independently tested. Additional filename match in CoolDude2349/Offline-HTML-Games-Pack: `offline/hole-io.html`; not inspected. |
| Learn To Fly Idle | Learn to Fly Idle | https://github.com/Gams-Offline/Gams/tree/main | `g/learntoflyidle.html`; `g/g/Ruffle/swfs/learntoflyidle.js`; Ruffle player at `g/g/Ruffle/player.html` | Candidate verified | Wrapper loads the bundled game-data script and launches the local Ruffle player. Additional filename match in CoolDude2349/Offline-HTML-Games-Pack: `offline/learn-to-fly-idle.html`; not inspected. |
| 1v1.LOL | 1v1.LOL (folder-name match) | https://github.com/HTML5GameArchive/gfiles/tree/master/games/1v1lol | `games/1v1lol/` | Lead found | Directory-name match only; game identity, required files, and offline operation not verified. |
| BTD 4 | BTD 4 (folder-name match) | https://github.com/HTML5GameArchive/gfiles/tree/master/games/btd4 | `games/btd4/` | Lead found | Directory-name match only; game identity, required files, and offline operation not verified. |
| Cluster Rush | Cluster Rush (folder-name match) | https://github.com/HTML5GameArchive/gfiles/tree/master/games/clusterrush | `games/clusterrush/` | Lead found | Directory-name match only; game identity, required files, and offline operation not verified. |
| Crossy Road | Crossy Road (folder-name matches) | https://github.com/HTML5GameArchive/gfiles/tree/master/games/crossyroad ; https://github.com/sausi-7/games/tree/main/games/arcade/crossy-road | `games/crossyroad/`; `games/arcade/crossy-road/` | Lead found | Two directory-name matches; game identity, required files, and offline operation not verified. |
| DOOM | DOOM (folder-name match) | https://github.com/HTML5GameArchive/gfiles/tree/master/games/doom | `games/doom/` | Lead found | Directory-name match only; game identity, required files, and offline operation not verified. |
| Friday Night Funkin | Friday Night Funkin (folder-name match) | https://github.com/HTML5GameArchive/gfiles/tree/master/games/fridaynightfunkin | `games/fridaynightfunkin/` | Lead found | Directory-name match only; game identity, required files, and offline operation not verified. |
| Run 3 | Run 3 (folder-name match) | https://github.com/HTML5GameArchive/gfiles/tree/master/games/run3 | `games/run3/` | Lead found | Directory-name match only; game identity, required files, and offline operation not verified. |
| Slither.io | Slither.io (folder-name match) | https://github.com/HTML5GameArchive/gfiles/tree/master/games/slitherio | `games/slitherio/` | Lead found | Directory-name match only; game identity, required files, and offline operation not verified. |
| Crazy Cattle | — | — | — | Not researched | Current NOVA URL: https://crazy-cattle.co/game/crazy-cattle/ |
| Online Soccer M. | — | — | — | Not researched | Current NOVA URL: https://www.onlinesoccermanager.com/ |
| Pixel Shooter | — | — | — | Not researched | Current NOVA URL: https://ubgwtf.gitlab.io/pixel-shooter/ |
| Google Baseball | — | — | — | Not researched | Current NOVA URL: https://doodlebaseball.io/game/doodle-baseball/?v1 |
| Deal or No Deal | — | — | — | Not researched | Current NOVA URL: https://f.kbhgames.com/RS/game.php?r=//f.kbhgames.com/2018/swf/dondeal2.swf |
| Slither.io | — | — | — | Not researched | Current NOVA URL: https://slither.io/ |
| Smash Karts | — | — | — | Not researched | Current NOVA URL: https://smashkarts.io/ |
| Snowball.io | — | — | — | Not researched | Current NOVA URL: https://games.crazygames.com/en_US/snowball-io/index.html |
| Stumble Guys | — | — | — | Not researched | Current NOVA URL: https://www.stumbleguys.com/play |
| Supply Chain Idle | — | — | — | Not researched | Current NOVA URL: https://chat.kongregate.com/gamez/0027/1653/live/index.html |
| Kiomet | — | — | — | Not researched | Current NOVA URL: https://kiomet.com |
| Vex 7 | — | — | — | Not researched | Current NOVA URL: https://vex7.gitlab.io/file/ |
| Happy Wheels | — | — | — | Not researched | Current NOVA URL: https://html5.gamedistribution.com/55084fdaacba49cbaeeead2464733b72/ |
| Google Snake Modded | — | — | — | Not researched | Current NOVA URL: https://googlesnakemods.com/v/current/ |
| Idle Startup Tycoon | — | — | — | Not researched | Current NOVA URL: https://www.mortgagecalculator.org/money-games/idle-startup-tycoon/ |
| Guess the Price | — | — | — | Not researched | Current NOVA URL: https://guesstheprice.net/ |
| Omega Nugget Clicker | — | — | — | Not researched | Current NOVA URL: https://script.google.com/macros/s/AKfycbzjgnGGeTNL2DTjJzVx3WGvsLjEyA47O6xYss-ijTLWWwrQv9siK9Gn_QqNDlDkrc27/exec |
| angry birds | angry birds (filename match) | https://github.com/Hiberno/gameshub/tree/master/offline | `offline/angrybirds.html` | Lead found | Filename-only match; game identity, required files, and offline operation not verified. |
| Funny Shooter 2 | Funny Shooter 2 (filename match) | https://github.com/Hiberno/gameshub/tree/master/offline | `offline/funnyshooter2.html` | Lead found | Filename-only match; game identity, required files, and offline operation not verified. |
| Helix Jump | Helix Jump (filename match) | https://github.com/Hiberno/gameshub/tree/master/offline | `offline/helixjump.html` | Lead found | Filename-only match; game identity, required files, and offline operation not verified. |
| Territorial.io | Territorial.io (filename match) | https://github.com/Hiberno/gameshub/tree/master/offline | `offline/territorialio.html` | Lead found | Filename-only match; game identity, required files, and offline operation not verified. |
| FNAF 3 | FNAF 3 (filename match) | https://github.com/Hiberno/gameshub/tree/master/offline | `offline/fnaf3.html` | Lead found | Filename-only match; game identity, required files, and offline operation not verified. |
| Drift Boss | Drift Boss (filename match) | https://github.com/Hiberno/gameshub/tree/master/offline | `offline/driftboss.htm` | Lead found | Filename-only match; game identity, required files, and offline operation not verified. |
| Google Baseball | Google Baseball (filename match) | https://github.com/Hiberno/gameshub/tree/master/offline | `offline/googlebaseball.html` | Lead found | Filename-only match; game identity, required files, and offline operation not verified. |
| Snowball.io | Snowball.io (filename match) | https://github.com/Hiberno/gameshub/tree/master/offline | `offline/snowballio.html` | Lead found | Filename-only match; game identity, required files, and offline operation not verified. |
| Vex 7 | Vex 7 (filename match) | https://github.com/Hiberno/gameshub/tree/master/offline | `offline/vex7.htm` | Lead found | Filename-only match; game identity, required files, and offline operation not verified. |
| Happy Wheels | Happy Wheels (filename match) | https://github.com/Hiberno/gameshub/tree/master/offline | `offline/happywheels.html` | Lead found | Filename-only match; game identity, required files, and offline operation not verified. |
| Geo Dash | Geometry Dash (possible title/alias match) | https://github.com/JeffreyHamilton6399/arcadia/tree/main/games/geometrydash | `games/geometrydash/` | Lead found | Folder name suggests Geometry Dash; whether this is the same game as NOVA's Geo Dash entry, and whether required files/offline operation are present, is unverified. |
| Helix Jump | Helix (possible title match) | https://github.com/JeffreyHamilton6399/arcadia/tree/main/games/helix | `games/helix/` | Lead found | Possible related title/folder match; exact game identity, required files, and offline operation not verified. |
| Cork7 | — | — | — | Not researched | Gifted-only NOVA: GIFTED day 1. Current NOVA URL: https://cork7.com/ |
| Ragdoll Hit | — | — | — | Not researched | Gifted-only NOVA: GIFTED day 2. Current NOVA URL: https://game.azgame.io/ragdoll-hit-stickman/ |
| Krillion | — | — | — | Not researched | Gifted-only NOVA: GIFTED day 3. Current NOVA URL: https://krillion.io/ |
| 17-0 | — | — | — | Not researched | Gifted-only NOVA: GIFTED day 4. Current NOVA URL: https://perthirtysix.com/nfl/17-0 |
| Drive Mad | — | — | — | Not researched | Gifted-only NOVA: GIFTED day 5. Current NOVA URL: https://play.fancade.com/5F084A0BCE06B710?max_w=999999&max_h=9999999&istart=1 |
| Mad Skills Motocross 2 | — | — | — | Not researched | Gifted-only NOVA: GIFTED day 6. Current NOVA URL: https://pizzaedition.com/embed/madskillsmotocross2 |
| Plants vs. Zombies | — | — | — | Not researched | Gifted-only NOVA: GIFTED day 7. Current NOVA URL: https://emupedia.net/emupedia-game-pvz/ |
| PolyTrack | — | — | — | Not researched | Gifted-only NOVA: GIFTED day 8. Current NOVA URL: https://poly-track-online.github.io/polytrack/ |
| Pokémon Emerald | — | — | — | Not researched | Gifted-only NOVA: GIFTED day 9. Current NOVA URL: https://mkgamesdev.github.io/MKGBA2.0/launcher.html#pokemonemerald |
| Undertale | — | — | — | Not researched | Gifted-only NOVA: GIFTED day 10. Current NOVA URL: https://unblockedgames88.gitlab.io/u1/undertale-original/ |
| Ragdoll Archers | — | — | — | Not researched | Gifted-only NOVA: GIFTED day 11. Current NOVA URL: https://ragdollarchersonline.io/play/ragdoll-archers/ |
| Doodle Jump | Doodle Jump (filename/title match) | https://github.com/stahllll/simple-games | `doodle-jump.html` | Lead found | Exact filename/title match only; game identity, required files, and offline operation not verified. &#124; Gifted-only NOVA: GIFTED day 12. Current NOVA URL: https://doodlejump24.io/game/doodle-jump-gm/ |
| Pong | Pong (filename/title match) | https://github.com/stahllll/simple-games | `pong.html` | Lead found | Exact filename/title match only; game identity, required files, and offline operation not verified. &#124; Gifted-only NOVA: GIFTED day 13. Current NOVA URL: https://freepong.org/ |
| Connect 4 | Connect 4 (filename/title match) | https://github.com/stahllll/simple-games | `connect-four.html` | Lead found | Exact filename/title match only; game identity, required files, and offline operation not verified. &#124; Gifted-only NOVA: GIFTED day 14. Current NOVA URL: https://www.calculators.org/games/connect-4/game.php |
| Tetris | Tetris (filename/title match) | https://github.com/stahllll/simple-games | `tetris.html` | Lead found | Exact filename/title match only; game identity, required files, and offline operation not verified. &#124; Gifted-only NOVA: GIFTED day 15. Current NOVA URL: https://www.edslap.com/amusements/Games/tetris/tetris.html |
| Tic Tac Toe | Tic Tac Toe (filename/title match) | https://github.com/stahllll/simple-games | `tic-tac-toe.html` | Lead found | Exact filename/title match only; game identity, required files, and offline operation not verified. &#124; Gifted-only NOVA: GIFTED day 16. Current NOVA URL: https://tictactoe.ee/play |
| 2048 | 2048 (filename/title match) | https://github.com/stahllll/simple-games | `2048.html` | Lead found | Exact filename/title match only; game identity, required files, and offline operation not verified. &#124; Gifted-only NOVA: GIFTED day 17. Current NOVA URL: https://play2048.co/ |
| Asteroids | Asteroids (filename/title match) | https://github.com/stahllll/simple-games | `asteroids.html` | Lead found | Exact filename/title match only; game identity, required files, and offline operation not verified. &#124; Gifted-only NOVA: GIFTED day 18. Current NOVA URL: https://html5.gamedistribution.com/rvvASMiM/52e833fa4f2545428cee62a2163025ef/index.html |
| Whack-a-Mole | Whack-a-Mole (filename/title match) | https://github.com/stahllll/simple-games | `whack-a-mole.html` | Lead found | Exact filename/title match only; game identity, required files, and offline operation not verified. &#124; Gifted-only NOVA: GIFTED day 19. Current NOVA URL: https://plays.org/game/whack-a-mole/ |

## Progress breakdown

| Metric | Count |
|:--|--:|
| Total games | 108 |
| Already local | 30 |
| Requiring replacement research | 78 |
| Unique games with at least one source lead | 34 |
| Additional filename/title matches from `mtreasur0133-tech/gnmath-html-games` | 1 |
| Filename/folder leads from `HTML5GameArchive/gfiles` | 8 |
| Filename leads from `Hiberno/gameshub` | 10 |
| Additional lead from `CoolDude2349/Offline-HTML-Games-Pack` | 1 |
| Additional possible lead from `JeffreyHamilton6399/arcadia` | 1 |
| Filename/title leads from `stahllll/simple-games` | 8 |
| Candidate matches verified by source-file inspection | 4 |
| Offline replacements verified | **0** |

**Counting rule:** A game counts once toward the source-lead total, no matter how many repositories contain possible matches. Only successful offline tests count as confirmed replacements.

## Research session history

| Date | Repository / source checked | Games reviewed | New unique leads | New verified replacements | Audit notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Game | Collection | Current NOVA URL / path | Current setup | Research status | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| NOVA game | Candidate / match | Repository | Exact path | Status | Verification notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Burrito Bison | Burrito Bison | https://github.com/Gams-Offline/Gams/tree/main | `g/g/burritobison/burritobison.html` plus bundled Unity data/scripts in `g/g/burritobison/` | Candidate verified | Complete game-specific HTML and large bundled data/loader files are present; offline behavior not independently tested. |
| Escape Road 2 | Escape Road (folder-name/franchise match) | https://github.com/Jannes-Br/OfflineArcade/tree/main/games/escape-road | `games/escape-road/` | Lead found | Folder name suggests the Escape Road series; exact version/game identity, required files, and offline operation not verified. |
| Equinox | — | — | — | Not researched | Current NOVA URL: https://equinox.space/ |
| Dune Dash | — | — | — | Not researched | Current NOVA URL: https://playgroundfree.github.io/dune/ |
| Google Solitaire | — | — | — | Not researched | Current NOVA URL: https://www.google.com/logos/fnbx/solitaire/standalone.4.html?hl=vi&origin=www.google.com |
| FNAF 1 | — | — | — | Not researched | Current NOVA URL: https://run3.io/popgame/fnaf/fnaf1/ |
| angry birds | — | — | — | Not researched | Current NOVA URL: https://angrybirdsonline.gitlab.io/file/ |
| Hollow Knight | — | — | — | Not researched | Current NOVA URL: https://unblockedgames88.gitlab.io/h2/hollow-knight/ |
| COD Zombies | — | — | — | Not researched | Current NOVA URL: https://db.duck.theducklair.com/html/cod_zombies_portable/ |
| Balatro | — | — | — | Not researched | Current NOVA URL: https://55gms.com/misc/balatro/index.html |
| Geo Dash | — | — | — | Not researched | Current NOVA URL: https://web-dashers.github.io/ |
| Minecraft 1.12.2 Void | — | — | — | Not researched | Current NOVA URL: https://avoids.surge.sh/game.html |
| StickWAR | — | — | — | Not researched | Current NOVA URL: https://files.silvergames.com/flash/ruffle/player.php?id=382 |
| Funny Shooter 2 | — | — | — | Not researched | Current NOVA URL: https://html5.gamedistribution.com/rvvASMiM/a1b7ac4025214a5cb0bd01a4f675513a/index.html?gd_sdk_referrer_url=https%3A%2F%2Fsay.games%2Fen%2Faction%2Ffunny-shooter-2%2F&gd_zone_config=eyJwYXJlbnRVUkwiOiJodHRwczovL3NheS5nYW1lcy9lbi9hY3Rpb24vZnVubnktc2hvb3Rlci0yLyIsInBhcmVudERvbWFpbiI6InNheS5nYW1lcyIsInRvcERvbWFpbiI6InNheS5nYW1lcyIsImhhc0ltcHJlc3Npb24iOnRydWUsImxvYWRlckVuYWJsZWQiOnRydWUsImhvc3QiOiJodG1sNS5nYW1lZGlzdHJpYnV0aW9uLmNvbSIsInZlcnNpb24iOiIxLjUuMTgifQ%253D%253D |
| 8 Ball Pool | — | — | — | Not researched | Current NOVA URL: https://prod-web-pool.miniclip.com/mc?localmc |
| Coffee Shop | — | — | — | Not researched | Current NOVA URL: https://culinaryschools.org/kids-games/coffee-shop/game.php |
| Helix Jump | — | — | — | Not researched | Current NOVA URL: https://html5.gamedistribution.com/630d7b91a96145949f86128ce8f1c4eb/ |
| Territorial.io | — | — | — | Not researched | Current NOVA URL: https://territorial.io |
| Minecraft Classic | — | — | — | Not researched | Current NOVA URL: https://classic.minecraft.net |
| Learn to Fly 3 | Learn to Fly 3 | https://github.com/Gams-Offline/Gams/tree/main | `g/learntofly3.html`; `g/g/Ruffle/swfs/learntofly3/data1.js`; `g/g/Ruffle/swfs/learntofly3/data2.js`; Ruffle player at `g/g/Ruffle/player.html` | Candidate verified | Wrapper loads both bundled game-data scripts and launches the local Ruffle player. Additional filename match in CoolDude2349/Offline-HTML-Games-Pack: `offline/learn-to-fly-3.html`; not inspected. |
| YoHoHo.io | YoHoHo.io (filename match) | https://github.com/CoolDude2349/Offline-HTML-Games-Pack/tree/master/offline | `offline/yohoho-io.html` | Lead found | Filename-only match; game identity, required files, and offline operation not verified. |
| Funny Shooter 3D | — | — | — | Not researched | Current NOVA URL: https://ubgwtf.gitlab.io/funny-shooter/ |
| Merge Fruit | — | — | — | Not researched | Current NOVA URL: https://html5.gamedistribution.com/2dee9d404697435aa76111eb4015e1d5/ |
| DOOM | — | — | — | Not researched | Current NOVA URL: https://arcader.com/roms/doom.html |
| FNAF 3 | — | — | — | Not researched | Current NOVA URL: https://sussygamedeveloper.github.io/fnaf3/ |
| Run 3 | — | — | — | Not researched | Current NOVA URL: https://www.coolmathgames.com/0-run-3/play |
| Survivor.io | — | — | — | Not researched | Current NOVA URL: https://html5.gamedistribution.com/rvvASMiM/f1c451e586c04b4c8cba01b0c50d9090/index.html |
| Fortnite (Geforce NOW) | — | — | — | Not researched | Current NOVA URL: https://play.geforcenow.com/mall/#/deeplink?game-id=46bfab06-d864-465d-9e56-2d9e45cdee0a |
| 1v1.LOL | — | — | — | Not researched | Current NOVA URL: https://1v1-lolunblocked.gitlab.io/file/ |
| BTD 4 | — | — | — | Not researched | Current NOVA URL: https://en.gameslol.net/data/bloons-td-4/index.html |
| Chess.com | — | — | — | Not researched | Current NOVA URL: https://chess.com |
| Cluster Rush | — | — | — | Not researched | Current NOVA URL: https://clusterrush.io/game/cluster-rush/ |
| Crossy Road | — | — | — | Not researched | Current NOVA URL: https://azgames.io/game/crossy-road/ |
| Doge Miner | — | — | — | Not researched | Current NOVA URL: https://dogeminer.se |
| Drift Boss | — | — | — | Not researched | Current NOVA URL: https://www.mortgagecalculator.org/money-games/drift-boss/ |
| Fallout 2 | — | — | — | Not researched | Current NOVA URL: https://jonasz-o.itch.io/fallout2remake3d |
| Friday Night Funkin | — | — | — | Not researched | Current NOVA URL: https://uploads.ungrounded.net/alternate/1528000/1528775_alternate_113347_r141.zip/ |
| FNF - Lofi Mod | — | — | — | Not researched | Current NOVA URL: https://fnf.kdata1.com/lofi-funkin/2/ |
| FNF VS. Snorlax | — | — | — | Not researched | Current NOVA URL: https://fnf.kdata1.com/snorlax/1/ |
| JustFall.LOL | — | — | — | Not researched | Current NOVA URL: https://just-fall-online.github.io/file/ |
| Hole.IO | Hole.io | https://github.com/Gams-Offline/Gams/tree/main | `g/holeio.html` | Candidate verified | A large standalone game HTML file (~24.7 MB) is present; offline behavior not independently tested. Additional filename match in CoolDude2349/Offline-HTML-Games-Pack: `offline/hole-io.html`; not inspected. |
| Learn To Fly Idle | Learn to Fly Idle | https://github.com/Gams-Offline/Gams/tree/main | `g/learntoflyidle.html`; `g/g/Ruffle/swfs/learntoflyidle.js`; Ruffle player at `g/g/Ruffle/player.html` | Candidate verified | Wrapper loads the bundled game-data script and launches the local Ruffle player. Additional filename match in CoolDude2349/Offline-HTML-Games-Pack: `offline/learn-to-fly-idle.html`; not inspected. |
| 1v1.LOL | 1v1.LOL (folder-name match) | https://github.com/HTML5GameArchive/gfiles/tree/master/games/1v1lol | `games/1v1lol/` | Lead found | Directory-name match only; game identity, required files, and offline operation not verified. |
| BTD 4 | BTD 4 (folder-name match) | https://github.com/HTML5GameArchive/gfiles/tree/master/games/btd4 | `games/btd4/` | Lead found | Directory-name match only; game identity, required files, and offline operation not verified. |
| Cluster Rush | Cluster Rush (folder-name match) | https://github.com/HTML5GameArchive/gfiles/tree/master/games/clusterrush | `games/clusterrush/` | Lead found | Directory-name match only; game identity, required files, and offline operation not verified. |
| Crossy Road | Crossy Road (folder-name matches) | https://github.com/HTML5GameArchive/gfiles/tree/master/games/crossyroad ; https://github.com/sausi-7/games/tree/main/games/arcade/crossy-road | `games/crossyroad/`; `games/arcade/crossy-road/` | Lead found | Two directory-name matches; game identity, required files, and offline operation not verified. |
| DOOM | DOOM (folder-name match) | https://github.com/HTML5GameArchive/gfiles/tree/master/games/doom | `games/doom/` | Lead found | Directory-name match only; game identity, required files, and offline operation not verified. |
| Friday Night Funkin | Friday Night Funkin (folder-name match) | https://github.com/HTML5GameArchive/gfiles/tree/master/games/fridaynightfunkin | `games/fridaynightfunkin/` | Lead found | Directory-name match only; game identity, required files, and offline operation not verified. |
| Run 3 | Run 3 (folder-name match) | https://github.com/HTML5GameArchive/gfiles/tree/master/games/run3 | `games/run3/` | Lead found | Directory-name match only; game identity, required files, and offline operation not verified. |
| Slither.io | Slither.io (folder-name match) | https://github.com/HTML5GameArchive/gfiles/tree/master/games/slitherio | `games/slitherio/` | Lead found | Directory-name match only; game identity, required files, and offline operation not verified. |
| Crazy Cattle | — | — | — | Not researched | Current NOVA URL: https://crazy-cattle.co/game/crazy-cattle/ |
| Online Soccer M. | — | — | — | Not researched | Current NOVA URL: https://www.onlinesoccermanager.com/ |
| Pixel Shooter | — | — | — | Not researched | Current NOVA URL: https://ubgwtf.gitlab.io/pixel-shooter/ |
| Google Baseball | — | — | — | Not researched | Current NOVA URL: https://doodlebaseball.io/game/doodle-baseball/?v1 |
| Deal or No Deal | — | — | — | Not researched | Current NOVA URL: https://f.kbhgames.com/RS/game.php?r=//f.kbhgames.com/2018/swf/dondeal2.swf |
| Slither.io | — | — | — | Not researched | Current NOVA URL: https://slither.io/ |
| Smash Karts | — | — | — | Not researched | Current NOVA URL: https://smashkarts.io/ |
| Snowball.io | — | — | — | Not researched | Current NOVA URL: https://games.crazygames.com/en_US/snowball-io/index.html |
| Stumble Guys | — | — | — | Not researched | Current NOVA URL: https://www.stumbleguys.com/play |
| Supply Chain Idle | — | — | — | Not researched | Current NOVA URL: https://chat.kongregate.com/gamez/0027/1653/live/index.html |
| Kiomet | — | — | — | Not researched | Current NOVA URL: https://kiomet.com |
| Vex 7 | — | — | — | Not researched | Current NOVA URL: https://vex7.gitlab.io/file/ |
| Happy Wheels | — | — | — | Not researched | Current NOVA URL: https://html5.gamedistribution.com/55084fdaacba49cbaeeead2464733b72/ |
| Google Snake Modded | — | — | — | Not researched | Current NOVA URL: https://googlesnakemods.com/v/current/ |
| Idle Startup Tycoon | — | — | — | Not researched | Current NOVA URL: https://www.mortgagecalculator.org/money-games/idle-startup-tycoon/ |
| Guess the Price | — | — | — | Not researched | Current NOVA URL: https://guesstheprice.net/ |
| Omega Nugget Clicker | — | — | — | Not researched | Current NOVA URL: https://script.google.com/macros/s/AKfycbzjgnGGeTNL2DTjJzVx3WGvsLjEyA47O6xYss-ijTLWWwrQv9siK9Gn_QqNDlDkrc27/exec |
| angry birds | angry birds (filename match) | https://github.com/Hiberno/gameshub/tree/master/offline | `offline/angrybirds.html` | Lead found | Filename-only match; game identity, required files, and offline operation not verified. |
| Funny Shooter 2 | Funny Shooter 2 (filename match) | https://github.com/Hiberno/gameshub/tree/master/offline | `offline/funnyshooter2.html` | Lead found | Filename-only match; game identity, required files, and offline operation not verified. |
| Helix Jump | Helix Jump (filename match) | https://github.com/Hiberno/gameshub/tree/master/offline | `offline/helixjump.html` | Lead found | Filename-only match; game identity, required files, and offline operation not verified. |
| Territorial.io | Territorial.io (filename match) | https://github.com/Hiberno/gameshub/tree/master/offline | `offline/territorialio.html` | Lead found | Filename-only match; game identity, required files, and offline operation not verified. |
| FNAF 3 | FNAF 3 (filename match) | https://github.com/Hiberno/gameshub/tree/master/offline | `offline/fnaf3.html` | Lead found | Filename-only match; game identity, required files, and offline operation not verified. |
| Drift Boss | Drift Boss (filename match) | https://github.com/Hiberno/gameshub/tree/master/offline | `offline/driftboss.htm` | Lead found | Filename-only match; game identity, required files, and offline operation not verified. |
| Google Baseball | Google Baseball (filename match) | https://github.com/Hiberno/gameshub/tree/master/offline | `offline/googlebaseball.html` | Lead found | Filename-only match; game identity, required files, and offline operation not verified. |
| Snowball.io | Snowball.io (filename match) | https://github.com/Hiberno/gameshub/tree/master/offline | `offline/snowballio.html` | Lead found | Filename-only match; game identity, required files, and offline operation not verified. |
| Vex 7 | Vex 7 (filename match) | https://github.com/Hiberno/gameshub/tree/master/offline | `offline/vex7.htm` | Lead found | Filename-only match; game identity, required files, and offline operation not verified. |
| Happy Wheels | Happy Wheels (filename match) | https://github.com/Hiberno/gameshub/tree/master/offline | `offline/happywheels.html` | Lead found | Filename-only match; game identity, required files, and offline operation not verified. |
| Geo Dash | Geometry Dash (possible title/alias match) | https://github.com/JeffreyHamilton6399/arcadia/tree/main/games/geometrydash | `games/geometrydash/` | Lead found | Folder name suggests Geometry Dash; whether this is the same game as NOVA's Geo Dash entry, and whether required files/offline operation are present, is unverified. |
| Helix Jump | Helix (possible title match) | https://github.com/JeffreyHamilton6399/arcadia/tree/main/games/helix | `games/helix/` | Lead found | Possible related title/folder match; exact game identity, required files, and offline operation not verified. |
| Cork7 | — | — | — | Not researched | Gifted-only NOVA: GIFTED day 1. Current NOVA URL: https://cork7.com/ |
| Ragdoll Hit | — | — | — | Not researched | Gifted-only NOVA: GIFTED day 2. Current NOVA URL: https://game.azgame.io/ragdoll-hit-stickman/ |
| Krillion | — | — | — | Not researched | Gifted-only NOVA: GIFTED day 3. Current NOVA URL: https://krillion.io/ |
| 17-0 | — | — | — | Not researched | Gifted-only NOVA: GIFTED day 4. Current NOVA URL: https://perthirtysix.com/nfl/17-0 |
| Drive Mad | — | — | — | Not researched | Gifted-only NOVA: GIFTED day 5. Current NOVA URL: https://play.fancade.com/5F084A0BCE06B710?max_w=999999&max_h=9999999&istart=1 |
| Mad Skills Motocross 2 | — | — | — | Not researched | Gifted-only NOVA: GIFTED day 6. Current NOVA URL: https://pizzaedition.com/embed/madskillsmotocross2 |
| Plants vs. Zombies | — | — | — | Not researched | Gifted-only NOVA: GIFTED day 7. Current NOVA URL: https://emupedia.net/emupedia-game-pvz/ |
| PolyTrack | — | — | — | Not researched | Gifted-only NOVA: GIFTED day 8. Current NOVA URL: https://poly-track-online.github.io/polytrack/ |
| Pokémon Emerald | — | — | — | Not researched | Gifted-only NOVA: GIFTED day 9. Current NOVA URL: https://mkgamesdev.github.io/MKGBA2.0/launcher.html#pokemonemerald |
| Undertale | — | — | — | Not researched | Gifted-only NOVA: GIFTED day 10. Current NOVA URL: https://unblockedgames88.gitlab.io/u1/undertale-original/ |
| Ragdoll Archers | — | — | — | Not researched | Gifted-only NOVA: GIFTED day 11. Current NOVA URL: https://ragdollarchersonline.io/play/ragdoll-archers/ |
| Doodle Jump | Doodle Jump (filename/title match) | https://github.com/stahllll/simple-games | `doodle-jump.html` | Lead found | Exact filename/title match only; game identity, required files, and offline operation not verified. &#124; Gifted-only NOVA: GIFTED day 12. Current NOVA URL: https://doodlejump24.io/game/doodle-jump-gm/ |
| Pong | Pong (filename/title match) | https://github.com/stahllll/simple-games | `pong.html` | Lead found | Exact filename/title match only; game identity, required files, and offline operation not verified. &#124; Gifted-only NOVA: GIFTED day 13. Current NOVA URL: https://freepong.org/ |
| Connect 4 | Connect 4 (filename/title match) | https://github.com/stahllll/simple-games | `connect-four.html` | Lead found | Exact filename/title match only; game identity, required files, and offline operation not verified. &#124; Gifted-only NOVA: GIFTED day 14. Current NOVA URL: https://www.calculators.org/games/connect-4/game.php |
| Tetris | Tetris (filename/title match) | https://github.com/stahllll/simple-games | `tetris.html` | Lead found | Exact filename/title match only; game identity, required files, and offline operation not verified. &#124; Gifted-only NOVA: GIFTED day 15. Current NOVA URL: https://www.edslap.com/amusements/Games/tetris/tetris.html |
| Tic Tac Toe | Tic Tac Toe (filename/title match) | https://github.com/stahllll/simple-games | `tic-tac-toe.html` | Lead found | Exact filename/title match only; game identity, required files, and offline operation not verified. &#124; Gifted-only NOVA: GIFTED day 16. Current NOVA URL: https://tictactoe.ee/play |
| 2048 | 2048 (filename/title match) | https://github.com/stahllll/simple-games | `2048.html` | Lead found | Exact filename/title match only; game identity, required files, and offline operation not verified. &#124; Gifted-only NOVA: GIFTED day 17. Current NOVA URL: https://play2048.co/ |
| Asteroids | Asteroids (filename/title match) | https://github.com/stahllll/simple-games | `asteroids.html` | Lead found | Exact filename/title match only; game identity, required files, and offline operation not verified. &#124; Gifted-only NOVA: GIFTED day 18. Current NOVA URL: https://html5.gamedistribution.com/rvvASMiM/52e833fa4f2545428cee62a2163025ef/index.html |
| Whack-a-Mole | Whack-a-Mole (filename/title match) | https://github.com/stahllll/simple-games | `whack-a-mole.html` | Lead found | Exact filename/title match only; game identity, required files, and offline operation not verified. &#124; Gifted-only NOVA: GIFTED day 19. Current NOVA URL: https://plays.org/game/whack-a-mole/ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2026-12-15 | `mtreasur0133-tech/gnmath-html-games` — `games/` filename-only recheck | 78 | 0 | 0 | Rechecked all 78 games needing replacements (regular NOVA plus Gifted) against the 45 entries directly under `games/` (44 HTML files and `ignore`). Exact matches already recorded: Angry Birds (`games/Angry Birds.html`), Cluster Rush (`games/Cluster Rush.html`), and Drift Boss (`games/Drift Boss.html`). Existing franchise/title alias leads also remain: FNAF 1 (`games/Five Nights at Freddy's.html`) and FNAF 3 (`games/Five Nights at Freddy's 3.html`). No new unique leads. Filename listing only; no source contents, dependencies, or offline behavior inspected. |
| 2026-12-15 | `mtreasur0133-tech/gnmath-html-games` — `games/` recursive filename audit | 78 | 1 | 0 | Compared all 78 games needing replacements (regular NOVA plus Gifted) against the repository's 60 tracked paths, including 44 game HTML files. Exact filename matches added as alternate sources: Angry Birds (`games/Angry Birds.html`), Cluster Rush (`games/Cluster Rush.html`), and Drift Boss (`games/Drift Boss.html`). Franchise/title alias leads: FNAF 1 (`games/Five Nights at Freddy's.html`) and FNAF 3 (`games/Five Nights at Freddy's 3.html`). FNAF 1 is the one new unique lead; the other four reinforce existing leads. Filename/title matching only; no source contents, dependencies, or offline behavior inspected. |
| 2026-12-15 | `conmanclos/nova-8` — `website/js/nova-gifted.js` | 19 | 0 | 0 | Added all 19 Gifted calendar games (days 1–19) as distinct Gifted-only inventory entries. They are separate from `website/data/games.json`, launch hosted/external URLs, and have no replacement leads recorded yet. Combined inventory increased from 89 to 108; local count remains 30 and replacement research count increases from 59 to 78. |
| 2026-12-15 | `stahllll/simple-games` — repository root | 78 | 8 | 0 | Compared the 34 repository paths (30 HTML files) against the 78 NOVA games needing replacements. Exact filename/title matches: 2048 (`2048.html`), Asteroids (`asteroids.html`), Doodle Jump (`doodle-jump.html`), Pong (`pong.html`), Connect 4 (`connect-four.html`), Tetris (`tetris.html`), Tic Tac Toe (`tic-tac-toe.html`), and Whack-a-Mole (`whack-a-mole.html`). All eight are Gifted-only NOVA games. Filename/title matches only; no game source, dependencies, or offline behavior inspected. |
| 2026-12-15 | `N0zz/komyo.online` — `games/` recursive filename/folder audit | 59 | 0 | 0 | Recursive tree contained 196 paths under `games/`, representing 23 game folders with `index.html` builds. Compared folder names against the 59 NOVA games needing replacements; no exact pending NOVA game-title matches. Generic/nearby names such as `snake`, `flappy`, and `minesweeper` were not counted as matches. Filename/folder listing only; no source contents, dependencies, or offline behavior inspected. |
| 2026-12-15 | Project initialized | 0 | 0 | 0 | Clean restart. No previous findings imported. |
| 2026-12-15 | `conmanclos/nova-8` — `website/data/games.json` | 89 | 0 | 0 | Imported current NOVA collection; 30 marked local and 59 without local flag. Platform launchers and Vote placeholder excluded. |
| 2026-12-15 | `Gams-Offline/Gams` — `g/` | 59 | 4 | 0 | Found candidate files for Burrito Bison, Learn to Fly 3, Learn to Fly Idle, and Hole.io. BTD1/2/5 are not BTD4; 1on1 Soccer is not Online Soccer Manager. Offline execution not tested. |
| 2026-12-15 | `HTML5GameArchive/gfiles` — `games/` | 59 | 8 | 0 | Filename/folder-name comparison only. Leads: 1v1.LOL, BTD 4, Cluster Rush, Crossy Road, DOOM, Friday Night Funkin, Run 3, and Slither.io. No game files or offline behavior inspected. |
| 2026-12-15 | `wangzifan396-wzf/mini-browser-games` — repository root | 59 | 0 | 0 | Compared the 125 root-level HTML game filenames against the 59 NOVA games needing replacements. No exact filename/title matches. No source contents, dependencies, or offline behavior inspected. |
| 2026-12-15 | `Jannes-Br/OfflineArcade` — `games/` | 59 | 1 | 0 | Filename/folder-name comparison only. Possible Escape Road series lead at `games/escape-road/` for Escape Road 2; exact version/game identity, required files, and offline operation not verified. No game source inspected. |
| 2026-12-15 | `CoolDude2349/Offline-HTML-Games-Pack` — `offline/` | 59 | 1 | 0 | Compared 352 filenames against the NOVA replacement list. Four filename matches: Learn to Fly 3, Hole.IO, Learn To Fly Idle, and YoHoHo.io. The first three were already candidate-verified from Gams-Offline, so this adds one new unique lead (YoHoHo.io) and three alternate filename sources. No source contents or offline behavior inspected. |
| 2026-12-15 | `Hiberno/gameshub` — `offline/` | 59 | 10 | 0 | Compared the 300 filenames in `offline/` against the 59 NOVA games needing replacements. New filename-only leads: angry birds, Funny Shooter 2, Helix Jump, Territorial.io, FNAF 3, Drift Boss, Google Baseball, Snowball.io, Vex 7, and Happy Wheels. Also found alternate filename matches for three existing candidate-verified games and several existing leads. No source contents or offline behavior inspected. |
| 2026-12-15 | `Gams-Offline/Gams` — `g/` filename-only recheck | 59 | 0 | 0 | Rechecked the 60 files and 1 subdirectory at `g/`, plus 18 entries inside `g/g/`. Matches already recorded: Learn to Fly 3 (`learntofly3.html`), Hole.IO (`holeio.html`), Learn To Fly Idle (`learntoflyidle.html`), and Burrito Bison (`burritobison/`). No new unique NOVA leads. No source contents or offline behavior inspected in this pass. |
| 2026-12-15 | `christophersudario1122-web/600-game-compiled-offline-html-game-pack` — complete tracked tree | 59 | 0 | 0 | Recursive filename-only listing contained 45 tracked paths. No individual game HTML files or game directories were present; repository paths are primarily hub/launcher pages, scripts, docs, and metadata. No exact NOVA game filename/folder leads. No source contents, dependencies, or offline behavior inspected. |
| 2026-12-15 | `JeffreyHamilton6399/arcadia` — `games/` recursive filename/folder audit | 59 | 1 | 0 | Recursive tree contained 70 paths, including 30 game folders with `index.html` entries. New possible lead: Geo Dash ↔ `games/geometrydash/` (possible title/alias match; exact identity unverified). Additional folder matches for existing leads: Crossy Road (`games/crossyroad/`), Run 3 (`games/run3/`), Slither.io (`games/slither/`), and Helix Jump (`games/helix/`; possible related title). Filename/folder listing only; no source contents, dependencies, or offline behavior inspected. |
| 2026-12-15 | `sausi-7/games` — `games/` recursive filename/folder audit | 59 | 0 | 0 | Recursive tree contained 4,136 paths and 146 HTML files. One clear additional folder-name match for an already-recorded lead: Crossy Road at `games/arcade/crossy-road/` (existing lead from HTML5GameArchive/gfiles). Generic folders such as `chess`, `snake`, and `shooter` were not counted as exact game matches. No new unique NOVA leads; no source contents or offline behavior inspected. |

## Duplicate-control checklist

Before adding a finding, compare:
- NOVA game name and known aliases.
- Candidate title and actual game identity/content (when verification is requested).
- Repository URL and exact file/folder path.
- Previously recorded alternate sources.

If a source is another copy of a game already listed, add it to that game's candidate record instead of counting a new find.
