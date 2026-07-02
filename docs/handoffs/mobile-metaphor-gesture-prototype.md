# Handoff: Zero Rush — Mobile-First Gesture Metaphor Prototype

## Purpose of next session

Implement a **new mobile-first HTML-only Zero Rush prototype** that combines the lessons from the connective swipe / constellation exploration into a fresh visual metaphor.

The next session should use `$implement` to build a working artifact end-to-end. This is not a planning-only task.

The prototype should test whether Zero Rush can move beyond slot-based ordering into a **gesture sentence** interaction: the player creates an ordered expression by beginning a gesture on a card-like target, passing through more targets, then releasing to commit and read the result.

## Suggested skills for next session

Must load:

- `implement` — the session is expected to produce a working artifact.
- `prototype` — this is throwaway prototype work and should prioritize fast learning over production polish.
- `mobile-html-gesture-prototypes` or `shareable-html-prototypes` if available/relevant — this is a mobile-first, standalone HTML interaction prototype.

Likely useful:

- `interactive-prototype-verification` — verify the interaction in a browser/mobile-sized viewport.
- `handoff` only if producing another handoff later.

Do **not** start another grilling session unless the user explicitly asks. The decisions below are approved.

## Repo / project context

Repo path:

```bash
/home/rem/allProjects/00-yds/zero-rush-v2
```

Production app:

```text
https://zero-rush-v2.vercel.app/
```

Known project rules from `CLAUDE.md`:

- Zero Rush may later be renamed to “Dusk & Dawn”.
- Cards are operation cards: `+`, `-`, `×`, `÷` plus a number.
- The player arranges all cards into an order.
- Evaluation is strictly left-to-right; no PEMDAS.
- The first card’s operator is ignored; only its number is used as the starting value.
- Dusk is the lowest valid positive whole-number result, including zero.
- Dawn is the highest valid positive whole-number result.

Existing prototype files at handoff time:

```text
prototypes/mobile-gameplay-mechanics.html
prototypes/connective-swipe-chain.html
prototypes/gesture-thread-mobile-ui-layouts.html
```

Do **not** overwrite previous prototypes. Create a new file, for example:

```text
prototypes/mobile-gesture-metaphor-lab.html
```

## Approved direction

Build a **new prototype with a different visual/experiential metaphor**, not another iteration of the constellation chain and not a return to slot/hand placement.

The metaphor is not precious. It is a vehicle for exploration: we want to compare which metaphors best support ordered expression-building on mobile.

The prototype should preserve these interaction principles while exploring a fresh presentation:

- card-origin drag or equivalent explicit gesture start;
- ordered connection / ordered phrase construction;
- release-to-commit;
- readable settled expression after release;
- visible teaching of the first-card rule;
- mobile-first thumb usability.

Candidate metaphors to consider:

1. **Music Sequencer / Melody Path** — strongly encouraged as an option.
   - Cards become notes/operators on a mobile-friendly pad, staff, wheel, or sequencer lane.
   - Dragging through cards composes an ordered phrase.
   - Releasing the gesture plays/commits the phrase and evaluates it.
   - The settled expression remains visible as a melody line, bar, phrase, or sequencer strip.
   - Dusk and Dawn can become contrasting tonal goals: low/blue bass resolution vs high/gold bright resolution.
   - Optional sound is acceptable, but not required. The mechanic must work silently.

2. **Ribbon Loom**.
   - Drag a ribbon through cards.
   - Selected cards become beads stitched onto the ribbon in order.
   - Releasing the ribbon commits the expression.

3. **Spell Trace**.
   - Trace a rune/path through operator glyphs.
   - Releasing casts the expression.

4. **Signal Circuit**.
   - Drag a current through operator nodes.
   - Releasing closes the circuit and evaluates the signal.

The implementer may choose any of these or invent a better one, but must not rebuild the same constellation-chain prototype.

## Non-negotiable lessons to preserve

### 1. Gesture ownership must be explicit

Normal page scrolling must remain available. The page should not globally disable touch scrolling.

Only a gesture that begins on/near an interactive card/node/bead/note should capture pointer movement. Empty-area drags should allow native vertical scrolling.

Implementation guidance:

- Use `touch-action: pan-y` on the body/page where possible.
- Use `touch-action: none` only on explicit draggable/gesture-origin elements.
- Avoid making the whole viewport a scroll trap.

### 2. Release matters

The prototype must distinguish the active gesture from the committed attempt.

During the gesture:

- state is something like `threading`, `composing`, `weaving`, `tracing`, or `conducting`;
- append cards/notes/nodes as the pointer crosses or enters them;
- show a live provisional expression/result if useful;
- show a ghost tail/finger-following affordance if it helps.

On release / pointer cancel:

