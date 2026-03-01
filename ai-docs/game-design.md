# PathForce — Tile-Placement Board Game

## 1. Overview

**PathForce** is a turn-based, pass-and-play board game for 2–4 players, implemented as a single HTML file. Players take turns placing tiles on a shared grid, forcing all players (including themselves) to follow paths. The goal is to push opponents off the board, into dead zones, or reach an opponent's starting corner.

---

## 2. Board

| Property | 7×7 Board | 13×13 Board |
|---|---|---|
| Grid size | 7 × 7 cells | 13 × 13 cells |
| Jump tiles per player | 3 | 4 |

- Each cell is either **empty**, contains a **tile**, is a **start position (P)**, or is a **dead zone (X)**.
- Dead zones are marked with an **X**. Landing on or passing through a dead zone eliminates that player.
- **Dead zones are pre-placed on the board at game start** in the interior (see default layouts below).
- The dead zone layout is **customizable** in game settings; the layouts below are the defaults.

### 2.1 Start Positions

Start position size depends on the board size:

| Board | Start Position Size | First-Turn Tile Placement Choices |
|---|---|---|
| 7×7 | **1 cell** (single corner cell) | 2 adjacent cells (the two edges facing inward) |
| 13×13 | **2×2 block** (four corner cells) | 4 adjacent cells (along the two inward-facing edges) |

On the first turn, the player places a tile on any empty cell adjacent to their start position, then **chooses which entrance** on that tile to enter from.

#### 7×7 Corner Assignments (single cell)

| Corner | Position (row, col) | Player |
|---|---|---|
| Top-Left | (0, 0) | Player 1 (Red) |
| Top-Right | (0, 6) | Player 2 (Blue) |
| Bottom-Left | (6, 0) | Player 3 (Green) |
| Bottom-Right | (6, 6) | Player 4 (Yellow) |

First-turn placement choices (7×7):
- **Top-Left** player: (0,1) or (1,0) — 2 cells
- **Top-Right** player: (0,5) or (1,6) — 2 cells
- **Bottom-Left** player: (5,0) or (6,1) — 2 cells
- **Bottom-Right** player: (5,6) or (6,5) — 2 cells

#### 13×13 Corner Assignments (2×2 block)

| Corner | 2×2 Block (rows, cols) | Player |
|---|---|---|
| Top-Left | rows 0–1, cols 0–1 | Player 1 (Red) |
| Top-Right | rows 0–1, cols 11–12 | Player 2 (Blue) |
| Bottom-Left | rows 11–12, cols 0–1 | Player 3 (Green) |
| Bottom-Right | rows 11–12, cols 11–12 | Player 4 (Yellow) |

First-turn placement choices (13×13):
- **Top-Left** player: (0,2), (1,2), (2,0), (2,1) — 4 cells
- **Top-Right** player: (0,10), (1,10), (2,11), (2,12) — 4 cells
- **Bottom-Left** player: (10,0), (10,1), (11,2), (12,2) — 4 cells
- **Bottom-Right** player: (10,11), (10,12), (11,10), (12,10) — 4 cells

### 2.2 13×13 Board Layout (2-Player, from hand-drawn diagram)

Players at Top-Left and Bottom-Right. Unused corners (Top-Right, Bottom-Left) are dead zones. Interior dead zones are pre-placed.

**Legend:** `PP` = 2×2 start block, `XX` = 2×2 dead zone (unused corner), `X` = single-cell dead zone, `.` = empty cell.

```
Row:  0  1  2  3  4  5  6  7  8  9 10 11 12
  0: [P  P] .  .  .  .  .  .  .  .  . [X  X]
  1: [P  P] .  .  .  .  .  .  .  .  . [X  X]
  2:  .  .  .  .  .  .  .  .  .  .  .  .  .
  3:  .  .  .  .  .  X  .  .  .  .  .  .  .
  4:  .  .  .  X  .  .  .  X  .  .  .  .  .
  5:  .  .  .  .  X  .  X  .  .  .  .  .  .
  6:  .  .  X  .  .  X  .  .  X  .  .  .  .
  7:  .  .  .  .  X  .  X  .  .  .  .  .  .
  8:  .  .  .  X  .  .  .  X  .  .  .  .  .
  9:  .  .  .  .  .  X  .  .  .  .  .  .  .
 10:  .  .  .  .  .  .  .  .  .  .  .  .  .
 11: [X  X] .  .  .  .  .  .  .  .  . [P  P]
 12: [X  X] .  .  .  .  .  .  .  .  . [P  P]
```

