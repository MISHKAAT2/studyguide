# Animations on the Mishkat study site

Carried over from the AL Hikmah App animation list (`ui-animation-rules.txt`, 20 animations, saved Dec 17, 2026).
Added Dec 23, 2026. Everything lives in `index.html`, in two marked blocks:

- **CSS**: at the end of the `<style>` block, starting at the comment `ANIMATIONS — carried over from the AL Hikmah App list`.
- **JS**: a separate `<script>` just before `</body>`, starting with `const MISHKAT_ANIMATIONS = {`.

Each animation is tagged `[ANIM n]` in both blocks (n = its number on the app list; the slide-in you asked for is `[ANIM new]`), so you can search for it.
Nothing runs on devices set to reduce motion (iPhone: Settings > Accessibility > Motion > Reduce Motion).

## How to roll back

- **One animation**: in `MISHKAT_ANIMATIONS` (bottom of `index.html`), change its `true` to `false`. That switches off its CSS and JS together.
- **All of them**: delete the two marked blocks, or set every flag to `false`.
- **Exactly as before**: the version before this change is commit `2aa001e` ("Update study site 2026-08-03 04:44"), and the file `index.before-animations.html` (if present) is a copy of it.

## What was added, and where

| App # | Animation | Where on the site | Flag |
|---|---|---|---|
| 1 | Toggle squash | All 6 floating switches (Slide View, Translation, Word Meanings, and the 3 unlocked ones): `.switch .slider::before` knob | `toggleSquash` |
| 3 | Magnetic button | Mouse/trackpad only (not touch): Begin Reading, السابق / التالي (Prev/Next), the header buttons (☀️🌙, الْفِهْرِس, الْأَلْفَاظ, ℹ️), Back / Game / Numbers / Shuffle / Play Again buttons | `magnetic` |
| 4 | Tab pill glide | Glossary game mode tabs (🃏 Flashcards / 🧩 Match / ✅ Quiz): `.game-modes` gets a gold pill that glides between tabs | `pillGlide` |
| 7 | Origin-aware menu | The pages opened from buttons grow out of the button you tapped: الْفِهْرِس (📑), الْأَلْفَاظ (📖), How to use (ℹ️), Missing Chapters (from its card in الْفِهْرِس), and the hidden unlock box in الْفِهْرِس | `originMenu` |
| 9 | Velocity tilt | The gold scrubber knob under the header (and the glossary's scrubber when # Numbers is on): `.progress-knob` tilts with how fast you drag it | `velocityTilt` |
| 11 | Dark-mode wipe | The ☀️/🌙 button in the header: the new theme spreads out from the button like ink (browsers without View Transitions switch as before) | `darkWipe` |
| 18 | Checkmark draw | Glossary games: a tick draws itself on the right Quiz answer, and a big circle-and-tick draws on the Quiz final score and the Match "Nice!" box | `checkmarkDraw` |
| 19 | Carousel depth | Slide View only: hadith pages coming in or leaving the screen are slightly smaller and faded; the one you're reading stays full size and sharp (browsers without scroll-driven animations just scroll as before) | `carouselDepth` |
| 20 | Delete collapse (as a fold-away) | Match game: each matched pair folds away instead of just fading. The empty spot stays, so the other cards don't jump around mid-game | `foldAway` |
| new | Instructions slide in (new, your request) | How-to-use page at the start: the intro line, each of the 6 instruction cards and the Begin Reading button slide in slowly from the right, one after another (on page open and each time ℹ️ reopens it) | `instructionsSlide` |

## Removed at your request

| App # | Animation | When | Why |
|---|---|---|---|
| 12 | Number odometer (rolling hadith number, counter, quiz score/question, flashcard number) | Dec 23, 2026 | You found it laggy on iPhone. To bring it back, re-apply its saved change (patch `0008-Animation-12-Number-odometer.patch` in the project files). |
| 13 | Text decode (the مشكاة المصابيح title scrambling on the how-to-use page) | Dec 23, 2026 | You asked to remove it. To bring it back, re-apply `0009-Animation-13-Text-decode.patch` from the project files. |

## Changed to cut lag on phones (Dec 23, 2026)

- **#7 Origin-aware menu**: no longer uses a growing circle mask (that redrew the whole very long glossary page every frame). Pages now grow out of the button with scale and fade only.
- **#19 Carousel depth**: no longer blurs the Slide View pages at the screen edges (blur on big text pages is slow on iPhone). They still shrink and fade.

## Slowed down at your request (Dec 23, 2026)

Every animation now runs about 1.5 to 1.7 times slower, still using only movement and fade so it doesn't add lag:
toggle knob 0.55 s, magnetic follow half as quick, game tab pill 0.36 / 0.62 s, pages opening 0.52 s, knob tilt settles more gently,
dark-mode wipe 1 s, ticks 0.7 s + 0.45 s, Slide View depth fades over a longer stretch of scrolling, Match fold 0.6 s.
To make one faster again, search for its `[ANIM n]` tag and lower the time there.

## Other fixes, not animations (Dec 24, 2026)

Tagged `[FIX Dec 24]` at the end of the CSS block, plus one line in `<head>`.

- **Light mode showing dark colours on iPhone**: some phone browsers darken a light page on their own when the phone is in dark mode. Neither the old page nor the animations told the browser the page has its own dark mode, so the light theme came out olive with mint headings. Added `<meta name="color-scheme" content="only light">` and `:root { color-scheme: only light; }`. The ☀️/🌙 toggle still switches dark mode exactly as before. To undo, delete those two lines.
- **Olive background with Slide View on**: Slide View's grey-olive surround also covered the how-to-use page, الْفِهْرِس, الْأَلْفَاظ and Missing Chapters. Added `body.slide-mode:is(.welcome-open, .toc-open, .alfaaz-open, .missing-open) { background: var(--page-bg); }` so those pages keep the normal page colour.
- **Full stop at the start of the intro's last line**: the English intro on the how-to-use page sat in a right-to-left page. Added `.welcome-lead { direction: ltr; }`.

## Not added (no place on the site where it fits)

| App # | Animation | Why |
|---|---|---|
| 2 | Hold-to-confirm delete | The site has nothing that deletes or erases anything, so there is no button to put it on. |
| 5 | Skeleton shimmer reveal | All hadith are built into the page, so nothing loads after opening; a fake loading shimmer would only slow reading down. |
| 6 | Button-to-progress | No button starts slow work (no saving, uploading or loading). |
| 8 | Search expand | The site has no search box. Adding one would be a new feature, not an animation. |
| 10 | Liquid heart | There is no favourite or like button. |
| 14 | Drag lift | Nothing on the site can be dragged to reorder. |
| 15 | Avatar fan-out | No profile pictures or faces. |
| 16 | Toast stack | The site shows no pop-up notifications. |
| 17 | Swipe actions | No list rows with actions behind them. |

## Notes

- Dark-mode wipe needs a browser with View Transitions (Safari 18+, Chrome 111+). Older browsers switch theme the old way.
- Carousel depth needs scroll-driven animations (Safari 26+, Chrome 115+). Older browsers scroll Slide View the old way.
- Magnetic buttons only run with a mouse or trackpad, never on touch screens.
- The real source of this page is `mishkat_study.html` in the `claude_only` folder on the Mac; `publish.sh` copies it over `index.html`. Copy this new `index.html` back over that file (or add the same two blocks to it) before running `publish.sh` again, or the animations will be overwritten.