- remove the ghost tail;
- freeze the committed path/phrase/ribbon/circuit;
- evaluate the chain;
- show a final outcome message;
- keep the expression visible so the player can audit it.

Starting a new gesture after a settled attempt may automatically clear and start fresh, or the UI may require “Go again”; choose whichever feels best for mobile.

### 3. The first-card rule must be visible

The first card’s operator is ignored. The UI must teach this in-place.

Examples:

- first selected card transforms from `+8` into `8 start`;
- an annotation says “operator ignored” beside the first bead/note;
- the expression strip renders `8 (start)` before subsequent operator cards.

Do not hide this only in debug text.

### 4. The expression must remain readable after the gesture

After release, the player should be able to read what they made.

The settled expression should remain visible as an ordered path, melody line, ribbon, phrase strip, circuit, or equivalent. The player should not need to infer the order from transient animation.

### 5. Fallback controls are allowed, but not the primary interaction

Include escape hatches such as:

- Undo tail;
- Clear;
- Go again.

But these controls should support the gesture-first loop, not replace it.

### 6. Mobile-first responsiveness is a primary requirement

Optimize for a real phone viewport before desktop.

Hard requirements:

- Design for approximately `390 × 844` first.
- Primary interaction and controls must be reachable in the lower/thumb-friendly zone.
- Interactive targets should be large enough for touch, roughly `44px+`.
- No horizontal overflow.
- Normal vertical scrolling must remain available outside explicit card-origin gestures.
- The core loop must remain usable on both short and tall mobile screens.
- Desktop/tablet support is secondary; it can be acceptable rather than perfect.
- Verification should include a mobile-sized browser viewport or screenshot, not only desktop.

## What is intentionally **not** required

Visible debug/observability panels are **not** required for this prototype. They can be included if they help the implementer verify behavior, but the user specifically deprioritized them.

Do not build:

- puzzle generation;
- production integration;
- accounts/auth;
- settings system;
- gem economy;
- multiplayer;
- daily puzzle infrastructure;
- large audio engine;
- broad animation framework.

Keep this a throwaway, self-contained interaction study.

## Game fidelity requirements

Keep game fidelity narrow but real.

Use the fixed Medium puzzle below so the prototype can be compared with prior explorations:

```js
const cards = [
  { id: 'p1', op: '+', value: 1 },
  { id: 'm5', op: '-', value: 5 },
  { id: 'x3', op: '*', value: 3 },
  { id: 'd2', op: '÷', value: 2 },
  { id: 'p8', op: '+', value: 8 },
  { id: 'm4', op: '-', value: 4 },
];
```

Known targets:

```js
Dusk = 0
Dusk arrangement = ['p1', 'm5', 'x3', 'm4', 'd2', 'p8']

Dawn = 29
Dawn arrangement = ['m5', 'p1', 'd2', 'p8', 'x3', 'm4']
```

Optional extra known path from the connective-swipe notes:

```js
Spark = 10
Spark arrangement = ['p8', 'd2', 'p1', 'x3', 'm5', 'm4']
```

The prototype should:

- preserve true left-to-right evaluation;
- ignore the first card’s operator;
- show both Dusk and Dawn goals as discoverable targets;
- register/evaluate full-chain attempts when all cards are used;
- allow partial chains to show provisional feedback if useful.

## Deliverable requirements

The `$implement` session should produce an actual working artifact.

Required:

1. Create a new standalone HTML file inside the repo under `prototypes/`.
2. Keep HTML, CSS, and JS inline unless there is a strong reason not to.
3. Do not overwrite existing prototype files.
4. Make the prototype mobile-first.
5. Implement the chosen metaphor and gesture loop.
6. Verify JavaScript syntax, e.g. by extracting inline JS or using an equivalent check.
7. Verify the known Dusk/Dawn paths evaluate correctly with a script or in-page test hook.
8. Serve/open locally and check for browser console errors.
9. Exercise at least one gesture path programmatically or manually.
10. Publish to `justhtml.sh` if stored credentials still work.
11. Final response should include:
    - local repo file path;
    - share URL if published;
    - chosen metaphor and why it is different from prior prototypes;
    - verification performed;
    - git status note.

## justhtml.sh note

A previous session stored justhtml.sh credentials at:

```text
~/.justhtml/credentials
```

Do not print the API key. If credentials fail, report that directly and still provide the local artifact.

## Current state when this handoff was written

- This handoff was created after a read-only `$grill-with-docs` session and then approved for writing into the repo.
- User approved the core direction and explicitly requested this handoff be written in the repo so it can be committed.
- The repo currently has an untracked prior prototype file: `prototypes/mobile-gameplay-mechanics.html`.
- This handoff file is:

```text
docs/handoffs/mobile-metaphor-gesture-prototype.md
```