Interior dead zone coordinates (confirmed):
```
(3,5),
(4,3), (4,7),
(5,4), (5,6),
(6,2), (6,5), (6,8),
(7,4), (7,6),
(8,3), (8,7),
(9,5)
```
The pattern forms a symmetric diamond shape centered on (6,5).

> **Note:** This is the **default** layout. The dead zone configuration should be **customizable** in the game settings.

### 2.3 7×7 Board Layout (4-Player)

*(From the hand-drawn diagram on page 5 of the PDF.)*

Start positions are single cells at each corner.

```
Row:  0  1  2  3  4  5  6
  0:  P  .  .  .  .  .  P
  1:  .  .  .  .  .  .  .
  2:  .  .  X  .  X  .  .
  3:  .  .  .  X  .  .  .
  4:  .  .  X  .  X  .  .
  5:  .  .  .  .  .  .  .
  6:  P  .  .  .  .  .  P
```

Dead zone coordinates: (2,2), (2,4), (3,3), (4,2), (4,4)

These 5 cells form a diamond shape centered on (3,3).

These 5 dead zones form the default layout for the 7×7 board. Dead zone configuration is **customizable** in game settings.

### 2.4 13×13 Board Layout (4-Player)

Same interior dead zone pattern as the 2-player 13×13 layout, but all four corners are player start positions (no corners become dead zones).

```
Row:  0  1  2  3  4  5  6  7  8  9 10 11 12
  0: [P  P] .  .  .  .  .  .  .  .  . [P  P]
  1: [P  P] .  .  .  .  .  .  .  .  . [P  P]
  2:  .  .  .  .  .  .  .  .  .  .  .  .  .
  3:  .  .  .  .  .  X  .  .  .  .  .  .  .
  4:  .  .  .  X  .  .  .  X  .  .  .  .  .
  5:  .  .  .  .  X  .  X  .  .  .  .  .  .
  6:  .  .  X  .  .  X  .  .  X  .  .  .  .
  7:  .  .  .  .  X  .  X  .  .  .  .  .  .
  8:  .  .  .  X  .  .  .  X  .  .  .  .  .
  9:  .  .  .  .  .  X  .  .  .  .  .  .  .
 10:  .  .  .  .  .  .  .  .  .  .  .  .  .
 11: [P  P] .  .  .  .  .  .  .  .  . [P  P]
 12: [P  P] .  .  .  .  .  .  .  .  . [P  P]
```

### 2.5 Two-Player Setup

When only 2 players are playing:
- Players start at **diagonal corners**: Top-Left and Bottom-Right.
- The two **unused corners** (Top-Right and Bottom-Left) become **dead zones**:
  - On the **7×7** board: the unused corner is a **single dead zone cell**.
  - On the **13×13** board: the unused corner is a **2×2 dead zone block**.
- All interior dead zones from the standard layout remain.

### 2.6 Three-Player Setup

Three players occupy three corners. The unused corner becomes a **dead zone** (single cell on 7×7, 2×2 block on 13×13). All interior dead zones remain.

### 2.7 Start Position Rules

- **7×7**: Start positions are **single corner cells**. You cannot place a tile on a start cell. The player has **2 adjacent cells** for first tile placement.
- **13×13**: Start positions are **2×2 corner blocks**. You cannot place a tile on any cell within the block. The player has **4 adjacent cells** for first tile placement.
- A player's token begins on their start position and moves onto the board when they place their first tile adjacent to it.
- On the first turn, the player chooses which adjacent cell to place the tile on, AND which entrance on the tile to enter from their start position.
- If an opponent's token reaches your start position via chain movement, you are eliminated (they win against you).

