---
name: beat-library
description: Choose which on-screen treatment a piece of content should get — takeover, whole-photo, row, slider, scatter, call-to-action — and size the cards so images are as large as they fit. Use when deciding how to show photos or screenshots in a video, when a beat looks cramped or sparse, or when asked to make images bigger.
---

# Beat library

One decision per group of images: **which treatment, and how big.**

---

## Pick the treatment

Start from the *shape of the content*, not from what looks nice.

| The content is… | Use | Why |
|---|---|---|
| One landscape photo worth the whole frame | **Takeover** | Full-bleed, slow push |
| One portrait photo, or anything with text on it | **Whole-photo** | A 16:9 crop would cut off faces or typeset words. Shows it complete over a blurred copy of itself |
| 2–4 items meant to be compared | **Row** | Each at its own aspect ratio, shared height — nothing cropped |
| 5–10 photos of the same kind, with captions | **Slider** | Cards drift across; reads as a set |
| A list the narrator reads aloud | **Scatter** | Each photo lands on its own phrase and stays, building a pile |
| 4–9 photos the speaker talks about as one set | **Grid** (`grid`) | Neat rows, every photo whole, arriving one by one and staying up together |
| A story told photo by photo, nothing else on screen | **One at a time** (`onebyone`) | Each photo fills the screen in turn, with a soft fade. Every photo in the set gets the same look: if any is a portrait or square, all are shown whole over a blur |
| "And another, and another", where each deserves a good look | **Stack** (`stack`) | Large photos land on one pile; only the top caption is readable, so there is one thing to read at a time |
| 3–6 photos that each get a sentence | **Feature** (`feature`) | One large photo, the rest small beside it so the viewer sees what's coming; the large one changes on each photo's words |
| Then and now: two photos | **Before and after** (`beforeafter`) | A line wipes from the first to the second. `split: 0.5` stops it half way, for two photos of the same view |
| Photos captioned with a place (a language and country) | **On a map** (`map`) | Each photo pops up joined to its own place; the map frames itself around the places given. The caption and credit sit under each photo, never over it, and a photo squarer than 1.3:1 is shown whole over a blurred copy, so heads and Bibles are never cropped off |
| A photo, or a few words, while the viewer should still see the speaker's face (a thank-you, the ask, a story about a person) | **Beside the speaker** (`beside`) | The live shot moves into a panel on one side, cropped in on the speaker; the photo or words take the other side |
| A section's points, a few words, or one photo, with the speaker still full size on camera | **Speaker with side panel** (`panel`) | The live shot stays full screen with the speaker on one side; a semi-transparent scrim across the other side carries a title, lines and an optional photo. Best on footage filmed with the speaker on a third, which it leaves untouched |
| Photos that deserve the whole screen, with the speaker still present | **Speaker in the corner** (`corner`) | The photo fills the frame; the speaker stays in a small window (`shape: "circle"` for one person) |
| An ask, while the speaker keeps talking | **Call-to-action** | Words beside them over the live shot |
| A person's photos under their name (a family update) | **Row** with `title` and `revealAt` | The name on top; each photo comes in on its own words |
| A number worth dwelling on | **Counter** | Counts up, settles, one small pop; brand colours, no confetti |
| Something the script talks about with no photo of it (the world, Scripture, travel, an opening shot) | **Clip** (`clip`) | A free stock video clip, full screen and muted, while the speaker keeps talking. Find and license it with `find-footage`; never use stock people as the people the ministry serves |
| "Every language / the whole world" | **Globe** (`bibleAt`) | **Work in progress:** a real globe turning; a Bible fades in on the word that names Scripture. Check its render closely before using it. |

**Never force mixed aspect ratios into one fixed card shape.** A 16:9 family
photo and a 4:3 one in identical cards means one of them gets cropped. Row sizes
each card to its own aspect at a shared height; that is the whole point of it.

---

## Size the cards to the photo count

