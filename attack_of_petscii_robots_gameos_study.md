# Attack of the PETSCII Robots C64 Source Architecture and GameOS Porting Study

## Scope and source validation

This document analyzes the supplied C64 assembly implementation as a reference for a GameOS port. It covers the executable source in `C64ROBOTS.ASM` and the included AI and world-simulation source in `BACKGROUND_TASKS.ASM`. The intentionally omitted map, tile, charset, sprite, and music binaries are treated as external resources rather than missing source.

| Validation item | Result |
| --- | --- |
| Source inclusion scan | The only `!SOURCE` directive is `BACKGROUND_TASKS.ASM`, and that file is present. |
| Symbol resolution scan | 979 labels were identified. All 350 symbolic `JSR`, `JMP`, and dispatch-table targets resolve in the supplied source. |
| External calls | All remaining code entry points are numeric C64 KERNAL, IRQ-chain, or music-driver addresses. |
| Executable image size | A source-size pass places the assembled image at approximately $0801-$4ED8. This should be confirmed against the original assembler listing before relying on the exact final byte. |
| Asset limits | Exact binary lengths and binary-internal formats cannot be validated without the omitted assets; their load addresses and runtime interfaces are visible in source. |

Confidence level: high for control flow, state layout, routine interactions, and fixed addresses; medium for the exact final executable byte and external asset extents because no assembler listing or binaries were supplied.

## Architectural overview

```text
+----------------------+     +----------------------+     +----------------------+
| Input adapters       |     | Timer and IRQ        |     | Asset loaders        |
+----------------------+     +----------------------+     +----------------------+
           |                          |                          |
           +--------------------------+--------------------------+
                                      |
                                      v
                         +--------------------------+
                         | Game control and menus   |
                         +--------------------------+
                                      |
                                      v
                         +--------------------------+
                         | Main loop dispatcher     |
                         +--------------------------+
                                      |
                   +------------------+------------------+
                   |                                     |
                   v                                     v
       +--------------------------+          +--------------------------+
       | Player action routines   |          | Background AI scheduler  |
       +--------------------------+          +--------------------------+
                   |                                     |
                   +------------------+------------------+
                                      |
                                      v
                         +--------------------------+
                         | Shared world model       |
                         +--------------------------+
                                      |
                   +------------------+------------------+
                   |                                     |
                   v                                     v
       +--------------------------+          +--------------------------+
       | Map and sprite renderer  |          | Audio and information UI |
       +--------------------------+          +--------------------------+
```

The game is organized around a shared world model rather than isolated object instances. Entities are stored in parallel arrays, the map is a flat 128 by 64 tile array, and both foreground actions and background AI modify the same global coordinates, map pointers, unit index, and result flags. Rendering is mostly a reconstruction step: the visible map window and HUD are redrawn from shared state when required.

The main portability boundary is therefore not the 6502 instruction set. It is the separation between platform-independent game state and C64-specific presentation, timing, keyboard, disk, music, and sprite behavior.

## 1 Memory map

### 1.1 Whole-machine view

```text
+-------------------------+
| 0000 00FF Zero page     |
+-------------------------+
| 0100 05FF System RAM    |
+-------------------------+
| 0600 078F Game work RAM |
+-------------------------+
| 0801 4ED8 Code and data |
+-------------------------+
| 4ED9 5CFF Free gap      |
+-------------------------+
| 5D00 5EFF Unit records  |
+-------------------------+
| 5F00 5FFF Map gap       |
+-------------------------+
| 6000 7FFF Map tiles     |
+-------------------------+
| 8000 93FF Tile database |
+-------------------------+
| 9400 9FFF Free gap      |
+-------------------------+
| A000 Music driver       |
+-------------------------+
| C000 FFFF VIC bank      |
+-------------------------+
```

The executable range is calculated from instruction and data sizes in the supplied source, not from an original linker or assembler map. The fixed resource and state ranges are explicit in the source.

### 1.2 Zero page and system workspace

| Range | Symbols or use | Meaning |
| --- | --- | --- |
| $0023 | `TILE` | Current map or render tile ID. |
| $0024-$0025 | `TEMP_X`, `TEMP_Y` | Loop and rendering temporaries. |
| $0026-$0027 | `MAP_X`, `MAP_Y` | Absolute map coordinate used by map, collision, and AI helpers. |
| $0028-$0029 | `MAP_WINDOW_X`, `MAP_WINDOW_Y` | Top-left coordinate of the visible 11 by 7 logical-tile window. |
| $002A-$0030 | `DECNUM`, `ATTRIB`, `UNIT`, `TEMP_A` through `TEMP_D` | Global operation parameters and scratch values. |
| $0031-$0033 | `CURSOR_X`, `CURSOR_Y`, `CURSOR_ON` | Selection cursor coordinate and sprite definition. |
| $0034-$0039 | `REDRAW_WINDOW`, `MOVE_RESULT`, `UNIT_FIND`, `MOVE_TYPE`, `SCREEN_SHAKE`, `PRECALC_COUNT` | Cross-subsystem flags and results. |
| $003E-$003F | `GOAT_ZERO1`, `GOAT_ZERO2` | Reserved by the GoatTracker music code. |
| $00C5 | KERNAL last-key state | Used by keyboard repeat handling. |
| $00C6 | KERNAL keyboard-buffer count | Cleared when debouncing or changing modes. |
| $00FB-$00FC | Source or message pointer | Used by text, screen decompression, decimal output, and map-name lookup. |
| $00FD-$00FE | Destination or map pointer | Used by map addressing, screen decompression, bit plotting, and direct tile writes. |
| $0289-$0291 | KERNAL keyboard controls | Keyboard enable, repeat policy, repeat timer, and character-set switching state. |
| $0314-$0315 | IRQ vector | Replaced with `RUNIRQ`. |

The use of $FB-$FE as universal pointer registers is pervasive. In GameOS, these should become explicit parameters or local pointers; otherwise unrelated services will retain hidden coupling and non-reentrancy.

### 1.3 Low-RAM game workspace

| Range | Size | Symbol | Use |
| --- | --- | --- | --- |
| $0600-$063F | 64 | `UNIT_TIMER_A` | Primary per-unit scheduler countdown. |
| $0640-$067F | 64 | `UNIT_TIMER_B` | Secondary timer, animation divider, or lifetime field. |
| $0680-$06BF | 64 used | `UNIT_TILE` | Current rendered tile for each unit. The source comment says 32 bytes, but code indexes this array for the 64-slot model. |
| $06C0-$06FF | 64 | Reserved or unused | Commented-out movement arrays formerly occupied this area. |
| $0700-$070F | 16 | `EXP_BUFFER` | Original tiles saved by the large-explosion rays. |
| $0710-$075C | 77 | `MAP_PRECALC` | 11 by 7 visible-unit overlay buffer. |
| $075D-$0768 | 12 | `SNES_B` through `SNES_BACK_R` | Current SNES button states. |
| $0769-$0774 | 12 | `LAST_B` through `LAST_BACK_R` | Prior SNES button states. |
| $0775-$0780 | 12 | `NEW_B` through `NEW_BACK_R` | Latched button-press edges. |
| $0781-$078D | 13 | `KEY_MOVE_UP` through `KEY_MOVE` | Configurable keyboard bindings. |
| $078E | 1 | `PLAYER_DIRECTION` | 0 up, 6 down, 12 left, 18 right; offsets select sprite groups. |
| $078F | 1 | `MUSIC_STATE` | Zero disables the IRQ music-play call. |

### 1.4 Executable and static data

| Range | Use |
| --- | --- |
| $0801-$4ED8 approximately | BASIC SYS stub, all main code, included background code, compressed screens, messages, lookup tables, and sound-effect streams. |
| $4ED9-$5CFF approximately | Unused gap before map-loaded unit records. |

The source uses self-modifying code in the AI dispatcher, door dispatcher, elevator dispatcher, screen decompressor end test, map overview scanner, and several presentation helpers. A GameOS port should replace these with explicit tables, loops, and parameters.

### 1.5 Map-file image and world map

| Range | Size | Field |
| --- | --- | --- |
| $5D00-$5D3F | 64 | `UNIT_TYPE` |
| $5D40-$5D7F | 64 | `UNIT_LOC_X` |
| $5D80-$5DBF | 64 | `UNIT_LOC_Y` |
| $5DC0-$5DFF | 64 | `UNIT_A` |
| $5E00-$5E3F | 64 | `UNIT_B` |
| $5E40-$5E7F | 64 | `UNIT_C` |
| $5E80-$5EBF | 64 | `UNIT_D` |
| $5EC0-$5EFF | 64 | `UNIT_HEALTH` |
| $5F00-$5FFF | 256 | Unused or reserved page between unit records and map data. |
| $6000-$7FFF | 8192 | `MAP`, a 128 by 64 byte tile map. |

Map addressing is logically `address = $6000 + MAP_Y * 128 + MAP_X`. Movement bounds keep the player center far enough from map edges for an 11 by 7 viewport: X is limited to 5 through 122 and Y to 3 through 60.

The map file contains the durable unit metadata and map tiles. Timers and `UNIT_TILE` live elsewhere, so their initialization depends on program defaults and AI behavior rather than being part of the documented map-file block. This is a point to verify against the original map-building tools during the port.

### 1.6 Tile database

| Range | Size | Meaning |
| --- | --- | --- |
| $8000-$80FF | 256 | `DESTRUCT_PATH`: replacement tile after destruction. |
| $8100-$81FF | 256 | `TILE_ATTRIB`: behavior bits for each tile. |
| $8200-$8AFF | 2304 | Nine 256-byte character planes for the 3 by 3 character representation. |
| $8B00-$93FF | 2304 | Nine 256-byte C64 color planes for the same 3 by 3 representation. |