---

## 3. Tiles

Each tile occupies exactly **one cell** on the board. Every tile has **8 entrances/exits**, two on each edge (North, East, South, West), positioned at the left and right side of each edge. We label them:

```
    N-L   N-R
     |     |
W-U--+-----+--E-U
     |     |
     | TILE|
     |     |
W-D--+-----+--E-D
     |     |
    S-L   S-R
```

Entrance labeling (clockwise from top-left):
- **0**: North-Left
- **1**: North-Right
- **2**: East-Upper
- **3**: East-Lower
- **4**: South-Right
- **5**: South-Left
- **6**: West-Lower
- **7**: West-Upper

Each tile defines **at least 4 internal paths** connecting pairs of entrances. Every entrance is connected to exactly one other entrance.

### 3.1 Tile Types

There are **6 tile types**. Each defines a fixed set of 4 path-pairs (8 entrances → 4 paths):

#### 1. Straightaway
Paths go straight across the tile.
```
0↔5, 1↔4, 2↔7, 3↔6
```
(North-Left ↔ South-Left, North-Right ↔ South-Right, East-Upper ↔ West-Upper, East-Lower ↔ West-Lower)

#### 2. Centrifugal
Paths curve outward toward the edges.
```
0↔7, 1↔2, 3↔4, 5↔6
```
(North-Left ↔ West-Upper, North-Right ↔ East-Upper, East-Lower ↔ South-Right, South-Left ↔ West-Lower)

#### 3. U-Turn
Paths make U-turns, connecting adjacent entrances on the same edge.
```
0↔1, 2↔3, 4↔5, 6↔7
```
(North-Left ↔ North-Right, East-Upper ↔ East-Lower, South-Right ↔ South-Left, West-Lower ↔ West-Upper)

#### 4. Diagonal Straightaway
Paths cross diagonally.
```
0↔2, 1↔7, 3↔5, 4↔6
```
(North-Left ↔ East-Upper, North-Right ↔ West-Upper, East-Lower ↔ South-Left, South-Right ↔ West-Lower)

#### 5. Weave
Paths weave/cross through the center.
```
0↔4, 1↔5, 2↔6, 3↔7
```
(North-Left ↔ South-Right, North-Right ↔ South-Left, East-Upper ↔ West-Lower, East-Lower ↔ West-Upper)

#### 6. Jump Tile
Same paths as the Straightaway, but with a **jump pad** effect:
```
0↔5, 1↔4, 2↔7, 3↔6
```
When a player exits a jump tile, they **skip over** the immediately next cell and land on the cell after it. (See Section 5.3 for details.)

**Usage limit:** Each player may place at most **3 jump tiles** (7×7 board) or **4 jump tiles** (13×13 board) during the entire game.

### 3.2 Tile Rotation

Each tile can be placed in **4 orientations** (0°, 90°, 180°, 270°). Rotation remaps the entrance indices. The player chooses the rotation when placing a tile.

Note: Most of the current 6 tile types are rotationally symmetric (Straightaway, Weave, U-Turn, etc.), so rotation may not change their effective path mapping. However, rotation support is built in for future asymmetric tile designs.

---

## 4. Turn Structure

### 4.1 First Turn

1. The active player selects a tile type (and rotation).
2. The tile is placed on an **empty cell adjacent** to the player's start corner.
3. The player chooses which entrance on the placed tile connects to their start position.
4. The player's token moves from the start corner onto that tile, following the path to the connected exit entrance.
5. Movement resolution continues (see Section 5).

### 4.2 Subsequent Turns

1. The active player selects a tile type (and rotation).
2. The tile is placed on the **single empty cell** the active player is currently facing (the exit direction from their current tile). There is only ever one valid placement cell — the empty cell ahead. (If the player were facing a non-empty cell, they would have already moved through it via chain movement.)
3. **Both players** (the active player and any opponent whose exit entrance also points into the newly placed tile) are **immediately forced to move simultaneously** along the paths defined by the new tile.
4. Movement resolution continues (see Section 5). Both players move tile-by-tile in parallel. If one player reaches a win/loss condition before the other, that resolves first. If both reach a win/loss condition on the same step, it is a draw.