**Fewer photos means more room — use it.** A size tuned for a 10-photo run makes
a 4-photo run look timid, and the images are the content.

Compute the card size from the count and the available area rather than
hardcoding a number:

- **Slider** — for 5–6 photos, cards can be ~40% larger than a 10-photo setting.
  Bigger cards do pan faster, but with few photos every card is still on screen
  for most of the beat, so legibility does not suffer. With 10+ photos, smaller
  cards keep more of them visible at once and each caption on screen longer.
- **Scatter** — the layout collapses to fewer grid columns as the count drops.
  Watch the tallest card: a portrait card at a large setting can run past the
  title. Cap the long edge so the tallest possible card still clears it.
- **Row** — cards share a height derived from the total width available divided
  by the sum of their aspect ratios. Two landscape photos will always be about
  half frame height; that is geometry, not a bug.

Ceiling as well as floor: two photos should not become billboards.

**Never upscale a screenshot much past its native size.** A 400px-wide UI grab
blown up to 900 goes soft and looks like a mistake. Size that beat so the grab
lands near 1:1, and let the caption carry the meaning.

---

## Captions

- Caption what the viewer cannot work out from the picture — a place, a
  language, a person's role. Not a description of what is visible.
- Credits go under the caption, smaller. Take them from wherever the source
  script records them; do not invent them, and do not guess an organisation's
  name from a filename.
- **A caption belongs to its own card and is covered by whatever lands on top
  of it.** That is correct — it is part of the photo underneath. Do **not**
  lift captions into a layer above all the cards: it stops them being buried,
  but produces something worse, a caption floating on top of a photo that
  arrived *after* it, which reads as a mislabel. This was tried and reverted.
- **Guarantee read-time with spacing, not z-order.** The real requirement is
  that a caption is fully visible long enough to read *before* the next card
  covers it. Captioned sets should therefore build no faster than ~1.8s per
  card, duration permitting. Uncaptioned sets can go quicker.
- **Pick the caption corner, don't assume it.** Every card position is known
  before rendering, so choose the corner the later-drawn cards cover *partly*
  least. Fully buried is fine; half-covered (words sliced through) looks broken.
  Hardcoding bottom-left failed as soon as a wide landscape card sat beside a
  portrait one. Use rotated card bounds — the unrotated box misjudges overlap.
- Don't over-solve it. A caption covered after it has had time to be read is
  acceptable: it belongs to the photo underneath, and a pile reads as a pile. Fix the sliced case; leave the pile alone.
- **Card borders, in EVERY layout** (scatter, slider, PhotoGallery, row, blur,
  thumbnails, end cards): put the border on a wrapper whose background matches
  the border, never on the `<Img>` and never over a dark card colour; when the
  photo fills its box, overfill it 1px. Any card that is rotated or scales in
  lands on fractional pixels and leaves a hairline of whatever is behind the
  photo: invisible on dark photos, glaring on light covers and documents. The
  overfill needs `maxWidth: "none"` or Tailwind clamps it back (gotchas §4).
  (Was fixed in scatter/slider only at first; row, blur and PhotoGallery kept
  the old style until a thumbnail with a light cover image showed the line.)
- Secondary text below ~28–30px is suspect. Check at real size.
  On a 1920x1080 frame that goes for captions, citations, subtitles and credit lines, and for a thin weight too:
  bump the size or the weight rather than leave it "technically readable" (the classic slide-deck mistake of
  small print as an afterthought). Titles and quotes go larger still. Any words that look like a grey smudge in
  a rendered still are a defect, even if nobody has said so yet.

---

## Pacing

- A beat should cover the sentence it illustrates, and hand back to the speaker
  for anything said **straight to the viewer** — a thank you, a direct ask.
  Those lines want a face, not photos.
- When a beat is a list, time each image to its own phrase rather than to a
  metronome.
- Avoid long static holds. If the build finishes with 10s of a frozen pile left,
  end the beat earlier and return to the speaker.
