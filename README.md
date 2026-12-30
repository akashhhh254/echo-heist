# Echo Heist

A competitive **Cyberpunk x Neo-Brutalism** browser game built in a single self-contained `index.html` file using pure HTML, CSS, JavaScript, and HTML5 Canvas — with zero external libraries.

## Overview

Two runners race across a **13×13 grid** over **3 rounds of 15 seconds each** to collect yellow data chips. Every round records both players' exact paths. In later rounds, those previous runs replay as faded **echoes** that still collect chips for their owner — and stun the rival player on contact.

## Gameplay Rules

- **Grid & Spawns**: 13×13 arena. Player 1 starts top-left `(0, 0)` and Player 2 / Bot starts bottom-right `(12, 12)`.
- **Data Chips**: 6 chips are always active on the grid. Collecting one awards **+1 point** and immediately spawns a replacement chip on an empty cell.
- **Rounds & Scoring**: 3 rounds × 15 seconds each. Scores carry forward across rounds.
- **Echoes**:
  - Round 1: Live players only (records both paths).
  - Round 2: Replays Round 1 echoes alongside the live players.
  - Round 3: Replays Round 1 and Round 2 echoes alongside the live players.
  - Echoes collect data chips for their original owner.
- **Stun & Immunity**: Touching a rival's echo stuns a player for **1 second**, followed by **1.25 seconds of immunity** so you can escape. Your own echoes never stun you.
- **Winner**: Highest total score after Round 3 wins. Equal scores result in a draw.

## Game Modes

- **VS Bot**: Compete against a chip-hunting AI opponent that also tries to dodge your echoes.
- **2 Players**: Local head-to-head match on one keyboard.

## Controls

| Player | Keys / Input |
| --- | --- |
| **Player 1 (Cyan Diamond)** | `W` `A` `S` `D` or the on-screen touch D-pad |
| **Player 2 (Magenta Square)** | `↑` `↓` `←` `→` (2 Players mode) |
| **Overlays** | `Enter` or `Space` to start or advance rounds |

## Visual & Audio Design

- Deep violet arena with thick black borders, hard offset shadows, cyan & magenta runners, and high-contrast yellow data chips.
- Distinct shapes (`Diamond` for P1, `Square` for P2/Bot) plus dashed ghost trails, `E1`/`E2` echo tags, stun progress arc, and `STUN` badge for clear readability.
- Built-in Web Audio API synthesizer for chip pickups, stun buzz, countdown ticks, and round-end fanfare (can be toggled with **Sound: On/Off**).

## How to Run

Open `index.html` directly in any modern desktop or mobile browser. No build step, server, or external packages required.

## File Structure

- `index.html` — Complete self-contained game (HTML, CSS, Canvas renderer, game loop, Bot AI, touch controls, and Web Audio SFX).
- `README.md` — Game rules, controls, and run instructions.
