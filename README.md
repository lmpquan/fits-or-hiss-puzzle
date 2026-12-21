# Fits or Hiss — Daily 5×5 Cat-Packing Logic Puzzle

**[Play the puzzle in your browser](https://fitsorhiss.com)** · **[Today's daily puzzle guide](https://fitsorhiss.com/daily-cat-puzzle)** · **[MRV-bitmask solver write-up (DEV.to)](https://dev.to/bm_lm_a5b33702d6aa3271c49/building-a-daily-5x5-cat-packing-puzzle-with-an-mrv-bitmask-solver-and-cut-edge-dividers-32dm)**

A cozy spatial logic puzzle where seven opinionated polyomino cats share one 5×5 cardboard box. Every single puzzle is free to play directly in desktop or mobile browsers with no login, no downloads, and no countdown timers.

---

## Board & Cat Rules

Five 4-square cats plus Peach (3 squares) and Nori (2 squares) total **25 squares** — an exact tiling of the 5×5 grid.

| Cat | Rule |
| --- | --- |
| **Marmalade** | Must touch the **Heater** tile |
| **Butter** | Must rest in the **Sunbeam** tile |
| **Nori** | Claims a **corner** of the box |
| **Boba** | Must stay adjacent to **Peach** |
| **Shadow & Mochi** | Hiss across any open seam unless separated by a gap or a **Cardboard Divider** |

## Puzzle Library & Modes

- **74 solver-verified unique puzzles** checked by an MRV-bitmask solver so every box has a single logical solution
- **32 handcrafted campaign boxes** with a progressive difficulty curve
- **Fresh Daily Box** reset every day ([guide & daily play](https://fitsorhiss.com/daily-cat-puzzle))
- **Secret Midnight Attic Box** featuring Nightlight & Moonbeam
- **3★ Pure Harmony** (solved cleanly) vs **1★ Catnip Truce** (optional hint/relief), plus collectible **Polaroid Card** keepsakes

## Controls

| Action | Key / Input |
| --- | --- |
| Pick a cat | Click/tap or press `1`–`7` |
| Rotate | `R` |
| Flip | `F` |
| Undo / Redo | `Z` / `Y` |
| Toggle Catnip Truce | `C` |

## Technical Notes

This repository serves as a public reference sheet for the puzzle rules, controls, and design notes. For the implementation deep dive covering the 25-bit occupancy bitmask, Minimum Remaining Values (MRV) pruning, and cut-edge cardboard divider checks, see the accompanying [engineering article](https://dev.to/bm_lm_a5b33702d6aa3271c49/building-a-daily-5x5-cat-packing-puzzle-with-an-mrv-bitmask-solver-and-cut-edge-dividers-32dm).

## Links

- Play free: [https://fitsorhiss.com](https://fitsorhiss.com)
- Daily Box guide: [https://fitsorhiss.com/daily-cat-puzzle](https://fitsorhiss.com/daily-cat-puzzle)
- Contact: `contact@fitsorhiss.com`