- Beats that abut should abut exactly — the engine then holds the outgoing beat
  underneath while the next fades in, so the presenter never flashes between two
  graphics.
- **That hold only works when both beats fill the whole frame.** If the incoming beat
  has gaps (floating cards, a collage), the outgoing beat shows through them for the
  whole fade: a ghost of the last scene. If the outgoing one has gaps and the incoming
  one is full-frame, the half-faded photo washes over everything as a haze. Between a
  beat with gaps and a full-frame one, use a plain hard cut. When building a new beat
  or transition, treat "fills the frame or not" as a property from the start.
- **End several layers together with one shared scrim**, not with separate fades tuned
  to match. Fades with identical timing still look out of step when each one reveals
  something different underneath. Once one covering layer is fully opaque, nothing
  else needs to stay in sync (the engine's closing scrim works this way).
- **Inside a time-shifted `<Sequence>`, frame numbers are local** (0 is that
  Sequence's start). Convert any absolute time computed elsewhere before using it
  there; mixing the two never errors, it just shifts a fade or cut by the offset.
- **Check fades by measuring rendered frames** (brightness across the fade), not by
  re-deriving the maths. A fade that was "proved" correct on paper still measured
  about 30 points of brightness wrong at its midpoint.

---

## Opening — the thumbnail, then the two of you

A title over the footage's frozen first frame is a long time to look at people standing still. Open with
`{ kind: "opening", style: "thumbnail", ... }`: the YouTube thumbnail's design (project.json `thumbnail`), its type
rising in, held about 3 seconds so it can be read, then a 0.7s dissolve to the footage's first frame (both
smiling), a 0.3s freeze, and the footage. Set `titleCardSeconds` to about 4.5. The cut footage should start about
1 second before the first word, so the viewer sees a smile before the talking. The default style (`"still"`) keeps
the title over the frozen frame, for a video with no thumbnail photo.

## Headings — label every main section

A viewer who joins late, or whose attention drifts, needs to know where they
are. **Put a short heading in the upper-left as the speaker introduces each main
section**, timed to the words that announce it.

One per section, not per paragraph. For a personal update that is typically:

| Section | Heading | Subtitle |
|---|---|---|
| Opening | the presenters' names | their organisation |
| Each life/work section | the section name | an optional detail |
| A person taking over a section | that person's name | their role |
| A named capability or theme | the theme, with the energy of the script | — |
| The ask | "Get Involved" or similar | — |

**Give each speaker a name plate when they take over.** If two people trade
sections, the handover is invisible to a viewer who does not know them. A name
plate on each — same treatment, same position — makes the structure obvious.

**Write headings in the script's own voice.** If the narration is enthusiastic
("this is a very exciting time!"), the heading can carry an exclamation mark.
Do not flatten it into a filing label.

### Other overlay text worth adding

Beyond headings, add text when **a spoken idea has a shape the ear misses**:

- **A before/after** — "used to take weeks, now days" is far stronger seen than
  heard. Land each left-hand term as it is spoken, then pay off the right column
  on the answering phrase.
- **A short list the speaker rattles off** — two or three bullets, so the list
  registers as a list.
- **A direct ask** — the words on screen while they say them.
- **A number or milestone** worth dwelling on.
- **A thank-you or blessing** — a moment, not information. Keep it to the words
  themselves and drop any explanatory subtext; it is punctuation. The `thankyou`
  beat's `style: "bubble"` draws the words alone in big rounded letters filled with
  the brand gradient (Fredoka); the default is the words on a gradient panel.

**"Colourful" means the brand's own colours, turned up.** When a script asks for something
colourful, bright or festive (a thank-you, a counter, a celebration), build the range from
the project's brand colours: a gradient between two of them, brighter tints of the same
hues. Never a rainbow or a social-media-template gradient, and no confetti or loose dots:
keep the festive energy in the gradient and the type, so the beat still belongs to the
same video.

Do not caption what the speaker is already saying plainly. Overlay text is for
structure and emphasis, not subtitles.

## Read-time — check it, do not assume

**Every element must be at full opacity long enough to read**, and staged
elements are where this goes wrong: the last item to appear inherits whatever
time is left, which is often almost none.

Work it out explicitly for the *last* element in any staged beat:

```
full-opacity time = (beat end - fade-out) - (element delay + fade-in)
```

Rough minimums: **1.5s** for two or three words, **3s** for a short line, **4s+**
for a line plus sub-items. If the last element falls short, extend the beat —
an overlay may hold past the sentence it illustrates, since the speaker stays
on screen underneath.

**Readable beats snappy.** When a beat carries words the viewer must read (a title, a
caption, a number), hold it longer than feels just enough, and treat a review note that
read time is tight as a defect to fix. When you lengthen a hold, extend it to the next
natural cut point (a word boundary in the transcript) rather than to an arbitrary number.

Two overlays must never share the screen. Check every pair of overlay beats for
overlapping time ranges; they occupy the same corner and will collide.

## Words over the live shot

Sometimes the speaker should stay on camera while words appear beside them — a
name plate, a role, a short list, a before/after, an ask. These are **overlays**,
not beats that cover the frame, and they need different handling:

- The presenter must stay **sharp**. Exclude overlays from whatever "blur the
  footage while a graphic covers it" rule the engine applies.
- They must not take part in the abut-and-hold crossfade logic, which only works
  between two beats that both fill the frame.
- **Derive the scrim from the type box.** A panel rectangle and a text box kept
  in sync by hand drift apart, and nothing warns you. Author the type's origin,
  then grow the panel out of it by the padding.
- **A blurred panel's edge is a ramp, not a line.** A rectangle drawn to X is
  only fully opaque from about X + blur-radius inwards, so padding has to be
  written as *the solid padding you want, plus the blur radius*. Headings here
  had 46px nominal padding against a 26px blur — about 20px of real backing, so
  the first letter of every heading sat on the fade. Aim for roughly one
  title-size of **solid** padding (60px for 58px type).
- **Keep overlay type inside the 5% title-safe area** (96px at 1920). It is easy
  to end up at 3–4% by measuring the panel's margin instead of the type's.
- **Size the panel to the longest line**, not to a fixed slab — but estimate
  generously. An average glyph advance underestimates a short word of wide
  letters badly: "Possible!" measured 0.645em per character against an average
  of 0.44, and a panel sized on the average ended 5px past its last letter.
- **Size the scrim to the type box, not centred on it.** A radial gradient
  centred on a block of text puts the text out at its own edge, where it has
  faded to almost nothing — the words end up on bare background with no backing
  at all. A soft-edged rectangle covering the text box plus padding is both
  more legible and easier to keep off a face. Verify by measuring: the scrim
  area should be clearly darker than the same height elsewhere in frame, and
  each face should measure within a couple of points of a control frame taken
  just after the overlay ends.
- **Measure padding by differencing against a control frame**, not by colour
  tests on the overlay frame alone. Bright sky and pale foliage pass any "is
  this white?" test and will report type extending to the edge of your search
  box. Against a control of the same locked-off shot, the type is what got much
  *brighter* and the scrim is what got much *darker* — which separates them
  cleanly. Keep the sampled region clear of anyone who moves between the two
  frames, or their motion contaminates the result.
- Time sub-elements to the words. A before/after should land its left column as
  each term is spoken and pay off the right column on the answering phrase,
  rather than appearing all at once.

## Anything placed near a person — measure

Position graphics against a **rendered frame**, by measuring real pixel
boundaries, never by eyeballing coordinates or assuming where someone stands.
Find where the nearest face actually begins and set the element — and any scrim
behind it — to stop short of it. A gradient that reaches a face dulls and tints
it, and that reads as a bad edit rather than a design choice.

Check compositional problems unprompted: an element dead-centred against a face,
a caption tangent to someone's head, a scrim crushing dark clothing to black.

**Centre text in the space it has, by eye.** Words over a photo sit visually
centred in the empty space they occupy, not at a fixed default spot. For a heading
above people, that space runs from the top of the frame to the top of the nearest
heads: measure the head line, then set `top` so the letters' middle (not the line
box) lands halfway. A heading at the default height over a group photo floats too
close to the heads and leaves dead space above.