| Bit | Mask | Observed meaning |
| --- | --- | --- |
| 0 | $01 | Walkable and valid for bomb or magnet placement. |
| 1 | $02 | Hoverable; selected when `MOVE_TYPE` is hover. |
| 2 | $04 | Tile object can be moved. |
| 3 | $08 | Tile follows `DESTRUCT_PATH` after a blast. |
| 4 | $10 | Projectiles and explosion rays can see or pass through. |
| 5 | $20 | Destination can receive a moved object. |
| 6 | $40 | Tile can be searched. |
| 7 | $80 | No use was found in the supplied source. |

### 1.7 Music, VIC, sprite, and overview memory

| Range or address | Use |
| --- | --- |
| $A000 | Music initialization and song selection entry. |
| $A003 | Per-IRQ music playback entry. |
| $A006 | Sound-effect playback entry. |
| $D000-$D02E | VIC-II sprite positions, modes, enable bits, scroll/shake, border, background, and sprite colors. |
| $D418 | SID master volume. |
| $D800-$DBE7 | 1000-byte color RAM for the active screen. |
| $E000-$E3E7 | Gameplay, menu, information, and map-overview screen RAM. |
| $E3F8-$E3FF | Eight VIC sprite pointers. |
| $E400-$EEBF | Sprite graphics through pointer $BA. |
| $EEC0-$EFFF | Unused gap before charset. |
| $F000-$F7FF | Loaded character set. |
| $F800-$F9FF | Duplicate of the first 64 characters for alternate VIC layout. |
| $FA00-$FBFF | No explicit use found. |
| $FC00-$FFFF | 1024-byte one-bit full-map overview buffer in RAM beneath KERNAL ROM. |

### 1.8 Unit-slot model

| Slots | Role |
| --- | --- |
| 0 | Player. |
| 1-27 | Robots and other physical actors checked by normal collision and remaining-robot statistics. |
| 28-31 | Four-slot pool for projectiles, explosions, bombs, magnets, and transient combat effects. |
| 32-47 | Doors, elevators, and non-sprite world mechanisms. |
| 48-63 | Hidden searchable items represented as coordinate rectangles. |

The entity model is a structure of arrays. `UNIT_A` through `UNIT_D` have no universal meaning; every AI type defines its own interpretation. This is compact but is the largest semantic hazard for a port. A typed union or per-type component schema would preserve the compact resource format while making the runtime safer.

The health comment says 0 through 11, while gameplay code treats 12 as full health. The port should standardize full health as 12 unless original game data proves otherwise.

## 2 Subsystems and module interactions

### 2.1 Startup, loading, and menu control

```text
+--------------+     +--------------+     +--------------+     +--------------+
| Basic entry  |     | Asset load   |     | Intro menu   |     | Game init    |
+--------------+     +--------------+     +--------------+     +--------------+
       |                    |                    |                    |
       | machine setup      |                    |                    |
       |------------------->|                    |                    |
       |                    | tiles charset      |                    |
       |                    | music sprites      |                    |
       |                    |------------------->|                    |
       |                    |                    | choose map input   |
       |                    |                    | difficulty         |
       |                    |                    |------------------->|
       |                    |                    |                    | load map
       |                    |                    |                    | reset state
       |                    |                    |                    | draw screen
       |                    |                    |                    | start music
       |                    |                    |                    | enter loop
```

The program enters through a BASIC line that performs `SYS 2061`. Startup configures the C64, loads all persistent visual and audio assets, hooks the IRQ, moves the VIC-II into the $C000-$FFFF bank, and then enters a menu. Only the selected map is reloaded for each session. GameOS should turn these direct KERNAL load calls into resource requests with explicit resource types: tile database, charset or font, sprite atlas, music package, and level image.

### 2.2 Foreground and background execution

```text
+------------------------+
| IRQ sets tick latch    |
+------------------------+
            |
            v
+------------------------+
| Main loop polls input  |
+------------------------+
            |
            v
+------------------------+
| Player action changes  |
| unit arrays or map     |
+------------------------+
            |
            v
+------------------------+
| Background task scans  |
| units zero through 63  |
+------------------------+
            |
            v
+------------------------+
| AI changes map units   |
| timers health effects  |
+------------------------+
            |
            v
+------------------------+
| Redraw flag requests   |
| visible window update  |
+------------------------+
```

There are two cooperating time domains:

1. The IRQ runs at the video interrupt cadence and updates clocks, animation data, delay counters, and a one-bit background-work latch.
2. Foreground code calls `BACKGROUND_TASKS` opportunistically from the main loop and from modal interactions such as object selection, searching, and moving objects.

This means modal input does not freeze AI, but long foreground work can collapse multiple IRQ ticks into one background simulation step because `BGTIMER1` is a latch rather than a counter. Preserve this behavior intentionally or replace it with a queued fixed-step scheduler and retune all timer constants.

### 2.3 Input subsystem

The input layer has three modes: standard keyboard, captured custom keyboard, and SNES pad. Keyboard movement combines KERNAL scanning with a game-owned repeat timer. The SNES reader is a hardware adapter that produces current state, previous state, and latched press edges. The main loop maps both input paths into the same movement, fire, item, search, move-object, pause, music, and map routines.

For GameOS, the clean abstraction is an action-state API with both level and edge semantics: `is_down(action)` for repeating movement and `pressed(action)` for fire, inventory, pause, and modal confirmation.

### 2.4 World model, movement, and collision

```text
+--------------+     +--------------+     +--------------+     +--------------+
| Input path   |     | Walk request |     | Map access   |     | Unit scan    |
+--------------+     +--------------+     +--------------+     +--------------+
       |                    |                    |                    |
       | set unit and mode  |                    |                    |
       |------------------->|                    |                    |
       |                    | target coordinate  |                    |
       |                    |------------------->|                    |
       |                    | tile attributes    |                    |
       |                    |<-------------------|                    |
       |                    | collision test     |                    |
       |                    |---------------------------------------->|
       |                    | unit found or none |                    |
       |                    |<----------------------------------------|
       |                    | update location    |                    |
       | move result        |                    |                    |
       |<-------------------|                    |                    |
       | animate and redraw |                    |                    |
```

The four movement functions are shared by the player and AI. The caller selects the current slot in `UNIT` and selects walk or hover capability in `MOVE_TYPE`. A move succeeds only when the target is inside the hard-coded viewport-safe world bounds, the target tile contains the required attribute bit, and no unit in slots 0 through 27 occupies the coordinate.

Collision is point-based for physical units. Hidden objects use rectangular extents from `UNIT_C` and `UNIT_D`. Doors and other mechanisms are represented primarily by map tiles and unit state rather than by the normal physical collision scan.

### 2.5 Background scheduler and AI

```text
+--------------+     +--------------+     +--------------+     +--------------+
| Main caller  |     | Background   |     | Unit arrays  |     | AI routine   |
+--------------+     +--------------+     +--------------+     +--------------+
       |                    |                    |                    |
       | call               |                    |                    |
       |------------------->|                    |                    |
       |                    | test tick latch    |                    |
       |                    | read type timer    |                    |
       |                    |------------------->|                    |
       |                    | scan next unit     |                    |
       |                    | dispatch by type   |                    |
       |                    |---------------------------------------->|
       |                    |                    | update state       |
       |                    |                    |<-------------------|
       |                    | jump to scan loop  |                    |
       |                    |<----------------------------------------|
       | return after 64    |                    |                    |
       |<-------------------|                    |                    |
```

`BACKGROUND_TASKS` scans slots 0 through 63 in deterministic ascending order. A nonzero primary timer is decremented and the slot is skipped. When timer A reaches zero, the unit type indexes split low-byte and high-byte dispatch tables. The target address is written into a self-modified `JMP $0000`. AI routines do not return conventionally; they jump back to `AILP`, preserving the single scheduler pass.

This deterministic slot order affects collisions, chained explosions, redraws, and access to the four transient slots. A GameOS implementation should preserve order until gameplay equivalence is established.

### 2.6 Rendering subsystem

The gameplay viewport is 11 by 7 logical tiles. Every logical tile expands to a 3 by 3 C64 character block, producing a 33 by 21 character playfield. The player is not rendered into the map overlay; instead three VIC sprites stay centered over the scrolled world. Other visible units are copied into a 77-byte overlay buffer, then drawn as transparent 3 by 3 tiles over the map background.

A redraw is deferred through `REDRAW_WINDOW`. The IRQ and AI routines can raise the flag. `BACKGROUND_TASKS` performs the actual redraw only on a background tick. Direct foreground operations sometimes call `DRAW_MAP_WINDOW` immediately for modal feedback.

For GameOS, split rendering into model extraction and backend drawing: build a viewport tile list plus actor overlays, then submit it to the selected video service. The C64 direct-screen and sprite routines should become one backend, not part of gameplay logic.

### 2.7 Combat and damage

```text
+--------------+     +--------------+     +--------------+     +--------------+
| Fire input   |     | Fire setup   |     | Unit pool    |     | Projectile AI|
+--------------+     +--------------+     +--------------+     +--------------+
       |                    |                    |                    |
       | direction weapon   |                    |                    |
       |------------------->|                    |                    |
       |                    | find slot 28 to 31 |                    |
       |                    |------------------->|                    |
       |                    | create type range  |                    |
       |                    | ammo and position  |                    |
       |                    |------------------->|                    |
       |                    |                    | later tick         |
       |                    |                    |------------------->|
       |                    |                    |                    | move one tile
       |                    |                    |                    | test impact
       |                    |                    |                    | damage or blast
       |                    |                    | updated state      |
       |                    |                    |<-------------------|
```

