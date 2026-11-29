# Sagda site v2: design plan

## Subject, audience and job
- **Subject:** a single English teacher's online revision lessons, Grades 1–6.
- **Audience:** Egyptian parents tapping a link in her Instagram or WhatsApp bio, on a phone.
- **Job:** in 10 seconds, understand the offer, like the teacher, and tap WhatsApp.

## The idea: the page *is* her notebook
The whole site is a sheet of lined school paper. Text sits **on** the ruled lines: line-height equals the rule spacing, so the baselines land on the lines. That is the craft detail that makes it feel real.
- **The memorable thing:** the hero. "English revission" is printed on the page, the 3D pencil flips and rubs out the extra "s", and the word closes up into "revision". This is the brand story from the video, live. It is the one orchestrated moment on the page.
- **Everything else stays quiet.** Marks a teacher makes with a pen (a tick, a circle, an underline) draw themselves once as you scroll to them.

## Tokens
| Name | Hex | Role |
|---|---|---|
| Ink | #2D2A70 | All text, the logo |
| Pencil | #FF8A3D | Hand-drawn marks only: ticks, circles, underlines. Never text |
| Paper | #FFF9F0 | The page |
| Rule | #A9CBEB | The ruled lines |
| Margin | #F28CA0 | The red margin line |
| Rubber | #FF6F91 | Eraser crumbs and accents, very sparingly |

**Type:**
- **English:** Fredoka (rounded, matches her drawn logo letters) for headings, and Nunito for body text.
- **Arabic:** Baloo Bhaijaan 2, a rounded face with Arabic and Latin, so both languages feel the same.
- **Sizes:** a 32 px rule grid. Body text is 1.125 rem on a 2 rem line; headings snap to multiples of the rule.

**Layout:** single column on phones. On desktop, a wide sheet with the margin on the start side. A small hand-drawn sequence number sits in the margin only where the content really is a sequence (How it works).
```
| margin | [logo]                                   [EN | AR]
|        | English revission   <- pencil erases the extra s
|        | for Grades 1-6                     (3D pencil)
|        | 4 one-hour lessons a month, online
|        | ( Book a place on WhatsApp )
|--------+------------------------------------------------
|   v    | 4 lessons a month           (ticks draw in)
|   v    | 1 hour each
|   v    | online, from home
|--------+------------------------------------------------
|   1    | Message me on WhatsApp       (How it works)
|   2    | Join the lesson from home
|   3    | Revise every week
|--------+------------------------------------------------
|        | 1 2 3 4 5 6  <- big digits, circled by hand on tap
|--------+------------------------------------------------
|        | [video taped to the page like a photo]
|--------+------------------------------------------------
|        | Ready? ( WhatsApp me ) +20101824357
```
**Alignment:** left-aligned, mirrored to right-aligned in Arabic using logical properties.

## Avoiding the generic look (reviewed)
- **No card grid.** Content sits on the paper, separated by the ruled lines themselves, with no boxes and no shadows.
- **No capitals, eyebrows or middle dots.** The old "4 lessons · 1 hour" chips become a ticked list.
- **No fade-up on every section.** Only the hero erase, plus marks that draw themselves once.
- **Cream background:** it's her brand paper, but the ruled-notebook treatment makes it specific, not generic.

## Facts only
Online English revision, Grades 1–6, 4 one-hour lessons a month, WhatsApp +20101824357. No prices, and no "live".