---

## 5. Movement Rules

### 5.1 Basic Movement

When a player enters a tile through an entrance, they follow the internal path to the connected exit entrance. The exit entrance leads to the adjacent cell in the corresponding direction.

### 5.2 Chain Movement

If the adjacent cell already contains a tile, the player enters it immediately (same turn) and follows its path. This continues until one of these termination conditions:
- The player reaches an **empty cell** → they stop, facing that empty cell from the last tile's exit entrance.
- The player reaches a **dead zone (X)** → they are **eliminated**.
- The player goes **off the board** → they are **eliminated**.
- The player reaches an **opponent's start position** → they **win** (that opponent is eliminated).

A player always ends their movement facing an empty cell (or is eliminated). This is why there is always exactly one valid placement cell on subsequent turns.

### 5.3 Simultaneous Movement

When a tile is placed, **all affected players move simultaneously**, tile-by-tile in parallel:
- The active player enters the newly placed tile.
- Any other player whose current exit entrance also points into the newly placed tile is forced to enter it as well.
- Both players resolve one tile of movement at a time, in lockstep.
- If one player reaches a win/loss condition **before** the other (i.e., on an earlier tile in the chain), that result resolves first.
- If both players reach a win/loss condition on the **same step**, the result is a draw (both eliminated).

### 5.4 Jump Tile Movement

When a player exits a jump tile:
1. The player **skips** the immediately adjacent cell in the exit direction.
2. The player **lands** on the cell after the skipped cell.
3. If the landing cell is **empty**, the player stops there. They retain the same entrance orientation they had when exiting the jump tile.
4. If the landing cell has a **tile**, chain movement continues from the corresponding entrance.
5. If the skipped cell or landing cell is **off the board** or a **dead zone**, the player is **eliminated**.
6. If the player **jumps off the board** (landing cell is beyond the grid edge), they are **eliminated**.

### 5.5 Collision & Crossing

- **Crossing:** Two players may pass through the same cell during movement resolution without triggering a draw, as long as they end on different entrances.
- **Draw:** A draw occurs only when two players end up on the **exact same entrance** of the same cell (same row, col, AND entrance index). Both players are eliminated. If they are the last two, the game is a draw.

---

## 6. Win / Loss Conditions

| Condition | Result |
|---|---|
| Player moves off the board | Player is **eliminated** |
| Player moves into a dead zone (X) | Player is **eliminated** |
| Player reaches an opponent's start position | Player **wins** (opponent eliminated) |
| Two players land on the same entrance of the same cell | **Draw** between those two players (players may cross through the same cell without a draw) |
| Last player standing | That player **wins** |

---

## 7. UI / UX Design

### 7.1 Layout

- **Board** in the center of the screen.
- **Tile selector panel** on the side, showing all 6 tile types. The active player picks one, then chooses rotation.
- **Player info bar** at the top or bottom showing: current player turn, player colors, remaining jump tiles, elimination status.
- **Board size selector** on the game setup screen (7×7 or 13×13).
- **Player count selector** (2, 3, or 4 players).

### 7.2 Interaction Flow

1. **Setup screen**: Choose board size and number of players. Click "Start Game."
2. **Tile selection**: Active player clicks a tile type, then rotates it with a button or click.
3. **Tile placement**: The valid placement cell is highlighted. Player clicks to confirm.
4. **Entrance selection** (first turn only): Player clicks which entrance to use from their start position.
5. **Movement animation**: Tokens animate along paths. Chain movements animate sequentially.
6. **End of turn**: Next player's turn begins.

### 7.3 Visual Style

- Clean, modern flat design.
- Distinct player colors: Red, Blue, Green, Yellow.
- Dead zones rendered with a dark hatch pattern and "X".
- Tile paths drawn as colored curves/lines inside each cell.
- Smooth CSS animations for token movement.