Player and rollerbot fire both allocate from slots 28 through 31. Direction is encoded as unit type 12 through 15. `UNIT_B` distinguishes pistol from plasma, and `UNIT_A` holds remaining range. Pistol impact becomes a small explosion and applies one point of damage. Plasma impact converts the projectile into a type-6 large explosion and clears the single-active-plasma lock.

Large explosions are serialized globally with `BIG_EXP_ACT`. Eight rays, each up to two cells long, store up to 16 original tiles. Rays stop at tiles whose attribute bit 4 is clear. The blast applies 11 damage to occupying units, waits, then restores each tile or follows its destruction path. Explosive canisters spawn delayed chained explosions.

```text
+--------------+     +--------------+     +--------------+     +--------------+
| Bomb AI      |     | Blast phase  |     | Map tiles    |     | Unit damage  |
+--------------+     +--------------+     +--------------+     +--------------+
       |                    |                    |                    |
       | timer reaches zero |                    |                    |
       |------------------->|                    |                    |
       |                    | save 16 ray tiles  |                    |
       |                    |------------------->|                    |
       |                    | write blast tiles  |                    |
       |                    | test each position |                    |
       |                    |---------------------------------------->|
       |                    | wait phase timer   |                    |
       |                    | restore or destroy |                    |
       |                    |------------------->|                    |
       |                    | clear global flags |                    |
       |<-------------------|                    |                    |
```

### 2.8 Inventory, search, and movable objects

```text
+--------------+     +--------------+     +--------------+     +--------------+
| Player       |     | Cursor flow  |     | Map and item |     | Inventory UI |
+--------------+     +--------------+     +--------------+     +--------------+
       |                    |                    |                    |
       | start search       |                    |                    |
       |------------------->|                    |                    |
       | choose direction   |                    |                    |
       |                    | target coordinate  |                    |
       |                    |------------------->|                    |
       |                    | searchable test    |                    |
       |                    | hidden unit scan   |                    |
       |                    |<-------------------|                    |
       |                    | remove found item  |                    |
       |                    | update inventory   |                    |
       |                    |---------------------------------------->|
       | result message     |                    |                    |
       |<-------------------|                    |                    |
```

Hidden objects are units 48 through 63. Search first requires tile attribute bit 6. Crates may be replaced through `DESTRUCT_PATH`, then a timed progress animation runs while background AI continues. A matching hidden-unit rectangle is consumed and converted into keys, ammo, bombs, EMP charge, medkit points, or magnets.

Object movement is tile-based. The source tile needs bit 2, the destination needs bit 5, and the destination must be free of physical units. A hidden object associated with the moved map object has its coordinate updated. This relationship is implicit and should become explicit in the GameOS object model.

### 2.9 World mechanisms

Doors, elevators, trash compactors, transporters, rafts, bombs, and magnets are all units driven by the same scheduler. They are state machines encoded in `UNIT_A` through `UNIT_D`, timers, map tiles, and type changes.

| Mechanism | State representation | Important interaction |
| --- | --- | --- |
| Automatic door | `UNIT_A` orientation, `UNIT_B` six-state phase, `UNIT_C` lock key. | Opens on proximity when unlocked; delays closing if the center tile is obstructed. |
| Elevator | `UNIT_B` six-state door phase, `UNIT_C` floor, `UNIT_D` maximum floor. | The C64 selector teleports the player between type-19 units representing floors. |
| Transporter | `UNIT_A` activation rule, `UNIT_B` completion or relocation mode, `UNIT_C/D` target. | Type changes from 7 to 23 for the dematerialization visual. |
| Trash compactor | `UNIT_A` four-state phase. | Rewrites a two-by-two tile assembly and kills a trapped physical unit. |
| Raft | `UNIT_A` direction, `UNIT_B/C` endpoints. | Rewrites water and raft tiles and carries the player when coordinates match. |
| Magnet | Type 20 lifetime and contact detector. | Player recovers it; a robot stores its original type in `UNIT_D` and becomes type 21. |

### 2.10 UI, audio, and full-map view

The HUD is tightly bound to fixed screen and sprite locations. Information messages use a three-line scrolling panel. Static screens use a custom run-length encoding. Audio is mediated through a loaded driver at $A000, while the IRQ calls its playback entry every tick.

The full-map view is a separate renderer. It converts each map tile into one bit according to walkability, stores the 128 by 64 overview in $FC00-$FFFF, and blinks player or robot markers. In GameOS this can be a normal map-screen scene using the same model rather than a bank-switching special case.

## 3 Routine breakdown

The tables below treat callable entry points, AI dispatch targets, and meaningful state-machine entries as routines. Local branch labels that only implement control flow are not catalogued individually unless they represent a persistent state.

### 3.1 Startup, loading, menu, and configuration

| Routine | Source | Purpose | Important state and calls |
| --- | --- | --- | --- |
| `BASIC` | C64ROBOTS.ASM:145 | Program entry and machine bootstrap. | Installs the BASIC SYS stub, configures CIA user-port lines, VIC colors and bank state, disables BASIC ROM, loads assets, installs IRQ, selects controls, then jumps to the intro menu. |
| `INIT_GAME` | C64ROBOTS.ASM:175 | Creates a fresh level session. | Resets effects and inventory, loads the selected map, applies difficulty, centers the window, draws HUD and player, starts level music, initializes unit timers, then enters `MAIN_GAME_LOOP`. |
| `TILE_LOAD_ROUTINE` | C64ROBOTS.ASM:2429 | Loads `tileset.gfx` at $8000. | Uses KERNAL SETNAM, SETLFS, LOAD, and CLOSE. |
| `MAP_LOAD_ROUTINE` | C64ROBOTS.ASM:2446 | Loads the selected level image at $5D00. | The filename suffix is patched by `DISPLAY_MAP_NAME`. |
| `LOAD_CHARSET` | C64ROBOTS.ASM:2489 | Loads the character set at $F000. | Copies the first 512 bytes to $F800-$F9FF while ROM is banked out. |
| `LOAD_SPRITES` | C64ROBOTS.ASM:2532 | Loads sprite graphics at $E400. | The asset supplies cursor, inventory, weapon, player, and death sprites. |
| `LOAD_MUSIC` | C64ROBOTS.ASM:2557 | Loads the music driver and songs at $A000. | The code later calls entry points $A000, $A003, and $A006. |
| `DISPLAY_LOAD_MESSAGE1` | C64ROBOTS.ASM:2463 | Prints the tile-loading message. | Uses KERNAL CHROUT. |
| `DISPLAY_LOAD_MESSAGE2` | C64ROBOTS.ASM:2473 | Writes the map-loading message and selected map name. | Writes directly into screen RAM. |
| `SETUP_INTERRUPT` | C64ROBOTS.ASM:270 | Hooks the C64 IRQ vector. | Stores `RUNIRQ` in $0314-$0315 under SEI and then reenables interrupts. |
| `SET_INITIAL_TIMERS` | C64ROBOTS.ASM:481 | Starts the game clock and staggers unit timers. | Initializes unit slots 1 through 47 with distinct timer A values and clears timer B. |
| `SETUP_SPRITE` | C64ROBOTS.ASM:4245 | Initializes VIC sprite modes, colors, and fixed HUD/player positions. | Player uses sprites 5 through 7 as three overlaid monochrome layers. |
| `INTRO_SCREEN` | C64ROBOTS.ASM:3463 | Runs title music and the interactive main menu. | Handles keyboard and SNES navigation, menu highlighting, map choice, controls, difficulty, and command execution. |
| `MENU_UP` | C64ROBOTS.ASM:3557 | Moves the menu selection upward. | Updates highlight colors and plays the menu sound. |
| `MENU_DOWN` | C64ROBOTS.ASM:3571 | Moves the menu selection downward. | Updates highlight colors and plays the menu sound. |
| `EXEC_COMMAND` | C64ROBOTS.ASM:3585 | Dispatches the selected menu command. | Starts a game or cycles map, difficulty, or control method. |
| `PAUSE_UNTIL_NEXT_CYCLE` | C64ROBOTS.ASM:3621 | Waits for two IRQ tick-latch transitions. | Used before disk activity to avoid leaving sound playback in an unstable phase. |
| `CYCLE_CONTROLS` | C64ROBOTS.ASM:3633 | Cycles standard keyboard, custom keyboard, and SNES modes. | Updates `CONTROL` and the menu text. |
| `CYCLE_MAP` | C64ROBOTS.ASM:3660 | Advances the level selection from 0 through 12. | Calls `DISPLAY_MAP_NAME`. |
| `DISPLAY_MAP_NAME` | C64ROBOTS.ASM:3670 | Displays the selected map title and patches the map filename. | Writes the level letter into `MAPNAME+6`. |
| `CALC_MAP_NAME` | C64ROBOTS.ASM:3684 | Computes a pointer to a 16-byte map-name entry. | Returns the pointer in $FB-$FC and Y equal to zero. |
| `HIGHLIGHT_MENU_OPTION` | C64ROBOTS.ASM:3710 | Animates the selected menu row. | Uses the IRQ-updated sprite color state as the highlight color. |
| `UNHIGHLIGHT_MENU_OPTION` | C64ROBOTS.ASM:3728 | Restores the prior menu row to green. | Writes ten color cells. |
| `CHANGE_DIFFICULTY_LEVEL` | C64ROBOTS.ASM:3742 | Updates the title-screen robot face. | Copies character and color patterns based on `DIFF_LEVEL`. |
| `SET_DIFF_LEVEL` | C64ROBOTS.ASM:3803 | Applies the chosen difficulty after map load. | Dispatches to easy or hard transformations; normal leaves map data unchanged. |
| `SET_DIFF_EASY` | C64ROBOTS.ASM:3813 | Doubles quantities of non-key hidden items. | Scans hidden slots 48 through 63. |
| `SET_DIFF_HARD` | C64ROBOTS.ASM:3827 | Converts patrol hoverbots to attack AI. | Changes types 2 and 3 to type 4 in unit slots below 28. |
| `SET_CONTROLS` | C64ROBOTS.ASM:4162 | Installs standard controls or invokes custom-key capture. | Copies 13 key codes into $0781-$078D. |
| `SET_CUSTOM_KEYS` | C64ROBOTS.ASM:4192 | Captures 13 user-selected key codes. | Displays a custom-key screen and uses KERNAL GETIN. |

