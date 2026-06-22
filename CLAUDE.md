# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

FDE Sim is a standalone single-file HTML game simulating the workflow of a Forward Deployed Engineer. The player investigates supply chain issues at a fictional logistics company (NovaRoute), progressing through 7 stages from discovery to handoff.

**File**: `index.html` (single file, no build tools)

## How to run

```bash
# Open directly in browser
start "" "D:/claude-code-workspace/fde-sim-game v2/fde-sim-game/index.html"
```

No server, no build step. Works offline except for Google Fonts (Ma Shan Zheng for dialogue handwriting).

## How to test changes

```bash
# JS syntax check
node -e "const fs=require('fs');const h=fs.readFileSync('index.html','utf8');const m=h.match(/<script>([\s\S]*)<\/script>/);new Function(m[1]);console.log('OK')"

# Brace balance check
node -e "const fs=require('fs');const h=fs.readFileSync('index.html','utf8');const m=h.match(/<script>([\s\S]*)<\/script>/);let d=0;for(const c of m[1]){if(c==='{')d++;if(c==='}')d--;if(d<0)throw new Error('Extra }')};console.log('Depth:',d)"
```

Always run both checks before declaring work done. Open in browser and test with keyboard shortcuts.

## Debug shortcuts

- `Ctrl+0`–`Ctrl+6`: Jump to any stage (auto-completes prior stages)
- `Ctrl+D`: Toggle supply chain dashboard (only after Build stage)
- `Escape`: Re-render current step

Note: `Ctrl+N` jumps mark `STATE._debugJumped = true`, which caps final grade at B.

## Architecture

### Core data flow
```
STATE (global game state)
  ├── currentStage / currentStepIndex → controls which step renders
  ├── competencies (6-dimension radar) → affected by dialogue choices & challenge results
  ├── cluesCollected / discoveryNpcs / shadowDone → Discovery tracking
  ├── codeQuality / testThoroughness / designCorrect / rushedGoLive → cross-stage consequences
  ├── npcRelations → per-NPC relationship (affects Stage 5 & 6 dialogue)
  └── challengeHistory → stores every answer for stage review & final envelope
```

### Stage system
Each stage is defined in a function (`getPrologue()`, `getDiscovery()`, etc.) that returns an array of step objects. Each step has a `type`:
- `info` — narrative text with a continue button
- `dialogue` — NPC conversation with branching choices (`choice.response` for per-choice replies)
- `challenge` — single/multi-select questions (no immediate feedback; reviewed at stage end)
- `code` — fill-in-the-blank code challenges (SQL/Python)
- `drag_drop` — pipeline ordering
- `briefing` — Discovery hub (NPC interview cards)
- `shadow` — shadow engineering observation
- `prologueReflect` — post-choice reflection screen
- `stageComplete` — stage-end overlay with review

### Rendering
`renderStep()` dispatches by `step.type` to specific `render*()` functions. All rendering uses `innerHTML` replacement on `#gameContent`.

### Key patterns for dialogue choices
```js
{ text: '...', impact: { code: 5 }, clue: 'clue_01', npcDelta: 3,
  response: 'NPC reply with {name} placeholder' }
```
- `impact`: competency deltas applied immediately
- `clue`: clue ID added to `STATE.cluesCollected`
- `npcDelta`: relationship change
- `response`: typewriter-effect NPC reply shown before advancing

### Scoring
- Competencies start at 30, modified by impacts throughout the game
- Final grade factors in: competency average, total wrong answers (×2 penalty), codeQuality, testThoroughness, clues collected, shadow completion, stages actually played
- `buildReviewHtml()` applies pending impacts per stage (called during stageComplete)
- Wrong answer penalties were increased from 2-3 to 10-15 for meaningful consequences

### Save/Load
- Auto-save on every `advanceStep()` to `localStorage['fde_sim_save']`
- Menu screen (click sidebar logo) shows Continue / Restart / Clear Save
- Player name stored in save; replace `{name}` in dialogue text

### Clue board
- Right-side corkboard panel showing collected clues as colored sticky notes
- Categories mapped to colors: data=yellow, process=pink, people=blue, technology=beige, compliance=coral
- Each note shows `→ 影响 Design/Build/etc.` impact hint
- Collapsible via `toggleClueBoard()` (click title bar)

## Design rules

- All company/character names must be fictional (no real brands)
- Dialogue font (`--font-hand`: Ma Shan Zheng) only on `.dialogue-body` in NPC conversations, nowhere else
- Choice feedback is deferred to stage review — never show correct/incorrect immediately
- All challenge types allow going back via `previousStep()`
- New features must connect to cross-stage consequence system (codeQuality/testThoroughness/etc.)