---

## 8. Technical Architecture

### 8.1 Single HTML File

The entire game is a single `index.html` with embedded CSS and JavaScript. No external dependencies.

### 8.2 Data Model

```
GameState {
  boardSize: 7 | 13
  playerCount: 2 | 3 | 4
  currentPlayer: number
  players: Player[]
  board: Cell[][]
}

Player {
  id: number
  color: string
  position: { row, col, entrance } // entrance doubles as facing direction —
                                    // the exit entrance implies which empty cell
                                    // the player is facing for next placement
  startCells: { row, col }[]       // single cell on 7×7, four cells on 13×13
  jumpTilesRemaining: number
  eliminated: boolean
}

Cell {
  type: 'empty' | 'tile' | 'start' | 'deadzone'
  tile?: {
    tileType: 'straightaway' | 'centrifugal' | 'uturn' | 'diagonal' | 'weave' | 'jump'
    rotation: 0 | 1 | 2 | 3
  }
  occupants: number[]   // player IDs currently on this cell
}
```

### 8.3 Rendering

- Use **HTML Canvas** or **SVG** for the board and tiles.
- Each tile type has a drawing function that renders its 4 paths given a rotation.
- Player tokens are circles with the player's color.

### 8.4 Game Loop

```
1. Display tile selection UI for current player
2. Player selects tile type + rotation
3. Highlight valid placement cell(s)
4. Player places tile
5. Resolve movement for ALL affected players
6. Check win/loss/draw conditions
7. Advance to next (non-eliminated) player
8. Repeat from 1
```

---

## 9. Resolved Design Decisions

All questions have been answered. Summary of resolutions:

| # | Question | Resolution |
|---|---|---|
| 9.1 | Tile path definitions | **Confirmed** — all 6 tile path mappings in Section 3.1 are correct. |
| 9.2 | "In front of" placement | **Always the facing direction.** A player always stops facing an empty cell, so there is exactly one valid placement cell per turn. |
| 9.3 | First turn cell choice | **7×7:** 2 adjacent cells. **13×13:** 4 adjacent cells. See Section 2.1. |
| 9.4 | Entrance selection | Player chooses from the 2 entrances on the edge facing their start position. |
| 9.5 | Forced movement | **Both players move simultaneously**, tile-by-tile. First win/loss resolves first; same-step = draw. See Section 5.3. |
| 9.6 | Position tracking | Position is (row, col, entrance). The exit entrance implicitly defines facing direction — the player always faces the next empty cell. |
| 9.7 | Jump tile skipping | Skipped cell must exist and not be off-board. Player does NOT interact with skipped cell. Jumping off-board = elimination. |
| 9.8 | Reaching opponent's start | The opponent is eliminated. Game continues if other players remain. |
| 9.9 | Draw condition | Draw only on exact same entrance (same cell + same entrance index). Crossing through same cell is fine. |
| 9.10 | Tile rotation | **Allowed** in 4 orientations. Most current tiles are symmetric; rotation matters for future asymmetric tiles. |
| 9.11 | Dead zone layout | Confirmed positions in Sections 2.2–2.4. Layout is **customizable**; these are defaults. |
| 9.12 | Multiple placement cells | **No** — exactly one valid cell (the one the player is facing). |

---

## 10. Implementation Phases

### Phase 1 — Core Engine
- Board data model and rendering (Canvas/SVG)
- Tile definitions with all 6 types and rotation
- Basic placement logic

### Phase 2 — Movement System
- Path following within a tile
- Chain movement across multiple tiles
- Jump tile skip logic
- Off-board / dead zone detection

### Phase 3 — Game Flow
- Turn management (pass-and-play)
- First turn special logic (entrance selection)
- Forced movement for all affected players
- Win/loss/draw detection

### Phase 4 — UI & Polish
- Setup screen (board size, player count)
- Tile selection panel with rotation
- Movement animations
- Game over screen with results
- Responsive layout