### 3.2 Main-loop input and modal control

| Routine | Source | Purpose | Important state and calls |
| --- | --- | --- | --- |
| `MAIN_GAME_LOOP` | C64ROBOTS.ASM:541 | Top-level gameplay dispatcher. | Runs background work, checks player life state, then dispatches keyboard/custom-key or SNES actions. |
| `SNES_CONTROLER_READ` | C64ROBOTS.ASM:413 | Reads 12 serial SNES buttons through CIA 2 user-port pins. | Copies current to last state, latches and clocks bits, and sets edge-triggered `NEW_*` flags. |
| `CLEAR_SNES_PAD` | C64ROBOTS.ASM:465 | Clears pending SNES action flags. | Clears directional and action edges but leaves select and start handling to callers as coded. |
| `KEY_REPEAT` | C64ROBOTS.ASM:1431 | Implements movement-repeat timing for keyboard control. | Uses `KEYTIMER`, `KEY_FAST`, KERNAL key state $C5, and repeat timer $028C. |
| `AFTER_MOVE` | C64ROBOTS.ASM:1454 | Finalizes keyboard movement. | On success animates the player, recenters the window, updates sprite pointers, and chooses first or subsequent repeat delay. |
| `AFTER_MOVE_SNES` | C64ROBOTS.ASM:823 | Finalizes SNES movement. | Same visual update as `AFTER_MOVE`, plus directional edge clearing for accelerated repeats. |
| `PAUSE_GAME` | C64ROBOTS.ASM:866 | Pauses the game clock and asks whether to resume or exit. | Continues using the IRQ for music and timers but sets `CLOCK_ACTIVE` to zero. |
| `CLEAR_KEY_BUFFER` | C64ROBOTS.ASM:903 | Debounces keyboard input. | Temporarily disables KERNAL keyboard collection at $0289, clears $00C6, and arms `KEYTIMER`. |
| `CHEATER` | C64ROBOTS.ASM:848 | Debug routine that grants keys, weapons, ammo, and items. | Refreshes the HUD after modifying inventory. |
| `USER_SELECT_OBJECT` | C64ROBOTS.ASM:1677 | Moves a one-tile selection cursor in a chosen direction. | Keeps calling background tasks so AI continues while the player is choosing. |
| `CALC_COORDINATES` | C64ROBOTS.ASM:1663 | Converts cursor coordinates to absolute map coordinates. | Computes `MAP_X` and `MAP_Y` from cursor plus window origin. |

### 3.3 Item, search, and object actions

| Routine | Source | Purpose | Important state and calls |
| --- | --- | --- | --- |
| `USE_ITEM` | C64ROBOTS.ASM:912 | Dispatches the selected inventory item. | Item 1 bomb, 2 EMP, 3 medkit, 4 magnet. |
| `USE_BOMB` | C64ROBOTS.ASM:929 | Places a timed bomb in a free weapon/effect slot. | Uses slots 28 through 31, type 6, tile 130, and timer A equal to 100. |
| `USE_MAGNET` | C64ROBOTS.ASM:971 | Places a single active magnet. | Uses type 20 and a two-byte lifetime formed from timer B and `UNIT_A`; sets `MAGNET_ACT`. |
| `BOMB_MAGNET_COMMON1` | C64ROBOTS.ASM:1015 | Validates the selected placement square. | Erases the cursor, calculates absolute coordinates, reads the map tile, and returns the walkable-bit comparison in flags. |
| `BOMB_MAGNET_COMMON2` | C64ROBOTS.ASM:1037 | Reports a blocked placement. | Prints `MSG_BLOCKED` and plays the error sound. |
| `USE_EMP` | C64ROBOTS.ASM:1047 | Disables visible robots and electrocutes robots over water. | Scans slots 1 through 27 inside the 11 by 7 map window; normally sets timer A to 255. |
| `USE_MEDKIT` | C64ROBOTS.ASM:1105 | Consumes medkit points until player health reaches 12. | Updates health and item HUD, plays sound, and prints feedback. |
| `SEARCH_OBJECT` | C64ROBOTS.ASM:1478 | Searches a selected searchable tile for a hidden unit. | Runs an eight-step timed search animation, removes the hidden item, and updates the corresponding inventory or key state. |
| `MOVE_OBJECT` | C64ROBOTS.ASM:1780 | Moves a movable map tile to an adjacent valid destination. | Checks tile attribute bits, unit occupancy, hidden-object association, and special trash-compactor floor restoration. |

### 3.4 Player combat setup

| Routine | Source | Purpose | Important state and calls |
| --- | --- | --- | --- |
| `FIRE_UP` | C64ROBOTS.ASM:1145 | Selects pistol or plasma firing upward. | Sets player direction and updates the layered player sprite before dispatch. |
| `FIRE_DOWN` | C64ROBOTS.ASM:1211 | Selects pistol or plasma firing downward. | Sets player direction and updates the layered player sprite before dispatch. |
| `FIRE_LEFT` | C64ROBOTS.ASM:1277 | Selects pistol or plasma firing left. | Sets player direction and updates the layered player sprite before dispatch. |
| `FIRE_RIGHT` | C64ROBOTS.ASM:1343 | Selects pistol or plasma firing right. | Sets player direction and updates the layered player sprite before dispatch. |
| `FIRE_UP_PISTOL` | C64ROBOTS.ASM:1158 | Creates an upward pistol projectile. | Type 12, vertical projectile tile, range 3, weapon subtype 0. |
| `FIRE_DOWN_PISTOL` | C64ROBOTS.ASM:1224 | Creates a downward pistol projectile. | Type 13, vertical projectile tile, range 3, weapon subtype 0. |
| `FIRE_LEFT_PISTOL` | C64ROBOTS.ASM:1290 | Creates a leftward pistol projectile. | Type 14, horizontal projectile tile, range 5, weapon subtype 0. |
| `FIRE_RIGHT_PISTOL` | C64ROBOTS.ASM:1356 | Creates a rightward pistol projectile. | Type 15, horizontal projectile tile, range 5, weapon subtype 0. |
| `FIRE_UP_PLASMA` | C64ROBOTS.ASM:1181 | Creates an upward plasma projectile. | Rejects fire while another plasma shot or large explosion is active; sets `PLASMA_ACT`. |
| `FIRE_DOWN_PLASMA` | C64ROBOTS.ASM:1247 | Creates a downward plasma projectile. | Uses projectile type 13 with weapon subtype 1. |
| `FIRE_LEFT_PLASMA` | C64ROBOTS.ASM:1313 | Creates a leftward plasma projectile. | Uses projectile type 14 with weapon subtype 1. |
| `FIRE_RIGHT_PLASMA` | C64ROBOTS.ASM:1379 | Creates a rightward plasma projectile. | Uses projectile type 15 with weapon subtype 1. |
| `AFTER_FIRE` | C64ROBOTS.ASM:1409 | Completes projectile initialization. | Copies player position to the allocated slot, clears its timer, consumes ammo, and plays weapon audio. |

### 3.5 Viewport and screen rendering

| Routine | Source | Purpose | Important state and calls |
| --- | --- | --- | --- |
| `CACULATE_AND_REDRAW` | C64ROBOTS.ASM:1976 | Recenters the 11 by 7 logical-tile window on the player. | Sets origin to player X minus 5 and player Y minus 3 and raises `REDRAW_WINDOW`. |
| `MAP_PRE_CALCULATE` | C64ROBOTS.ASM:1993 | Builds a 77-byte overlay map for visible units. | Scans slots 1 through 31 and stores unit tiles by window-relative coordinate; bombs and magnets remain behind other units. |
| `DRAW_MAP_WINDOW` | C64ROBOTS.ASM:2059 | Renders the visible 11 by 7 tile window. | Reads map cells, plots 3 by 3 character tiles, overlays unit tiles, and finally draws the selection cursor. |
| `PLOT_TILE` | C64ROBOTS.ASM:2141 | Draws one opaque 3 by 3 tile and its nine colors. | Uses the nine tile-character planes and nine color planes indexed by `TILE`. |
| `PLOT_TRANSPARENT_TILE` | C64ROBOTS.ASM:2224 | Draws a unit overlay tile while treating character $3A as transparent. | Uses the same 3 by 3 character and color planes. |
| `DISPLAY_CURSOR` | C64ROBOTS.ASM:2337 | Shows or hides VIC sprite 0 at a logical tile coordinate. | Uses precomputed X and Y coordinate tables and `CURSOR_ON` as the sprite pointer. |
| `CHECK_FOR_WINDOW_REDRAW` | C64ROBOTS.ASM:2373 | Raises the redraw flag when the current unit is visible. | Tests the current `UNIT` against the 11 by 7 window bounds. |
| `DISPLAY_PLAYER_SPRITE` | C64ROBOTS.ASM:494 | Chooses three player-sprite layers for direction, animation frame, or death. | Writes sprite pointers $E3FD-$E3FF and player-layer colors. |
| `ANIMATE_PLAYER` | C64ROBOTS.ASM:4338 | Toggles the player unit tile between 96 and 97. | This tile state also selects the alternate sprite animation frame. |
| `DISPLAY_GAME_SCREEN` | C64ROBOTS.ASM:2597 | Decompresses the gameplay screen and color templates. | Writes screen RAM at $E000 and color RAM at $D800. |
| `DISPLAY_INTRO_SCREEN` | C64ROBOTS.ASM:2652 | Decompresses title screen text and colors. | Uses the common screen decompressor. |
| `DISPLAY_ENDGAME_SCREEN` | C64ROBOTS.ASM:2687 | Builds the final statistics screen. | Disables sprites, decompresses the template, and calls `DISPLAY_STATS`. |
| `DECOMPRESS_SCREEN` | C64ROBOTS.ASM:2795 | Expands a compact screen stream. | Byte 96 is a repeat marker; source and destination pointers are in $FB-$FC and $FD-$FE; end address operands are self-modified. |
| `INC_SOURCE` | C64ROBOTS.ASM:2833 | Increments the $FB-$FC source pointer. | Used by the screen decompressor. |
| `INC_DEST` | C64ROBOTS.ASM:2842 | Increments the $FD-$FE destination pointer. | Used by the screen decompressor. |
| `DECWRITE` | C64ROBOTS.ASM:2397 | Writes an unsigned byte as three decimal digits. | Uses `DECNUM` and destination pointer $FB-$FC. |
| `CS02` | C64ROBOTS.ASM:2583 | Fills all 1000 color-RAM cells with one color. | The immediate color operand is modified by callers. |

