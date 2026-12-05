# Ministry Video Toolkit

Turn a talking-head recording and a written script into a finished ministry
update video: photos, headings and lists timed to your words, a music score, a
closing frame with your photo, web address and QR code, and a YouTube
thumbnail.

**Watch an example:** [Ministry Update: September 2026](https://vimeo.com/1247402795/8ba2696695)
(3:37), made with this toolkit.

It is built for missionaries and ministry staff, and was made for Wycliffe and
SIL ministry updates, but nothing in it is tied to one organisation or one
video. The editing judgement (where to cut, how long text must stay up, how to
keep graphics off people's faces) is written down in [skills](#the-skills) so
the result comes out the same way every time.

![Moments from the example video](docs/images/example-beats.jpg)

*The example: a real, published ministry update, made with this toolkit. Its
footage, photos, script and beat plan are all included, so your first render
reproduces it, and you can see exactly how each moment was built. See
[examples/example-script.md](examples/example-script.md) for the script it was
made from.*

## Your first video, in five steps

1. **Write the script** in Notion or a Google Doc, with each picture placed just
   before the words it goes with. Copy an example to start from:
   [Google Doc](https://docs.google.com/document/d/1RFjGvLaoVUiRRCxXqygLKeXyG2Z3Z6iu3jb3BUuei00/copy)
   (opens a "Make a copy" prompt) or
   [Notion page](https://ltuse.notion.site/Example-ministry-update-script-41a598a5fd4081b5b0e3d442c76bef91)
   (use Duplicate). Want a certain layout? Write it in square brackets above
   the pictures, like `[Grid: Scripture dedications]` or `[Map]`; the layouts
   are listed under "Beats" below. Or leave it to Claude.
2. **Record yourself** talking to the camera, reading your script. Don't worry
   about pauses or false starts: Claude trims them.
3. **Approve the storyboard.** Give Claude the recording and the script link.
   Claude makes a page showing every scene with its words and pictures; change
   anything there, then tell Claude it's ready. If the script doesn't say how to show the
   pictures, Claude chooses a layout for each scene, and the **Layout** button
   on that scene lets you pick another.
4. **Review the video.** Claude renders it and makes a review page. Leave notes
   on any scene until it looks right.
5. **Finish it.** Claude renders the final video, its YouTube thumbnail and a captions file (`.vtt` and `.srt`).
   Along the way it offers what usually comes next: music timed to the video,
   headings and names on screen, an end frame with a QR code, and touching up
   washed-out photos.

---

## Get started

**[SETUP.md](SETUP.md)** walks you through installing everything and rendering
the example video. Allow about an hour, most of it waiting for installs, the
example's download and its first render.

When it's installed, a welcome page opens with the steps above. Already set up?
Open Claude Code in the toolkit folder and say what you'd like. Not sure what to
do next? Just ask Claude.

---

## Two ways to use it

**With Claude Code (recommended).** Open Claude Code in this folder and
describe what you want: *"Here's my recording and my Notion script (or Google Doc). Make the
video."* The skills in `.claude/skills/` tell Claude how to trim the footage,
plan the graphics, build the closing frame, render, and check the result for
the problems renders actually have.

**By hand.** Everything is plain files and npm commands. The steps are below;
the skills are worth reading either way, because they explain *why*.

---

## What it can make

Each piece of a video is a **beat**: a graphic that appears for a stretch of
the recording.

| Beat | What it looks like | Use it for |
|---|---|---|
| Title card (`opening`) | The footage's first frame, frozen, with your title over it. Then the picture starts moving | Opening |
| Heading (`heading`) | A short label upper left (or right), over the live shot or a photo, with an optional subtitle, logo, or bullet list whose lines arrive on their own words | Naming each section or speaker; a few words over a photo |
| Takeover (`cover`) | One photo, full screen, slowly zooming | A landscape photo worth the whole frame |
| Video clip (`clip`) | A free stock video clip, full screen and silent, while you keep talking | A moment with no photos: the whole world, Scripture, travel, an opening shot (see [docs/finding-video.md](docs/finding-video.md)) |
| Whole photo (`blur`) | The photo shown complete over a blurred copy of itself | Portraits, or anything with words on it that must not be cropped |
| Row (`row`) | 2 to 4 images side by side, each at its own shape, with an optional title above; each can come in on its own words | Comparing things, such as screenshots; a person's photos under their name |
| Counter (`counter`) | A number counting up, with a label | A milestone worth dwelling on ("600 projects started") |
| Globe (`globe`) | **Work in progress.** A turning globe; a Bible fades in on a chosen word | "Every language in the world" (a stock clip of a real globe usually looks better for now) |
| Slider (`slider`) | Cards drifting across the screen | A run of 5 to 10 captioned photos |
| Scatter (`scatter`) | Photos dropping onto a pile, one at a time | A list you read out, each photo on its own phrase |
| Grid (`grid`) | 4 to 9 photos in neat rows, arriving one by one | A set you talk about as a whole |
| One at a time (`onebyone`) | Each photo fills the screen in turn | A story told photo by photo |
| Stack (`stack`) | Large photos landing on one pile | "And another, and another" |
| Feature (`feature`) | One large photo, the others small beside it; the large one changes | 3 to 6 photos that each get a sentence |
| Before and after photos (`beforeafter`) | Two photos; a line wipes from one to the other | Then and now |
| On a map (`map`) | Each photo pops up joined to its place on a map | Photos from named places |
| Beside the speaker (`beside`) | You move to one side of the screen; a photo or a few words take the other | Keeping your face on screen with a photo, a thank-you or the ask |
| Speaker with side panel (`panel`) | You stay full size on one side of the screen; a soft see-through panel across the other side carries words or a photo | Section points and short lists while you keep talking; best if you film yourself on the left or right third |
| Speaker in the corner (`corner`) | The photo fills the screen; you stay in a small window | Photos that deserve the whole screen while you talk |
| Before / after (`compare`) | Two columns, each side appearing on its own word | "Used to take weeks, now days" |
| Thank you (`thankyou`) | A small brand-coloured card beside you | A moment, not information |
| Call to action (`quote`) | Your ask, beside you, over the live shot | The ask, while you keep talking |
| Partner frame (`ending`) | Photo, name, web address and QR code | The close, held long enough to scan |
| Thumbnail | A separate 1280×720 image | YouTube |

[examples/example-script.md](examples/example-script.md) is the example
video's real script, with a note under each part saying which beat it became,
and a list of what was added while editing.

---

## Making your own video

From the `remotion/` folder:

1. **Start a project.** `npm run new -- my-video` copies the example into
   `src/projects/my-video/`. The folder name is also its name in the Studio and
   in every command. It starts with the example's footage, photos and beat plan,
   plus placeholder titles and end frame, so it renders straight away and you
   can replace things one at a time. Your project folders are git-ignored, so
   your video's details stay on your computer.
2. **Point it at your recording.** In `src/projects/my-video/project.json`, set
   `footagePrep.source` to your camera file (or a list of files, if it was
   recorded in parts; segments are then `[part, in, out]`), and list the `segments` to keep
   (the `footage-prep` skill explains how to choose them). A relative path is
   read from the `remotion/` folder; in JSON, write Windows paths with forward
   slashes (`"C:/Videos/update.mp4"`). Then: `npm run footage -- my-video`
3. **Get a transcript.** `npm run transcribe -- my-video` writes word-by-word
   timings, so graphics can land on the right words. It needs a Whisper API key
   ([SETUP.md](SETUP.md#optional-a-transcription-key)).
4. **Storyboard it, then plan the beats.** The `storyboard` skill makes a page
   where each scene shows its words with a mock-up of the screen; once it is
   approved, its `export_photos.py` writes the cropped photos the video uses.
   Then edit `beats.ts`: which graphic appears, and when. Times
   are seconds into your **footage**, read off the transcript. (`npm run still`
   takes seconds into the finished video instead, and prints both.)
5. **Set the titles and end frame.** `titleCard` and `thumbnail` in
   `project.json`; your photo, name, web address and QR code in `partner.ts`.
6. **Measure where you are standing.** Set `overlaySafeArea` in `project.json`
   so headings never darken anyone's face (the `beat-library` skill explains
   how).
7. **Preview, render, check.** `npm run studio`, then
   `npm run render -- my-video`, then go through the `review` skill, then
   send it for review on a `review-page` (the script itself is approved earlier,
   on a `storyboard` page).
8. **Make the thumbnail.** `npm run still -- my-video thumbnail` writes
   `out/my-video-Thumbnail.png`. Save it next to the finished video.

**Where your files go** (all git-ignored, so nothing private ends up in the
repository):

| What | Where | Referred to as |
|---|---|---|
| Photos | `remotion/public/images/my-video/` | `images/my-video/photo.jpg` in `beats.ts` |
| Music | `remotion/public/audio/` | `"music": { "src": "audio/my-music.m4a" }` in `project.json`. See [docs/finding-music.md](docs/finding-music.md) for free music you're allowed to use, or, with your own ElevenLabs key, make timed music with `npm run music` (the `music` skill) |
| Video clips | `remotion/public/clips/` | `clips/k010.mp4` in `beats.ts`; Claude fetches them there with their licence record, `clip-licenses.csv` |
| Cut footage, title still | `remotion/public/base/` | written by `npm run footage` |
| Renders and stills | `remotion/out/` | |

A new project starts out using the example's photos and stand-in music, so
replace those paths as you add your own. To hear a music change without
rendering any frames: `npm run render -- my-video --audio-only` writes
`out/my-video-mix.wav`.

**Photos.** Use your own ministry photos, or photos from related work (a Bible
dedication, a colleague's photos) with the owner's OK and a credit: put them in
your script, or add them on the storyboard with **+ Add a photo**. For a scene with no photo at all, Claude can
search Pixabay for free photos (with the same free key as video clips) and give
you a page to choose on; each one is saved with its credit and licence.

*For SIL/Wycliffe staff:* if the "People with Bibles" photo folder
(SIL Google Drive) is on your computer, through Google Drive for desktop or a
download, the storyboard and review pages also offer those photos under
**+ Add a photo**, with each caption and credit filled in. They are cleared for
SIL/Wycliffe partnership videos only. Kept somewhere unusual? Add a line
`SHARED_PHOTOS=<folder>` to `remotion/.env`.

**Keeping your own project under version control.** Project folders are
git-ignored here so nobody's video ends up in the shared toolkit. To track a
video in your own repository, keep it in a separate repo and copy or link its
folder into `src/projects/`, or, in your own fork, add a line like
`!remotion/src/projects/my-video/` to `.gitignore`. Leave photos and footage
out either way; they belong with the video files, not in git.

---

## Commands

All run from `remotion/`. `<project>` is a folder name under `src/projects/`.

| Command | What it does |
|---|---|
| `npm run doctor` | Checks your tools and every project, and says how to fix anything missing |
| `npm run new -- <name>` | Starts a new project from the example |
| `npm run example:media` | Downloads the example video's footage and photos (about 80 MB). Its music isn't included (the licence doesn't allow sharing the file), so a quiet stand-in plays instead |
| `npm run footage -- <project>` | Cuts the recording, writes the title-card still, records the real length |
| `npm run transcribe -- <project>` | Word-level transcript of the footage |
| `npm run captions -- <project>` | Captions for the finished video: `out/<project>.en.vtt` (Vimeo, YouTube) and `.srt` (Facebook, editors), timed to the video from the transcript. Read it once against your script |
| `npm run studio` | Preview in the browser: scrub, inspect, no rendering |
| `npm run still -- <project> <thumbnail\|endframe\|seconds> [file]` | Render one frame to a PNG |
| `npm run render -- <project> [file]` | Render the finished mp4 (frames are kept in `out/frames-<id>/` for `--skip-frames`; delete them when done) |
| `npm run typecheck` | Check the TypeScript |

> **Use `npm run render`, not `npx remotion render`.** On Windows machines with
> Smart App Control turned on, Remotion's own encoder is blocked and the render
> fails with no explanation. The render script uses your installed ffmpeg
> instead and works everywhere. See [docs/gotchas.md](docs/gotchas.md).

---

## The skills

In `.claude/skills/`. Claude Code reads them automatically when it is opened in
this folder; they are also plain Markdown, worth reading yourself.

| Skill | Covers |
|---|---|
| `footage-prep` | Trimming the opening hold and teleprompter pauses; where it is safe to cut |
| `storyboard` | The storyboard page a reviewer approves before filming or rendering: a picture beside each shot's lines, editable wording, notes, changes marked |
| `script-to-beats` | Turning a script with images (Notion page or Google Doc) into a timed beat plan |
| `photo-touchup` | Fixing washed-out photos gently, with a before / after page to choose from before anything is replaced |
| `find-footage` | Free stock video clips and photos you're allowed to use (Coverr, Mixkit, Pixabay): a page of previews to choose from, then the full-size files with a licence record |
| `beat-library` | Which beat suits which content, card sizes, headings, read time, keeping text off faces |
| `partner-frame` | The closing frame: cropping the photo, checking the QR code, contrast |
| `music` | Optional, with your own ElevenLabs key: music made for the video, changing style exactly at its big moments |
| `find-music` | Free music you're allowed to use (Mixkit, Incompetech, ccMixter): a page to listen to each track, alone or under your own voice, and choose, then the files with a licence record and credit lines |
| `render` | Rendering and the audio mix |
| `review` | Checking a render: flashes at cuts, audio clicks, sync, legibility, QR scanning |
| `review-page` | The page a reviewer watches a version on: notes per sentence, notes pinned to a spot on the picture, what changed, Looks good |
| `thumbnail` | The YouTube thumbnail |
| `description` | The YouTube or Vimeo description: chapters from the storyboard's sections, a short "in this video" block kept apart from your general ministry block and links, photo credits last |

[docs/finding-music.md](docs/finding-music.md) covers free places to get music
and what their licences allow; [docs/finding-video.md](docs/finding-video.md)
does the same for video clips.

[docs/gotchas.md](docs/gotchas.md) lists four bugs that produce a wrong video
with no error message. Read it once.

---

## Layout

```
.claude/skills/        the editing judgement
docs/                  gotchas, images for this README
examples/              an example script
remotion/
  scripts/             the npm commands above
  src/lib/             the beat engine, project config, brand colours, fonts
  src/components/      one file per beat type
  src/projects/        one folder per video, found automatically; only _example is tracked
  public/_example/     placeholders for new projects; the example's media downloads to media/
  public/fonts/        Alegreya, Poppins and Fredoka, with their licences
  public/brand/        organisation assets
```

Each video's recording, photos and renders stay out of the repository
(`public/base/`, `public/images/`, `public/audio/` and `out/` are git-ignored).

---

## Licences

- **This toolkit's own code and docs:** MIT: see [LICENSE](LICENSE).
- **Remotion**, the video framework this is built on, has its own licence. It is
  free for individuals, for non-profit organisations, and for companies of up
  to three people; larger for-profit companies need a company licence. Check
  [remotion.dev/license](https://www.remotion.dev/license) for your situation.
- **Fonts:** Alegreya, Poppins and Fredoka are under the SIL Open Font License; the
  licence texts are in `remotion/public/fonts/`.
- **The example's footage and photos** are a real video's, not covered by the
  MIT licence. See [examples/MEDIA-NOTICE.md](examples/MEDIA-NOTICE.md).
- **Logos** in `remotion/public/brand/` belong to their organisations. Use them
  only as those organisations' brand guidelines allow.
