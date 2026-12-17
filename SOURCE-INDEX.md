# Source origins index

This is a readable index of upstream repositories identified during the NOVA original-game import. Source leads must be checked for exact game identity and complete files. The user has confirmed required permissions are handled for this project; do not reject an original build solely because a repository lacks a LICENSE file.

- The [game replacement tracker](./GAME-REPLACEMENT-TRACKER.md) remains the source of truth for each title, exact upstream path, evidence, blockers, and research history.
- **Lead found** means a possible title/path match; it is not proof of a complete build.
- **Blocked** means a required game file or technical dependency prevents a usable build.
- Preserve upstream attribution and asset notices, but licensing uncertainty is not an import gate for this project.

## Repositories by NOVA title

| Upstream repository | NOVA title(s) associated with it | Recorded status |
|:--|:--|:--|
| [`angrybirdsjs/angrybirdsjs.github.io`](https://github.com/angrybirdsjs/angrybirdsjs.github.io) | angry birds (independent recreation) | Rejected — not the original Rovio game |
| [`AashishChakravarty/solitaire`](https://github.com/AashishChakravarty/solitaire) | Google Solitaire (independent Klondike alternative) | Rejected — not Google's game |
| [`bassdrum4/bored`](https://github.com/bassdrum4/bored) | 8 Ball Pool, Asteroids, Pong, Tetris | Rejected generic game clones; 8 Ball Pool identity still unverified |
| [`BenOg1/JZ3R0-Leening677`](https://github.com/BenOg1/JZ3R0-Leening677) | DOOM, Doge Miner, FNAF 1, FNAF 3, Geo Dash, Happy Wheels, Hollow Knight, Plants vs. Zombies, Run 3, Slither.io | Lead found |
| [`bibhuticoder/snake.io`](https://github.com/bibhuticoder/snake.io) | Slither.io (single-player AI-snake alternative) | Rejected — not the original multiplayer game |
| [`chirag127/games`](https://github.com/chirag127/games) | 2048, Tetris, Tic Tac Toe | Rejected — independent implementations, not original game builds |
| [`CoolDude2349/Offline-HTML-Games-Pack`](https://github.com/CoolDude2349/Offline-HTML-Games-Pack) | YoHoHo.io | Lead found |
| [`dev-ananta/games`](https://github.com/dev-ananta/games) | PolyTrack | Lead found |
| [`fluchive/solitaire`](https://github.com/fluchive/solitaire) | Google Solitaire | Lead found |
| [`games-hosting/GameHub`](https://github.com/games-hosting/GameHub) | Undertale | Lead found |
| [`GameXp404/File-GameHub`](https://github.com/GameXp404/File-GameHub) | 2048, Asteroids, Connect 4, Pong, Tetris, Tic Tac Toe | Rejected — generic independent implementations, not original game builds |
| [`Gams-Offline/Gams`](https://github.com/Gams-Offline/Gams) | Burrito Bison, Hole.IO, Learn To Fly Idle, Learn to Fly 3 | Imported — all four original builds imported into NOVA; runtime testing pending |
| [`genizy/google-doodles`](https://github.com/genizy/google-doodles) | Google Doodle Baseball original assets (`baseball/`) | Imported — original Doodle assets copied locally from pinned commit 40ec0a87ee9f32365afcf40edc257ae8afacde26 |
| [`genizy/fnaf`](https://github.com/genizy/fnaf) | FNAF 1, FNAF 3 | Lead found — complete original game resource chunks identified; NOVA import still pending |
| [`freebuisness/assets`](https://github.com/freebuisness/assets) | Ragdoll Archers original Unity WebGL build (`186/Build/`) | Imported — original wrapper and complete Unity data/framework/WASM assets stored locally in NOVA |
| [`AsePlayer/Stick-War-Classic`](https://github.com/AsePlayer/Stick-War-Classic) | Stick War 1 original SWF (`Stick_War_1.swf`) | Imported — original SWF stored locally in NOVA and launched with local Ruffle runtime |
| [`Angry512/nacho-cs.github.io`](https://github.com/Angry512/nacho-cs.github.io) | Cluster Rush original Unity WebGL build (`Release/NG.asm.js`, `NG.data`, `NG.js`, `NG.mem`, `UnityLoader.js`) | Imported — original game assets are stored locally under NOVA website/games/cluster-rush/Build/ |
| [`hilfig3r/lolshooter2`](https://github.com/hilfig3r/lolshooter2) | Funny Shooter 2 (GoGoMan v1.0.1 Unity WebGL) | Imported — original Unity loader, framework, WASM, data, and local SDK files copied into NOVA |
| [`Hiberno/gameshub`](https://github.com/Hiberno/gameshub) | FNAF 1, FNAF 3, Google Baseball, Vex 7, Cluster Rush, Angry Birds, Ragdoll Hit, Ragdoll Archers, Drift Boss, Funny Shooter 2, Happy Wheels, Snowball.io, Territorial.io | Imported — original FNAF 1/3, Google Baseball, Vex 7, Cluster Rush, Angry Birds, Ragdoll Hit, and Ragdoll Archers builds are in NOVA; remaining leads require technical inspection |
| [`HTML5GameArchive/gfiles`](https://github.com/HTML5GameArchive/gfiles) | 1v1.LOL, BTD 4, Cluster Rush, Crossy Road, DOOM, Friday Night Funkin, Run 3, Slither.io | Blocked, Lead found |
| [`Jannes-Br/OfflineArcade`](https://github.com/Jannes-Br/OfflineArcade) | Escape Road 2 | Lead found |
| [`jaredhuntersmith/zombies`](https://github.com/jaredhuntersmith/zombies) | COD Zombies | Blocked |
| [`JeffreyHamilton6399/arcadia`](https://github.com/JeffreyHamilton6399/arcadia) | Geo Dash, Helix Jump, Run 3 (2D alternative) | Rejected — lookalike builds, not the original games |
| [`Kaushik-hub306/dropzone-royale`](https://github.com/Kaushik-hub306/dropzone-royale) | Fortnite (Geforce NOW) | No match found |
| [`kunjgit/GameZone`](https://github.com/kunjgit/GameZone) | Chess.com | Lead found |
| [`laparda14/Ragdoll-archers`](https://github.com/laparda14/Ragdoll-archers) | Ragdoll Archers | Blocked |
| [`levxyca/doodle-jump`](https://github.com/levxyca/doodle-jump) | Doodle Jump (CSS-shape local alternative) | Rejected — not the original game |
| [`linkingtechnologies/libre-arcade`](https://github.com/linkingtechnologies/libre-arcade) | Asteroids, Tic Tac Toe | Rejected — independent generic implementations, not original game builds |
| [`ljy969/DEAL-OR-NO-DEAL`](https://github.com/ljy969/DEAL-OR-NO-DEAL) | Deal or No Deal (26-case independent recreation) | Rejected — independent recreation, not the original game |
| [`Lord1Egypt/offline-games`](https://github.com/Lord1Egypt/offline-games) | 2048, 8 Ball Pool, Tic Tac Toe | Rejected generic implementations; exact 8 Ball Pool identity not verified |
| [`maomao1OvO1/maomao1OvO1.github.io`](https://github.com/maomao1OvO1/maomao1OvO1.github.io) | 2048 | Lead found |
| [`md-abu-kayser/drive-mad`](https://github.com/md-abu-kayser/drive-mad) | Drive Mad (wrapper candidate) | Blocked — game WASM/data loaded from external OpenProcessing URLs |
| [`nearbycoder/hapless-wheels`](https://github.com/nearbycoder/hapless-wheels) | Happy Wheels | Blocked |
| [`pmaxhogan/pixel-shooter`](https://github.com/pmaxhogan/pixel-shooter) | Pixel Shooter (server-based alternative; exact identity unverified) | Blocked — AGPL-3.0; Node WebSocket server required |
| [`NiharA17/17-0-game`](https://github.com/NiharA17/17-0-game) | 17-0 | Blocked |
| [`saiuttejr/GameBox`](https://github.com/saiuttejr/GameBox) | 2048, Connect 4, Tetris, Tic Tac Toe, Whack-a-Mole | Rejected — generic independent implementations, not original game builds |
| [`sathviktn/Guess-The-Price`](https://github.com/sathviktn/Guess-The-Price) | Guess the Price | Blocked |
| [`sausi-7/games`](https://github.com/sausi-7/games) | Crossy Road (independent clone) | Rejected — not the original Hipster Whale game |
| [`SoftbearStudios/kiomet`](https://github.com/SoftbearStudios/kiomet) | Kiomet | Blocked |
| [`stahllll/simple-games`](https://github.com/stahllll/simple-games) | 2048, Asteroids, Connect 4, Doodle Jump, Pong, Tetris, Tic Tac Toe, Whack-a-Mole | Rejected — generic independent implementations, not original game builds |
| [`theRealPadster/coffee-shop-game`](https://github.com/theRealPadster/coffee-shop-game) | Coffee Shop (independent reimplementation) | Rejected — not the NOVA target game |
| [`Trickiy/Offline_html5`](https://github.com/Trickiy/Offline_html5) | 2048, Drive Mad, Google Snake Modded | Rejected — independent alternatives, not the original named games |
| [`tripplyons/pokeemerald-wasm`](https://github.com/tripplyons/pokeemerald-wasm) | Pokémon Emerald | Blocked |
| [`wavde/games`](https://github.com/wavde/games) | 2048, Tic Tac Toe | Rejected — generic independent implementations, not original game builds |
| [`XxFluffyAsherxX/Eaglercraft-1.12.2`](https://github.com/XxFluffyAsherxX/Eaglercraft-1.12.2) | Minecraft 1.12.2 Void | Lead found |
| [`yahayuta/mini_games`](https://github.com/yahayuta/mini_games) | 2048, Tetris | Rejected — generic independent implementations, not original game builds |
| [`Zotronix/Krillion-Static`](https://github.com/Zotronix/Krillion-Static) | Krillion | Blocked |

| [`nexu-io/opengame`](https://github.com/nexu-io/opengame) | 27 independent local game templates mapped to NOVA titles | Rejected — genre lookalikes, not the original NOVA games; removed from nova-8 |
| [`henshmi/Classic-Pool-Game`](https://github.com/henshmi/Classic-Pool-Game) | 8 Ball Pool alternative | Rejected — not Miniclip's original game |
| [`dsidxavekko/openhole`](https://github.com/dsidxavekko/openhole) | Hole.IO alternative | Rejected — not Voodoo's original game |
| [`MohamedGamil/terra`](https://github.com/MohamedGamil/terra) | Territorial.io alternative | Rejected — not the original Territorial.io game |

## Original-game import standard

Each game added to this repository should have its own folder and a `README.md` recording:

1. NOVA catalog title and upstream game title.
2. Original repository/site URL, author/maintainer, and exact file path or release.
3. Upstream copyright notices and separate third-party asset notices, retained for provenance.
4. Local modifications, vendored dependencies, build steps, and any online services still required.
5. Actual verification status, test date, browser, and whether it launches through NOVA.

Do not substitute a clone, genre lookalike, or independent reimplementation for the named game. A remote iframe or portal link is not a local game build. A wrapper is only a local import when its actual game data and runtime dependencies are included.

## Important distinction

The upstream repository is the **origin**. A future `games/<slug>/` directory will be NOVA's **adapted copy/build**. Document both separately.


## Removed substitute builds

The following imports were independent alternatives or incomplete wrappers, not the original NOVA games. They must not be counted as replacements or reintroduced as local builds:

- Run 3: removed the 2D Arcadia runner; the original 3D Run 3 remains the target.
- Google Solitaire: removed the unrelated Klondike implementation; use Google's actual Solitaire game.
- Territorial.io: removed the unverified wrapper; the original Territorial.io remains the target.
- FNAF 1 and FNAF 3: removed incomplete local wrappers that referenced missing resource archives; keep the real hosted game destinations until the full original resource chunks are imported.
- The generic Nexu OpenGame template ports mapped to Ragdoll Archers, Smash Karts, YoHoHo.io, Ragdoll Hit, Survivor.io, Stumble Guys, BTD 4, Escape Road 2, Drift Boss, Drive Mad, Funny Shooter 2, FNAF, Learn to Fly 3, Idle Startup Tycoon, Merge Fruit, Mad Skills Motocross 2, Vex 7, Funny Shooter 3D, and other titles are genre alternatives, not the original games. They are not valid replacements.
- Removed additional substitutes: Stockfish Chess (not Chess.com), Freedoom (not the original DOOM game assets), Dropzone Royale (not Fortnite), Garden Defense (not Plants vs. Zombies), Longcat (not Google Snake), Pulsegrid (not the Friday Night Funkin mods), and Wyrdloom (not Fallout 2 or Undertale).

## Confirmed original imports

- Hiberno/gameshub (https://github.com/Hiberno/gameshub): original Angry Birds Unity WebGL game (offline/angrybirds.html), FNAF 1, FNAF 3, Google Doodle Baseball, Vex 7, Cluster Rush, Ragdoll Archers, and Ragdoll Hit are imported. The original game files are local; Cluster Rush Unity payload is separately imported from Angry512/nacho-cs.github.io, and Ragdoll Archers assets from freebuisness/assets.
- AsePlayer/Stick-War-Classic (https://github.com/AsePlayer/Stick-War-Classic): original Stick War 1 SWF imported and launched through NOVA's local Ruffle runtime.
- Gams-Offline/Gams (https://github.com/Gams-Offline/Gams): Burrito Bison (g/g/burritobison/), Hole.IO (g/holeio.html), Learn To Fly Idle (g/learntoflyidle.html and g/g/Ruffle/swfs/learntoflyidle.js), and Learn to Fly 3 (g/learntofly3.html and g/g/Ruffle/swfs/learntofly3/) are imported into NOVA with their actual game payloads and required runtimes. Runtime testing is pending.