### 3.6 HUD and information panel

| Routine | Source | Purpose | Important state and calls |
| --- | --- | --- | --- |
| `RESET_KEYS_AMMO` | C64ROBOTS.ASM:2632 | Clears inventory, weapons, effects, and elapsed time. | Also clears active bomb, magnet, and plasma flags. |
| `DISPLAY_PLAYER_HEALTH` | C64ROBOTS.ASM:2853 | Renders up to 12 health points as six full or half blocks. | Reads player health at `UNIT_HEALTH` slot zero. |
| `CYCLE_ITEM` | C64ROBOTS.ASM:2879 | Advances selected item and refreshes the item HUD. | Wraps after item 4. |
| `DISPLAY_ITEM` | C64ROBOTS.ASM:2893 | Selects the next available item and renders its sprites and count. | Skips empty inventory categories. |
| `PRESELECT_ITEM` | C64ROBOTS.ASM:2950 | Auto-selects the first available item. | Priority is bomb, EMP, medkit, magnet. |
| `DISPLAY_TIMEBOMB` | C64ROBOTS.ASM:2986 | Displays bomb inventory sprites and count. | Uses sprites 3 and 4. |
| `DISPLAY_EMP` | C64ROBOTS.ASM:3010 | Displays EMP inventory sprites and count. | Uses sprites 3 and 4 in multicolor mode. |
| `DISPLAY_MEDKIT` | C64ROBOTS.ASM:3034 | Displays medkit inventory sprites and count. | Uses sprites 3 and 4 in multicolor mode. |
| `DISPLAY_MAGNET` | C64ROBOTS.ASM:3058 | Displays magnet inventory sprites and count. | Uses sprites 3 and 4 in multicolor mode. |
| `DISPLAY_BLANK_ITEM` | C64ROBOTS.ASM:3082 | Hides item sprites and clears their numeric field. | Disables sprites 3 and 4. |
| `CYCLE_WEAPON` | C64ROBOTS.ASM:3093 | Cycles no weapon, pistol, and plasma gun. | Refreshes the weapon HUD. |
| `DISPLAY_WEAPON` | C64ROBOTS.ASM:3107 | Selects and renders an available weapon. | Falls back to another weapon or blank state when ammo reaches zero. |
| `PRESELECT_WEAPON` | C64ROBOTS.ASM:3142 | Auto-selects pistol then plasma when available. | Calls `DISPLAY_BLANK_WEAPON` when no ammunition remains. |
| `DISPLAY_PLASMA_GUN` | C64ROBOTS.ASM:3166 | Displays plasma weapon sprites and ammunition. | Uses sprites 1 and 2. |
| `DISPLAY_PISTOL` | C64ROBOTS.ASM:3190 | Displays pistol weapon sprites and ammunition. | Uses sprites 1 and 2. |
| `DISPLAY_BLANK_WEAPON` | C64ROBOTS.ASM:3214 | Hides weapon sprites and clears ammunition digits. | Disables sprites 1 and 2. |
| `DISPLAY_KEYS` | C64ROBOTS.ASM:3226 | Renders the three key-card icons. | Uses bits 0 through 2 of `KEYS`. |
| `PRINT_INTRO_MESSAGE` | C64ROBOTS.ASM:3402 | Prints the initial gameplay message sequence. | Sets the message pointer and calls `PRINT_INFO`. |
| `PRINT_INFO` | C64ROBOTS.ASM:3414 | Prints a zero-terminated message in the information panel. | Byte 255 forces a line break; every message first scrolls the panel. |
| `SCROLL_INFO` | C64ROBOTS.ASM:3437 | Scrolls the three-row information panel upward. | Banks out ROM while copying screen RAM beneath the KERNAL region. |

### 3.7 Game completion, statistics, and audio

| Routine | Source | Purpose | Important state and calls |
| --- | --- | --- | --- |
| `GAME_OVER` | C64ROBOTS.ASM:3278 | Runs death or victory transition and returns to the intro menu. | Stops the game clock, allows pending AI/effects to finish, shows the end screen and statistics, and waits for input. |
| `ANIMATE_GAMEOVER` | C64ROBOTS.ASM:3353 | Copies the animated sprite color into game-over color cells. | Creates a flashing game-over frame. |
| `PLAY_GAME_OVER_MUSIC` | C64ROBOTS.ASM:3368 | Starts victory or defeat music. | Selects song 6 for win and 7 for loss. |
| `DISPLAY_WIN_LOSE` | C64ROBOTS.ASM:3381 | Writes the result message. | Uses `UNIT_TYPE` slot zero to distinguish loss from transporter-completed victory. |
| `DISPLAY_STATS` | C64ROBOTS.ASM:2709 | Displays level name, elapsed time, remaining robots, secrets, and difficulty. | Counts robot slots 1 through 27 and hidden slots 48 through 63. |
| `START_LEVEL_MUSIC` | C64ROBOTS.ASM:4350 | Starts the map-specific song. | Indexes `LEVEL_MUSIC`, calls $A000, and enables IRQ music playback. |
| `TOGGLE_MUSIC` | C64ROBOTS.ASM:4358 | Turns user music preference off or on. | Uses a blank song when disabling and prints status in the information panel. |
| `PLAY_SOUND` | C64ROBOTS.ASM:4385 | Dispatches a sound-effect stream to the music driver. | A contains effect number; passes stream address and channel 14 to $A006. |

### 3.8 Full-map overview

| Routine | Source | Purpose | Important state and calls |
| --- | --- | --- | --- |
| `DISPLAY_MAP` | C64ROBOTS.ASM:4435 | Enters the full-map overview mode. | Disables sprites, prepares a monochrome template, displays stats, and enters player blinking. |
| `MAP_RENDER` | C64ROBOTS.ASM:4466 | Converts the 128 by 64 walkability map into a compact one-bit overview. | Scans all 8192 map cells and sets bits for non-walkable tiles in RAM under KERNAL ROM. |
| `BLINK_PLAYER` | C64ROBOTS.ASM:4516 | Blinks the player marker on the map. | SNES A or F7 switches to robot markers; other input returns to the game. |
| `BLINK_ROBOTS` | C64ROBOTS.ASM:4551 | Blinks all active robot markers. | SNES A or F7 switches back to the player marker. |
| `BLINK_ROBOTS_ON` | C64ROBOTS.ASM:4580 | Sets four-pixel markers for robot slots 1 through 27. | Calls `TURN_DOT_ON` for each active unit. |
| `BLINK_ROBOTS_OFF` | C64ROBOTS.ASM:4601 | Clears robot markers. | Calls `TURN_DOT_OFF` for each active unit. |
| `TURN_DOT_ON` | C64ROBOTS.ASM:4622 | Sets a 2 by 2 map marker. | Banks out KERNAL ROM and writes four bits. |
| `TURN_DOT_OFF` | C64ROBOTS.ASM:4639 | Clears a 2 by 2 map marker. | Banks out KERNAL ROM and clears four bits. |
| `RETURN_TO_GAME` | C64ROBOTS.ASM:4656 | Restores gameplay screen, HUD, sprites, and input state. | Rebuilds the gameplay presentation from model state. |
| `BIT_PLOT_ON` | C64ROBOTS.ASM:4677 | Sets one overview bit. | Uses `BIT_FIND_XY` and `BIT_CHART_ON`. |
| `BIT_PLOT_OFF` | C64ROBOTS.ASM:4670 | Clears one overview bit. | Uses `BIT_FIND_XY` and `BIT_CHART_OFF`. |
| `BIT_FIND_XY` | C64ROBOTS.ASM:4685 | Maps 128 by 64 coordinates into the $FC00 bitplane. | Returns byte pointer in $FD-$FE and bit index in X. |
| `MAP_CLEAR` | C64ROBOTS.ASM:4731 | Clears $FC00-$FFFF. | Writes 1024 zero bytes while KERNAL ROM is banked out. |

### 3.9 Shared world and collision helpers