**Keep a title next to what it names.** A photo row's title sits just above its
photos, and the two are centred together (the Row beat does this). A title pinned
to the top of the frame over short, wide photos leaves a gap that reads as two
unrelated things.

### Setting `overlaySafeArea`

Headings, before/after rows and the call to action all draw in the upper left,
inside the project's `overlaySafeArea` (`right`, `bottom` in frame pixels). The
default — x < 960, y < 410 — suits two people standing right of centre with
space above them. **It is not right for every shot, so measure it once per
video:**

1. `npm run still -- <project> <seconds>` at two or three points across the
   video, including the moment people are highest or furthest left in frame.
2. Find the leftmost x and topmost y where any person begins (hair counts).
3. Set `right` and `bottom` 20–40px short of those, so the scrim's soft edge
   stops before it reaches anyone. `right` caps how wide a panel can grow.
   `bottom` is a check, not a limit: the overlay layouts are fixed to the top
   ~410px, so **if your measured `bottom` is smaller than 410, the overlays will
   reach someone** — use full-frame beats for that video instead.
4. Render a frame with each overlay type and check it, as in the review skill.

With a locked-off camera one measurement holds for the whole video. If the
shot leaves no clear upper-left area at all — someone framed top-left — the
overlay beats are the wrong choice for that video; use full-frame beats there
instead.

