# ModeUI v1.x

## What is ModeUI?

**ModeUI** is a UI architecture that switches the screen into a dedicated interaction mode.  
While ModeUI is active, the normal page (paper world) is temporarily paused, and all user interactions are restricted to the ModeUI layer.

ModeUI is designed to provide a clear separation between:

- the normal page (Paper World)
- the dedicated UI interaction space (ModeUI World)

---

## Core Concept

> **The screen always belongs to only one world at a time.**

| World        | Description                                                         |
| ------------ | ------------------------------------------------------------------- |
| Paper World  | The normal page state where scrolling and standard UI are available |
| ModeUI World | A dedicated interaction mode where the paper world is paused        |

---

## ModeUI v1.x Scope

ModeUI v1.x focuses on **single-mode switching UI systems**, such as:

- ModeUI Drawer
- ModeUI Modal

These UIs use a common switching mechanism:

- Overlay activation
- Body scroll locking
- `aria-hidden` state control

---

## Interaction Rules

### Enter ModeUI

Use:

[data-ui-open="ui-name"]
to activate a ModeUI.

---

### Exit ModeUI

Use:

[data-ui-close="ui-name"]

or click the overlay to return to the Paper World.

---

## Design Policy

- Only one ModeUI can exist at a time
- All ModeUI share the same switching logic
- CSS controls animations and visuals
- JavaScript only switches worlds (`openUI`, `closeUI`)

---

## Components

| Component     | Description          |
| ------------- | -------------------- |
| ModeUI Drawer | Side menu ModeUI     |
| ModeUI Modal  | Dialog / form ModeUI |

---

## Philosophy

**ModeUI is not a UI part system.  
It is a world-switching UI architecture.**