| Routine | Source | Purpose | Important state and calls |
| --- | --- | --- | --- |
| `BACKGROUND_TASKS` | BACKGROUND_TASKS.ASM:1 | Consumes the IRQ background tick and runs the unit scheduler. | Optionally redraws the window, clears `BGTIMER1`, then scans all 64 unit slots in ascending order. |
| `GENERATE_RANDOM_NUMBER` | BACKGROUND_TASKS.ASM:231 | Advances an 8-bit LFSR-like random state. | Uses polynomial xor value $1D and stores the result in `RANDOM`. |
| `PLOT_TILE_TO_MAP` | BACKGROUND_TASKS.ASM:2167 | Writes one tile to the 128-byte-wide map. | Address is $6000 plus Y times 128 plus X. |
| `GET_TILE_FROM_MAP` | BACKGROUND_TASKS.ASM:2188 | Reads one tile from the map. | Returns tile ID in `TILE` and leaves the map pointer in $FD-$FE. |
| `REQUEST_WALK_RIGHT` | BACKGROUND_TASKS.ASM:2297 | Attempts to move the current unit right. | Checks world edge, tile attribute selected by `MOVE_TYPE`, and occupancy. |
| `REQUEST_WALK_LEFT` | BACKGROUND_TASKS.ASM:2325 | Attempts to move the current unit left. | Checks world edge, tile attribute selected by `MOVE_TYPE`, and occupancy. |
| `REQUEST_WALK_DOWN` | BACKGROUND_TASKS.ASM:2353 | Attempts to move the current unit down. | Checks world edge, tile attribute selected by `MOVE_TYPE`, and occupancy. |
| `REQUEST_WALK_UP` | BACKGROUND_TASKS.ASM:2381 | Attempts to move the current unit up. | Checks world edge, tile attribute selected by `MOVE_TYPE`, and occupancy. |
| `CHECK_FOR_UNIT` | BACKGROUND_TASKS.ASM:2413 | Finds an active physical unit at `MAP_X`,`MAP_Y`. | Scans slots 0 through 27 and returns 255 when none is found. |
| `CHECK_FOR_HIDDEN_UNIT` | BACKGROUND_TASKS.ASM:2437 | Finds a hidden object whose rectangle contains the coordinate. | Scans slots 48 through 63; `UNIT_C` and `UNIT_D` hold width and height. |
| `INFLICT_DAMAGE` | BACKGROUND_TASKS.ASM:1415 | Subtracts `TEMP_A` from the health of `UNIT_FIND`. | Updates player HUD and flash state or converts a dead robot to type 8. |
| `ALTER_AI` | BACKGROUND_TASKS.ASM:1399 | Turns a patrol hoverbot into attack mode after being shot. | Changes type 2 or 3 into type 4. |
| `CREATE_PLAYER_EXPLOSION` | BACKGROUND_TASKS.ASM:1509 | Creates a small explosion at the player. | Allocates one of slots 28 through 31. |
| `DEACTIVATE_WEAPON` | BACKGROUND_TASKS.ASM:1283 | Frees a projectile slot. | Also clears `PLASMA_ACT` for plasma shots. |
| `ROBOT_ATTACK_RANGE` | BACKGROUND_TASKS.ASM:1910 | Tests whether a robot is on the player coordinate. | Sets `PROX_DETECT`; despite its name, both coordinate differences must be below 1. |
| `DOOR_CHECK_PROXIMITY` | BACKGROUND_TASKS.ASM:1942 | Tests whether the player is within a two-tile door rectangle. | Sets `PROX_DETECT` for door and elevator state machines. |

### 3.10 AI dispatch table

| Routine | Type | Behavior | Per-unit field use |
| --- | --- | --- | --- |
| `DUMMY_ROUTINE` | 0 and 1 | No operation; returns to the scheduler scan loop. | None. |
| `LEFT_RIGHT_DROID` | 2 | Hoverbot patrols horizontally and reverses on blockage. | `UNIT_A` direction; timer A pace; timer B animation. |
| `UP_DOWN_DROID` | 3 | Hoverbot patrols vertically and reverses on blockage. | `UNIT_A` direction; timer A pace; timer B animation. |
| `HOVER_ATTACK` | 4 | Hoverbot moves toward the player on both axes and shocks at contact. | Uses hover movement bit, damage 1, attack delay 30. |
| `WATER_DROID` | 5 | Electrocution animation and delayed death for a robot over water. | `UNIT_A` lifetime; tile cycles 140 through 142. |
| `TIME_BOMB` | 6 | Dispatches large explosion phase 1 or 2. | `UNIT_A` is phase; timer A is fuse and phase delay. |
| `TRANSPORTER_PAD` | 7 | Animates a transporter and detects player presence. | `UNIT_A` activation condition; B completion mode; C and D destination. |
| `DEAD_ROBOT` | 8 | Deletes the dead-robot unit when its long timer expires. | Sets type to zero. |
| `EVILBOT` | 9 | Animates and pursues the player, causing five damage on contact. | Timer B movement divider; timer A attack delay. |
| `AI_DOOR` | 10 | Dispatches six automatic-door states. | `UNIT_A` orientation; B state; C lock; D behavior metadata. |
| `SMALL_EXPLOSION` | 11 | Advances explosion tile frames and frees the slot. | Tile increments through 248 to 251. |
| `PISTOL_FIRE_UP` | 12 | Moves a projectile upward and handles range or impact. | `UNIT_A` range; B weapon subtype. |
| `PISTOL_FIRE_DOWN` | 13 | Moves a projectile downward and handles range or impact. | `UNIT_A` range; B weapon subtype. |
| `PISTOL_FIRE_LEFT` | 14 | Moves a projectile left and handles range or impact. | `UNIT_A` range; B weapon subtype. |
| `PISTOL_FIRE_RIGHT` | 15 | Moves a projectile right and handles range or impact. | `UNIT_A` range; B weapon subtype. |
| `TRASH_COMPACTOR` | 16 | Runs open, closing, closed, and opening states and kills trapped units. | `UNIT_A` state; map tiles form a two-by-two mechanism. |
| `UP_DOWN_ROLLERBOT` | 17 | Rollerbot patrols vertically and fires when aligned. | `UNIT_A` direction; timer B animation. |
| `LEFT_RIGHT_ROLLERBOT` | 18 | Rollerbot patrols horizontally and fires when aligned. | `UNIT_A` direction; timer B animation. |
| `ELEVATOR` | 19 | Runs six elevator-door states and invokes the floor panel. | `UNIT_B` door state; C floor number; D maximum floor. |
| `MAGNET` | 20 | Waits for contact, can be recovered by player, or scrambles a robot. | Timer B plus `UNIT_A` lifetime; sets collided robot to type 21. |
| `MAGNETIZED_ROBOT` | 21 | Moves a robot randomly until its scramble timer expires. | `UNIT_D` stores original type; timer B is remaining scramble time. |
| `WATER_RAFT_LR` | 22 | Moves a raft between horizontal endpoints and carries the player. | `UNIT_A` direction; B left endpoint; C right endpoint. |
| `DEMATERIALIZE` | 23 | Runs the C64-specific transporter visual and completes level or relocates player. | Timer B counts color changes; B mode; C and D target. |

### 3.11 AI and mechanism helper routines

