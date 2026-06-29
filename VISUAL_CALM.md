# OYNA — Visual Calm Spec

The fix for "слишком много мусора / визуальное напряжение." Distilled from how the
calmest money apps actually do it (Cash App, Cleo, Revolut, Monzo). The problem was
never density — it was a **zoo of mismatched, multi-colored icons**. These rules kill it.

## The 10 rules

1. **One leading container for every list row.** Each row leads with the *same* neutral
   circle (avatar / initials / one monochrome glyph) — or with *nothing* (text-first, like
   Cash App's pay rows). **Never** per-row colored icon circles. The container never changes;
   only its contents do. *(This single rule removes ~80% of the tension.)*

2. **Color = meaning, never decoration.** Teal = action / active / CTA / positive money.
   Gold = the coin number only. Violet = Jarvis identity only, one element max. Everything
   else is neutral gray. If a color isn't carrying meaning, it's gray.

3. **Icons are monochrome and from ONE family / one stroke weight.** No filled+stroke mix,
   no emoji-as-icon, no tinted icon backgrounds. Action icons may take teal; all others sit
   at `--text-2` / `--text-3`.

4. **Icon budget ≤ ~5 per screen.** Basically: the 4 tab-bar icons + one top-bar control.
   Content and lists carry meaning in **text**, not in decorative symbols.

5. **One hero number per screen, huge.** Balance / coins / the next action dominates
   (5–10× the next element). Hierarchy comes from size + weight + whitespace — not from
   icons, borders, or dividers.

6. **In/out & status = the amount's sign + color** (right-aligned), not a category icon,
   dot, or tag on the row.

7. **≥85% of every screen stays neutral.** Near-black canvas + gray text ramp. Accent and
   gold are scarce guests, never the wallpaper. No shadows/glows/gradients on list rows.

8. **CHILD = VIBRANT, COLORFUL GAME. PARENT = restrained serious dark.** Two different rule
   sets now. The CHILD app must LOOK LIKE A GAME, not a bank: play with COLOR and ICONS.
   Every quest/reward category has its own COLOR + a white icon in a colored gradient tile
   (`.qtile` home=blue study=violet sport=coral health=green fun=amber); quests are colorful
   `.gcard`s, difficulty is a vibrant `.diff` pill (epic glows), the player card + level
   badges + fox + reward moments stay; the screen carries multi-color ambient glow. Colour
   here is identity/energy, applied as a COHERENT designed system (consistent colored tiles,
   one icon family) — NOT a random icon zoo. Coins still gold, XP still teal.
   The PARENT app is the opposite: dark, calm, near-monochrome with ONE teal accent, NO game
   chrome, no category colors — serious banking. Keep parent rows to one neutral container,
   color=meaning. The old «no game chrome on primary screens» rule applies to PARENT only.

9. **Whitespace + a consistent vertical rhythm do the separating.** Loosen spacing before
   you reach for a divider or an icon.

10. **Playfulness lives in ONE designated slot** — the avatar, the card art, or a single
    reward *moment* (sound/haptic/count-up) — never scattered across functional rows.

## Allowed icon set (the only glyphs that may appear)

`home · tasks · wallet · spark(Jarvis)` (tab bar) · `bell` / `gear` (one top-bar control) ·
`qr` (pay) · `back` / `chev` · `check` · `cam` (photo) · `share` (invite) · `moon` (theme).
Everything else (trophy, flame, target, store, lock, clock-as-decoration, colored circles)
is **deleted**.

## Sources
Cash App 3-color system + avatar-only activity feed; Cleo chat-first / "personality never
at the expense of clarity"; Revolut DESIGN.md (one accent, true-black canvas, color confined
to meaning); Monzo unified feed (uniform circle, hide optional chrome, subtraction over
decoration). See [[redesign-visual-direction-cleo-minimal]].
