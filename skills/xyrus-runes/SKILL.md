---
name: xyrus-runes
description: Build or restyle the UI of a Rune app (Anomaly's native GPU Rust UI framework) so it carries a real design system instead of Rune's default neutral look. Use when creating a Rune app UI, redesigning one, or when the user says a Rune app "looks like every other Rune app", wants a different UI/theme/design, or passes a design source (Stitch, Figma, DESIGN.md, screenshots) for a Rune project.
---

# Rune UI

Rune is Anomaly's native GPU-rendered Rust UI framework (https://github.com/anomalyco/rune): no webview, no CSS, no npm. Every element is an `El` built in Rust, styled with builder methods and tokens.

## Why Rune apps all look identical

Rune ships one neutral theme: `rune::tok::theme(dark)` plus `type_::TITLE/LABEL/BODY` and `space`/`radius`. An app that styles itself only with those tokens renders the same default UI no matter what design was described. A design exists in Rune only once it is encoded in the app as explicit tokens and explicit builders.

## Rules

- Read the repo's AGENTS.md and every nested instruction file first.
- CI is the only build authority: never run `cargo build/check/test` locally; push a branch and let CI verify.
- Keep behaviour frozen: same state, events, key bindings and persisted formats. Restyle one screen at a time.
- No hard-coded hex outside the token module.
- Never pin an old local Rune checkout.

## Workflow

1. **Resolve Rune** from Anomaly's official source. Rune publishes no tags or releases and is pre-release: pin the latest `dev` revision (`git ls-remote https://github.com/anomalyco/rune refs/heads/dev`), and bump `rune`, `rune-kit` and every `[patch.crates-io]` entry together.
2. **Extract the design language** from the design source: every semantic colour role, the type ramp, spacing, radii, motion, and each component's states (default, hover, focus, pressed, disabled).
3. **Write a token module** at `src-tauri/src/design.rs` (steps below).
4. **Bundle a real font** and register it - without this the text stays Inter and the app still reads as stock Rune.
5. **Rewrite the view layer** in terms of the tokens, then restructure the shell.
6. **Restyle every screen**, one at a time, keeping all keys and events.
7. **Verify through CI** with headless snapshots and iterate on the diff.

## Token module

Keep one source of truth for colour, space, radius and type. Build colours from hex strings so the design source maps 1:1:

```rust
// src-tauri/src/design.rs
use rune::{Color, El, col, el, text};

fn c(hex: &str) -> Color {
    rune::color::hex(hex).expect("design token is a valid hex colour")
}

#[derive(Clone, Copy, Debug)]
pub struct Palette {
    pub bg: Color, pub surface: Color, pub surface_dim: Color,
    pub surface_container: Color, pub surface_high: Color,
    pub border: Color, pub outline: Color, pub border_subtle: Color,
    pub text: Color, pub text_secondary: Color, pub text_muted: Color,
    pub primary: Color, pub primary_hover: Color, pub on_primary: Color,
    pub primary_container: Color, pub on_primary_container: Color,
    pub secondary: Color, pub secondary_container: Color, pub on_secondary_container: Color,
    pub tertiary: Color, pub tertiary_container: Color, pub on_tertiary_container: Color,
    pub error: Color, pub error_container: Color,
    pub success: Color, pub success_container: Color,
    pub hover: Color, pub press: Color, pub shadow: Color, pub scrim: Color,
}

pub fn dark() -> Palette { /* every field from the design source */ }
pub fn light() -> Palette { /* derive with contrast-safe values if the source is dark-only */ }
pub fn palette(dark_mode: bool) -> Palette { if dark_mode { dark() } else { light() } }

pub mod space { pub const XS: f32 = 4.0; pub const SM: f32 = 8.0; pub const MD: f32 = 16.0; pub const LG: f32 = 24.0; pub const XL: f32 = 32.0; }
pub mod radius { pub const MD: f32 = 8.0; pub const LG: f32 = 10.0; pub const XL: f32 = 14.0; pub const CARD: f32 = 18.0; pub const FULL: f32 = 999.0; }

pub mod type_ {
    use rune::tok::TextStyle;
    pub const PAGE: TextStyle = TextStyle::new(22.0, 600.0);
    pub const TITLE: TextStyle = TextStyle::new(16.0, 600.0);
    pub const BODY: TextStyle = TextStyle::new(14.0, 400.0);
    pub const LABEL: TextStyle = TextStyle::new(13.0, 500.0);
    pub const META: TextStyle = TextStyle::new(12.0, 400.0);
    pub const NUMERIC: TextStyle = TextStyle::new(13.0, 500.0).features("'tnum' 1");
}
```

Add shared builders next to the tokens (`card`, `pill`, `tile`, `section_label`, `progress`, `brand`, `dot`) so screens compose components instead of re-styling raw elements. A `Palette` is `Copy`; pass it by value into view functions.

## Register the font

Put an OFL font and its license under `src-tauri/assets/fonts/`, then:

```rust
AppSpec {
    fonts: &[include_bytes!("../assets/fonts/YourFont.ttf") as &[u8]],
    families: ("Your Font", "ui-monospace"),
    ..AppSpec::new("App", (920.0, 680.0), init, view)
}
```

`families` sets the sans and mono slots; `Family::Named("...")}` reaches a registered family explicitly.

## Rewrite the view layer

- Replace every `tok::Theme` field with the matching `Palette` field; delete `tok`/`type_::*` imports from the views.
- Replace every stock widget with a component builder: buttons in variants, pickers, pills, cards, progress bars, media tiles, empty states.
- Give the shell real structure, not just colour: rail width, brand lockup, page header with tone pills, content gutter, status bar.
- Convert list rows to cards with a media tile, a status pill, a progress bar and actions.
- Keep light and dark appearances complete, and keep `tabular-nums` on ticking numbers.

## Verify

- CI runs `cargo check`/`cargo test` plus headless renders of every seeded scene (`--snap` PNG and `--tree` JSON). Download the snapshot artifact, inspect the trees for the new tokens and labels, and compare the PNGs.
- Add or update a scene when a screen has no seeded state.
- Report what CI verified and what remains unverified (real window rendering, GPU-specific behaviour).

## Acceptance

- Visibly not the default Rune theme: custom palette, custom font, custom component shapes and layout.
- Behaviour, keys and events unchanged; every action still wired.
- CI green, snapshots reviewed and attached to the PR.

## Pitfalls

- **Token-only changes read as "no redesign".** Change structure and typography too.
- **Default font = default look.** Bundle and register a family.
- **Flat plugin/asset layout is not a design issue** - keep assets next to the binary's own directory when the runtime resolves them from there.
- **A stale local Rune checkout silently mixes APIs.** Re-resolve the pin.
- **Don't carry mobile-app rules into a desktop Rune app** (or the reverse); the shell differs.

A worked example: XyrusCode/yt-plucker-rune - `src-tauri/src/design.rs`, `src-tauri/src/ui.rs`, spec in `docs/stitch-design-spec.md`.