| Routine | Source | Purpose | Important state and calls |
| --- | --- | --- | --- |
| `ROLLERBOT_FIRE_DETECT` | BACKGROUND_TASKS.ASM:363 | Checks row or column alignment and chooses a shot direction. | Uses robot and player coordinates, then allocates projectile slots. |
| `ROLLERBOT_AFTER_FIRE` | BACKGROUND_TASKS.ASM:479 | Initializes an enemy pistol projectile. | Copies saved robot coordinates, range, subtype, tile, and sound. |
| `ROLLERBOT_ANIMATE` | BACKGROUND_TASKS.ASM:494 | Toggles rollerbot tiles 164 and 165. | Uses timer B as animation divider. |
| `HOVERBOT_ANIMATE` | BACKGROUND_TASKS.ASM:2274 | Toggles hoverbot tiles 98 and 99. | Uses timer B as animation divider. |
| `BIG_EXP_PHASE1` | BACKGROUND_TASKS.ASM:619 | Claims the global large-explosion lock, stores ray tiles, damages units, and draws blast tiles. | Uses 16-byte `EXP_BUFFER`, `BIG_EXP_ACT`, and `SCREEN_SHAKE`. |
| `BEX1_NORTH` | BACKGROUND_TASKS.ASM:658 | Processes two blast cells north. | Stops a ray at a nontransparent tile. |
| `BEX1_SOUTH` | BACKGROUND_TASKS.ASM:678 | Processes two blast cells south. | Stops a ray at a nontransparent tile. |
| `BEX1_EAST` | BACKGROUND_TASKS.ASM:698 | Processes two blast cells east. | Stops a ray at a nontransparent tile. |
| `BEX1_WEST` | BACKGROUND_TASKS.ASM:718 | Processes two blast cells west. | Stops a ray at a nontransparent tile. |
| `BEX1_NE` | BACKGROUND_TASKS.ASM:738 | Processes two blast cells northeast. | Stops a ray at a nontransparent tile. |
| `BEX1_NW` | BACKGROUND_TASKS.ASM:760 | Processes two blast cells northwest. | Stops a ray at a nontransparent tile. |
| `BEX1_SE` | BACKGROUND_TASKS.ASM:782 | Processes two blast cells southeast. | Stops a ray at a nontransparent tile. |
| `BEX1_SW` | BACKGROUND_TASKS.ASM:804 | Processes two blast cells southwest. | Stops a ray at a nontransparent tile. |
| `BEX_PART1` | BACKGROUND_TASKS.ASM:826 | Loads the current explosion center into map coordinates. | Uses the current unit slot. |
| `BEX_PART2` | BACKGROUND_TASKS.ASM:834 | Reads a ray tile and tests the projectile-visibility bit. | Returns comparison flags. |
| `BEX_PART3` | BACKGROUND_TASKS.ASM:842 | Writes explosion tile 246 and damages an occupying unit. | Calls `CHECK_FOR_UNIT` and `INFLICT_DAMAGE`. |
| `BIG_EXP_PHASE2` | BACKGROUND_TASKS.ASM:855 | Restores or destroys all stored ray tiles and frees the explosion unit. | Clears blast, shake, and plasma/bomb serialization state. |
| `RESTORE_TILE` | BACKGROUND_TASKS.ASM:969 | Restores a blast cell or applies its destruction path. | Explosive canister tile 131 spawns a chained type-6 explosion. |
| `RAFT_DELETE` | BACKGROUND_TASKS.ASM:177 | Restores water beneath a moving raft. | Writes tile 204. |
| `RAFT_PLOT` | BACKGROUND_TASKS.ASM:187 | Writes the raft tile at its new coordinate. | Writes tile 242. |
| `DRAW_TRASH_COMPACTOR` | BACKGROUND_TASKS.ASM:1174 | Writes the compactor two-by-two tile pattern. | Uses four temporary tile variables. |
| `DRAW_VERTICAL_DOOR` | BACKGROUND_TASKS.ASM:1861 | Writes a three-tile vertical door. | Uses `DOORPIECE1` through `DOORPIECE3`. |
| `DRAW_HORIZONTAL_DOOR` | BACKGROUND_TASKS.ASM:1890 | Writes a three-tile horizontal door. | Uses `DOORPIECE1` through `DOORPIECE3`. |
| `ELEVATOR_PANEL` | BACKGROUND_TASKS.ASM:2139 | Detects the player inside a closed elevator and opens the selector UI. | Prints panel messages and calls `ELEVATOR_SELECT`. |
| `ELEVATOR_SELECT` | C64ROBOTS.ASM:4003 | Runs the C64-specific floor-selection interface. | Moves the player among elevator units without changing maps. |
| `ELEVATOR_INVERT` | C64ROBOTS.ASM:4094 | Positions sprite 0 over the selected floor number. | Uses `EL_PANEL_SPRITE` X positions. |
| `ELEVATOR_INC` | C64ROBOTS.ASM:4113 | Moves selector to the next available floor. | Calls `ELEVATOR_FIND_XY`. |
| `ELEVATOR_DEC` | C64ROBOTS.ASM:4122 | Moves selector to the prior floor. | Calls `ELEVATOR_FIND_XY`. |
| `ELEVATOR_FIND_XY` | C64ROBOTS.ASM:4132 | Finds the elevator unit for a floor and relocates the player. | Scans slots 32 through 47 for type 19. |

### 3.12 Important sequence interpretations

#### Player movement

```text
+--------------+     +--------------+     +--------------+     +--------------+
| Input path   |     | Walk request |     | Map access   |     | Unit scan    |
+--------------+     +--------------+     +--------------+     +--------------+
       |                    |                    |                    |
       | set unit and mode  |                    |                    |
       |------------------->|                    |                    |
       |                    | target coordinate  |                    |
       |                    |------------------->|                    |
       |                    | tile attributes    |                    |
       |                    |<-------------------|                    |
       |                    | collision test     |                    |
       |                    |---------------------------------------->|
       |                    | unit found or none |                    |
       |                    |<----------------------------------------|
       |                    | update location    |                    |
       | move result        |                    |                    |
       |<-------------------|                    |                    |
       | animate and redraw |                    |                    |
```

A successful move changes only the unit coordinate immediately. Player animation, viewport recentering, and redraw requests happen afterward in `AFTER_MOVE` or `AFTER_MOVE_SNES`. AI movement usually calls `CHECK_FOR_WINDOW_REDRAW` instead.

#### Search and hidden-item acquisition

```text
+--------------+     +--------------+     +--------------+     +--------------+
| Player       |     | Cursor flow  |     | Map and item |     | Inventory UI |
+--------------+     +--------------+     +--------------+     +--------------+
       |                    |                    |                    |
       | start search       |                    |                    |
       |------------------->|                    |                    |
       | choose direction   |                    |                    |
       |                    | target coordinate  |                    |
       |                    |------------------->|                    |
       |                    | searchable test    |                    |
       |                    | hidden unit scan   |                    |
       |                    |<-------------------|                    |
       |                    | remove found item  |                    |
       |                    | update inventory   |                    |
       |                    |---------------------------------------->|
       | result message     |                    |                    |
       |<-------------------|                    |                    |
```

The progress animation repeatedly calls `BACKGROUND_TASKS`, so enemies can continue moving and attacking. The selected item is removed by clearing its `UNIT_TYPE`. Keys are bit flags; other item quantities come from the hidden unit field `UNIT_A`.

#### Projectile lifecycle

```text
+--------------+     +--------------+     +--------------+     +--------------+
| Fire input   |     | Fire setup   |     | Unit pool    |     | Projectile AI|
+--------------+     +--------------+     +--------------+     +--------------+
       |                    |                    |                    |
       | direction weapon   |                    |                    |
       |------------------->|                    |                    |
       |                    | find slot 28 to 31 |                    |
       |                    |------------------->|                    |
       |                    | create type range  |                    |
       |                    | ammo and position  |                    |
       |                    |------------------->|                    |
       |                    |                    | later tick         |
       |                    |                    |------------------->|
       |                    |                    |                    | move one tile
       |                    |                    |                    | test impact
       |                    |                    |                    | damage or blast
       |                    |                    | updated state      |
       |                    |                    |<-------------------|
```

The projectile does not move at fire time. It is inserted at the shooter coordinate and begins moving when its AI slot is visited. This ordering matters when a target is adjacent and when multiple transient units compete for the four-slot pool.

#### Large explosion lifecycle

```text
+--------------+     +--------------+     +--------------+     +--------------+
| Bomb AI      |     | Blast phase  |     | Map tiles    |     | Unit damage  |
+--------------+     +--------------+     +--------------+     +--------------+
       |                    |                    |                    |
       | timer reaches zero |                    |                    |
       |------------------->|                    |                    |
       |                    | save 16 ray tiles  |                    |
       |                    |------------------->|                    |
       |                    | write blast tiles  |                    |
       |                    | test each position |                    |
       |                    |---------------------------------------->|
       |                    | wait phase timer   |                    |
       |                    | restore or destroy |                    |
       |                    |------------------->|                    |
       |                    | clear global flags |                    |
       |<-------------------|                    |                    |
```

The center tile is represented by the explosion unit itself; the 16-byte buffer covers only the two cells in each of eight directions. Ray propagation tests tile attribute bit 4 before saving and replacing a tile.

## 4 Interrupt handling

| Routine | Source | Purpose | Important state and calls |
| --- | --- | --- | --- |
| `RUNIRQ` | C64ROBOTS.ASM:284 | Installed IRQ pre-handler. | Services music, game clock, animated tile data, tick latch, delay timers, flashes, shake, keyboard debounce, and sprite-color animation, then jumps to $EA31. |
| `UPDATE_GAME_CLOCK` | C64ROBOTS.ASM:381 | Software elapsed-time clock. | When active, converts 60 cycles to seconds, then minutes and hours. |
| `ANIMATE_WATER` | C64ROBOTS.ASM:3855 | Low-rate mutation of tile graphics and colors. | Animates water, compactor colors, HVAC, cinema text, and server lights; raises `REDRAW_WINDOW`. |

### 4.1 IRQ sequence

```text
+--------------+     +--------------+     +--------------+     +--------------+
| C64 IRQ      |     | Run IRQ      |     | Shared flags |     | Kernal IRQ   |
+--------------+     +--------------+     +--------------+     +--------------+
       |                    |                    |                    |
       | vector call        |                    |                    |
       |------------------->|                    |                    |
       |                    | play music tick    |                    |
       |                    | update clock       |                    |
       |                    | animate tile data  |                    |
       |                    | set background tick|                    |
       |                    |------------------->|                    |
       |                    | decrement timers   |                    |
       |                    | visual effects     |                    |
       |                    | chain              |                    |
       |                    |---------------------------------------->|
       |                    |                    |                    | normal service
```

`SETUP_INTERRUPT` replaces the indirect KERNAL IRQ vector at $0314-$0315. `RUNIRQ` is a pre-handler and ends with `JMP $EA31`, allowing the normal KERNAL IRQ service to continue. It does not save registers itself because the KERNAL IRQ entry has already established the expected context before invoking the RAM vector.

The IRQ performs the following ordered work:

1. Calls the music playback entry at $A003 when `MUSIC_STATE` is nonzero.
2. Advances the software elapsed-time clock when `CLOCK_ACTIVE` is one.
3. Mutates animated tile graphics through `ANIMATE_WATER` at its own slower divider.
4. Sets `BGTIMER1` to one for foreground background-task processing.
5. Decrements `BGTIMER2` and `KEYTIMER` when nonzero.
6. Applies border and background flash countdown tables.
7. Applies horizontal screen shake by changing the low scroll bits in $D016.
8. Reenables KERNAL keyboard scanning after the debounce delay.
9. Cycles sprite 0 color through an eight-entry table every seven ticks.
10. Chains to the normal KERNAL IRQ handler.

### 4.2 Timing semantics that matter to a port