---

## Layouts that keep the speaker on screen (`beside`, `corner`, `panel`)

These are not overlays and not ordinary photo beats. The panel **starts as the whole live shot** and shrinks
into place while cropping in on the speaker, then grows back at the end, so the speaker never blinks out.

- **Leave the live shot before and after them.** Don't butt one against another graphic: it would cut from that
  graphic to the full live shot for an instant. Half a second of plain footage either side is enough.
- **`beside` takes photos, words, or both.** With photos, the speaker panel and the photo are two cells of one
  grid: same top, same height, caption underneath (a landscape photo is cropped a little to fill its cell; a portrait
  is shown whole). Several photos take turns in that cell (`showAt`); `title` and `lines` are a
  heading and a short list (each line arriving at `linesAt`). Words alone are set larger. Use words when there is
  no good photo: "You are helping through your: Prayers / Financial partnership".
- **`side`** puts the speaker on the left (default) or right. Put them on the side they already stand on.
- **`corner`** defaults to the bottom right; the caption moves to the other side by itself.

### Speaker with side panel (`panel`)

The live shot is never shrunk or framed: it stays full screen, with the speaker on the third line and a semi-transparent
scrim across the other side. On the scrim: `title`, `subtitle` (accent colour), `lines` (each arriving at
`linesAt`, seconds from the beat's start) and, optionally, `photos` (shown whole, one at a time, at `showAt`).

- **Filmed for it, it changes nothing.** When the middle of the `speaker` box is already within 40% of the width
  from their side, the footage is left exactly as shot and only the scrim slides in. This is the look to ask for
  when someone films: the speaker on the left third, empty wall or background on the right.
- **Filmed centred, it reframes.** The shot pans and zooms to put the middle of the box on the third line, up to
  `zoom` (default 1.5). A tight one-person box works well; a wide two-person box zooms in a lot and still reaches
  under the scrim (the scrim's soft edge makes a shoulder under it acceptable; a face is not). Render a still
  and look. Lower `zoom` for low-resolution footage: 1.5x of 1080p is soft.
- **`side`** is the speaker's side: `"left"` (default) or `"right"`. Put them on the side they already sit on.
- **`scrimFrom`** is where the scrim begins, as a fraction of the width from the speaker's side. By default it starts
  just past the speaker box, between 0.5 and 0.62, so a generous box gives a narrower column of words. The words
  column is the scrim minus 80px each side: at 0.62 that is about 570px, enough for a short title and 3 or 4 short
  lines. `scrimOpacity` (default 0.68) and `blur` (px, default 0; 12 to 20 frosts busy backgrounds) change its look.
- **Back-to-back `panel` beats on the same side join:** the framing and scrim hold, and only the words change
  (out over the last 0.4s of one, in over the first 0.4s of the next). Use that for a section with several points
  or a photo after a list, instead of one long beat. Keep `speaker`, `zoom` and `scrimFrom` the same across a run,
  or the framing jumps at the join.
- **Leave the live shot before and after a run**, as for `beside`: the move in and out is the transition.

### Setting `speaker`

All three crop or reframe the footage to project.json `"speaker"`: a box around the head and shoulders that must stay in view, as
fractions of the footage frame (`x`, `y` of its top-left corner, then `w`, `h`). **Measure it once per video**, on
a still (`npm run still -- <project> <seconds>`): for one person, shoulder to shoulder and from just above the
hair to mid-chest; for two people standing together, around both. The example's two-person shot is
`{ "x": 0.13, "y": 0.1, "w": 0.74, "h": 0.9 }`.

- The panel takes its shape from the box: one person gives a tall panel, two people a wider one (never wider than
  5:4 in `beside`, so the other half stays large; the sides of a wide box are cropped a little).
- When only one of two speakers is talking, give that beat its own `speaker` box around that person.
- Then render a frame of each (`npm run still`) and look: no cut-off chin or forehead, nobody half in frame.

---

## People other than the speakers

If an image shows identifiable people who are not the presenters or their
immediate family, **ask whether there is permission before using it** — do not
use it and mention it afterwards. Screenshots of internal meetings or team calls
are the clearest case. An organisation's own published field photos, credited,
are fine.

## Heading options

The `heading` beat takes, besides `title`, `subtitle` and `bullets`:

- `titleSize` (default 72 with any of these options; reviewers asked for headings larger than the old 58).
- `align: "right"` for the upper right: over a photo whose people sit on the left, for example.
- `size`: every line the same size, no bullet dots, for a few words laid over a photo ("Support / Training /
  Partnership" at 96px). They can cover an unimportant part of the photo.
- `bulletsAt`: when each bullet arrives, in seconds from the beat's start, so each lands on its own words
  ("Monthly Partner" on "monthly financial partner"). The panel grows as lines arrive, never sitting half empty.
- `logo` (+ `logoAt`): an organisation's logo under the plate; `logoInline` puts it at the end of the subtitle line
  ("Missionaries with [logo]"), which costs no height.
- `top`: the type's top edge. When the speakers' heads come high in the frame, move it up (70 rather than 120) and
  shrink `titleSize`/`bulletSize` until the panel's soft edge stops above the highest head. Measure, don't guess.

List heading beats **after** the photo beats in `beats.ts`: they then draw on top of a photo when they overlap one,
and they never sit between two photo beats that should abut.

## Building a beat that doesn't exist yet

When a script asks for something no beat does (a counter, a globe, a map), build it as a reusable beat in
`src/components/`, add it to `beatTypes.ts` and this table, and draw a sketch of it on the storyboard first. If it
needs an outside library (an npm package, map data, an icon set), **name it to the person first**: what it is, its
licence, and why it is needed, and wait for a yes. If they are away, ask it as a question on the storyboard or review
page (`questions`, in the scene it is about) that they can say no to. Prefer small, well-known, permissively licensed (MIT, ISC, BSD) packages, and pin exact versions.