| Behavior | C64 implementation | GameOS implication |
| --- | --- | --- |
| Simulation tick handoff | `BGTIMER1` is overwritten with one every IRQ. | A slow foreground loses intermediate simulation ticks. Use a latch for exact behavior or a counter for fixed-step behavior. |
| Delay timers | `BGTIMER2` and `KEYTIMER` decrement in the IRQ. | These are real elapsed video ticks even while foreground code is modal. |
| Unit timers | Timer A decrements only during a consumed background-task pass. | Unit AI time is simulation time, not necessarily wall time. |
| Clock rate | The clock assumes 60 IRQ cycles per second; a comment notes 50 for PAL. | Use the GameOS timer frequency or accumulate real microseconds. |
| Animation data | Tile definitions are mutated in-place from the IRQ. | Either protect shared render resources or move animation updates to the main simulation event. |
| Shared variables | IRQ and foreground access several bytes without locks. | Byte stores are atomic on 6502; a wider GameOS representation may need event ownership or synchronization. |

The source comment saying the IRQ runs every 60 seconds is a typo; the code is clearly written for a 60 Hz NTSC jiffy cadence, with a PAL alternative mentioned in the cycle comparison.

## 5 Main loop breakdown

```text
+--------------------------+
| Main game loop           |
+--------------------------+
            |
            v
+--------------------------+
| Run background tasks     |
+--------------------------+
            |
            v
+--------------------------+
| Test player unit type    |
+--------------------------+
       | alive       | dead
       v             v
+-------------+   +-------------+
| Read input  |   | Game over   |
+-------------+   +-------------+
       |
       v
+--------------------------+
| Dispatch movement action |
| fire pause map or music  |
+--------------------------+
       |
       v
+--------------------------+
| Update timers display    |
| and redraw requests      |
+--------------------------+
       |
       +------------------------->
                    loop
```

### 5.1 Common prologue

Every iteration first calls `BACKGROUND_TASKS`. It then checks player slot zero. Type 1 means normal play. Type 0 means the player is dead. Type 2 is used by transporter completion to represent a win and also enters `GAME_OVER`, which selects the appropriate end state.

### 5.2 Keyboard and custom-key path

The keyboard path calls `KEY_REPEAT`, invokes the ROM keyboard helper at $F142, and restarts the loop when no key is available. Cursor keys and configurable movement keys set `PLAYER_DIRECTION`, select player slot zero, set walk mode, and call one of the four request routines. All movement exits through `AFTER_MOVE`.

| Action | Dispatch |
| --- | --- |
| Movement | `REQUEST_WALK_UP`, `REQUEST_WALK_DOWN`, `REQUEST_WALK_LEFT`, `REQUEST_WALK_RIGHT` then `AFTER_MOVE`. |
| Cycle weapon | `CYCLE_WEAPON`, clear key buffer. |
| Cycle item | `CYCLE_ITEM`, clear key buffer. |
| Move object | `MOVE_OBJECT`, clear key buffer. |
| Search | `SEARCH_OBJECT`, clear key buffer. |
| Use item | `USE_ITEM`, clear key buffer. |
| Fire | One of four direction routines, then a 20-tick key delay. |
| Pause | `PAUSE_GAME`. |
| Cheat | `CHEATER`. |
| Music | `TOGGLE_MUSIC`, clear key buffer. |
| Map | `DISPLAY_MAP`. |

### 5.3 SNES path

The SNES path reads the serial controller every loop. Directional input uses `NEW_*` edge flags and `KEYTIMER` for repeat pacing. The first movement repeat waits 15 ticks; later repeats wait 6 ticks. Action buttons are edge-triggered: Y fires left, A fires right, X fires up, B fires down, shoulders search or move objects, select modifies shoulders into inventory cycling, and start uses the selected item. Keyboard pause, music, and map keys remain active.

### 5.4 Movement finalization

When `MOVE_RESULT` is one, the player tile toggles, the viewport origin is recalculated, the layered sprite pointers are updated, and a deferred map redraw is requested. A failed move still updates repeat timing but does not redraw or animate.

### 5.5 Game-over transition

When player type is no longer one, `GAME_OVER` stops the elapsed clock. On death it selects the dead-player sprite and allows a delay while background effects continue. It then animates a game-over message, waits for input, builds the final statistics screen, starts win or lose music, and returns to the intro menu.

## 6 Suggested GameOS decomposition

| GameOS module | Source responsibilities to absorb |
| --- | --- |
| game_session | Startup state, level selection, difficulty application, main-loop state, win and loss transitions. |
| world_map | 128 by 64 map storage, tile attributes, destruction paths, coordinate conversion, and map mutation. |
| entity_pool | 64-slot storage, slot classes, allocation of transient slots, typed interpretation of A through D fields. |
| simulation_scheduler | IRQ tick consumption, deterministic unit scan, per-unit timers, and AI dispatch. |
| movement_collision | Walk and hover tests, world bounds, physical-unit collision, hidden-object rectangle queries. |
| combat | Weapon selection, projectile creation, projectile AI, damage, small and large explosions, chained canisters. |
| inventory_actions | Search, item acquisition, bomb, EMP, medkit, magnet, and movable-object logic. |
| world_mechanisms | Doors, elevators, transporters, trash compactors, rafts, and mechanism state machines. |
| viewport_renderer | 11 by 7 tile extraction, overlay ordering, cursor, player presentation, and redraw invalidation. |
| ui_scene | Intro menu, HUD, information panel, custom controls, end screen, and statistics. |
| map_scene | Full-map overview and player or robot markers. |
| input_actions | Keyboard and controller adapters exposing action levels and edges. |
| audio_service | Music selection, periodic playback or streaming, and effect dispatch. |
| resource_service | Level, tile, font, sprite, screen-template, and audio resource loading. |

### 6.1 Recommended preservation order

1. Preserve the map dimensions, tile IDs, tile-attribute meanings, unit type IDs, and slot order exactly.
2. Port the entity arrays and scheduler before changing them into richer objects. This provides a behavioral baseline.
3. Replace C64 input, rendering, audio, and loading with GameOS service adapters while leaving simulation data unchanged.
4. Add deterministic trace logging for every background tick: slot, old type, new type, old position, new position, timer changes, and map writes.
5. Compare traces against a C64 run for movement, shooting, explosions, doors, transporters, elevators, search, and game-over sequences.
6. Only after parity, convert overloaded fields into typed per-AI state structures and replace the four-slot transient pool if desired.

### 6.2 High-risk porting details

| Risk | Why it matters |
| --- | --- |
| One-bit tick latch | Changing it to a perfect fixed-step counter can make AI faster during modal or expensive foreground work. |
| Deterministic slot order | Earlier units can claim transient slots, change occupancy, or alter map tiles before later units execute. |
| Global scratch state | `UNIT`, `MAP_X`, `MAP_Y`, `UNIT_FIND`, `TEMP_A`, and pointer pairs are implicit parameters across many calls. |
| Overloaded unit fields | The meaning of A through D changes by type and sometimes changes again when type changes. |
| Four transient slots | Projectile and effect scarcity is observable gameplay behavior. |
| Self-modifying dispatch | A direct translation to normal calls must preserve tail-dispatch behavior and current-unit state. |
| Map and actor duality | Some objects exist as map tiles, some as units, and some as both; movement and destruction must update both sides. |
| Presentation mutations in IRQ | Animated tile definitions are shared resources modified asynchronously. |
| C64 screen assumptions | The viewport, HUD, cursor, and sprites depend on fixed addresses and exact 40-column geometry. |
| Asset-derived initialization | Without the level and tile-building tools, initial `UNIT_TILE` and certain per-type field conventions should be verified empirically. |

## 7 Source-level observations to verify during the port

| Observation | Recommended validation |
| --- | --- |
| `UNIT_TILE` is documented as 32 bytes but is indexed throughout the 64-slot model. | Treat it as 64 bytes and verify original map or initialization tooling. |
| Player full health is treated as 12 although the array comment says 0 to 11. | Use 12 as full health and test medkit and HUD behavior. |
| The software clock is hard-coded for 60 Hz. | Run PAL and NTSC comparisons or use a real-time accumulator. |
| `ROBOT_ATTACK_RANGE` effectively requires exact coordinate equality. | Confirm whether contact-only attack is intended. |
| Some code paths contain unreachable instructions or redundant `RTS` operations. | Do not preserve unreachable code unless binary equivalence is required. |
| Several comments describe old or approximate behavior. | Prefer executed code and original-game traces over comments when they disagree. |
| The source loads external resources with fixed C64 addresses. | Capture binary formats and metadata in GameOS resource definitions before redesigning them. |

## Appendix A External platform dependencies

| Address | Role in source |
| --- | --- |
| $0001 | 6510 memory configuration and ROM banking. |
| $0314-$0315 | KERNAL IRQ vector. |
| $DD00-$DD03 | CIA 2 VIC bank and SNES user-port interface. |
| $D000-$D02E | VIC-II sprite and display registers. |
| $D800-$DBE7 | Color RAM. |
| $D418 | SID volume. |
| $EA31 | Continuation of normal KERNAL IRQ processing. |
| $F142 | C64 ROM keyboard scanning helper used by the game. |
| $FFBA | KERNAL SETLFS. |
| $FFBD | KERNAL SETNAM. |
| $FFC3 | KERNAL CLOSE. |
| $FFD2 | KERNAL CHROUT. |
| $FFD5 | KERNAL LOAD. |
| $FFE4 | KERNAL GETIN. |
| $A000 | Loaded music start or song-select entry. |
| $A003 | Loaded music play entry called from IRQ. |
| $A006 | Loaded sound-effect entry. |

## Appendix B Main source files

- `C64ROBOTS.ASM`: machine setup, loaders, IRQ, input, player actions, rendering, UI, audio adapters, menu, full-map view, and static data.
- `BACKGROUND_TASKS.ASM`: background scheduler, AI dispatch and state machines, map access, movement, collision, combat resolution, doors, elevators, transporters, and hidden-object queries.
