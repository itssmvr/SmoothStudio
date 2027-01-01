# SmoothStudio online content (OTA templates, tunes & special days)

This folder lets new **templates**, **tunes** and **special days** reach the
app **without a new IPA build**. The app reads

```
https://raw.githubusercontent.com/itssmvr/SmoothStudio/main/content/manifest.json
```

once a day on its own (and whenever “Check for New Templates” is tapped in
the About & Updates card), downloads what is new, verifies it, and caches it
on the phone. Offline, built-in content plus everything already downloaded
keeps working.

## Files

| File | What it is |
|---|---|
| `manifest.json` | The index. Schema/content versions + references (file, sha256, size, version) to everything else. |
| `templates.json` | Template definitions, in the app’s My Templates (custom template) JSON format. |
| `special-days.json` | Extra special days for the daily special-day calendar. |
| `tunes/` | Downloadable tune audio files (`.m4a` only). |

## Golden rules (read before publishing)

1. **Every publish = bump `contentVersion`** in `manifest.json` by 1.
   The app never downgrades, and an equal/lower version will not bring
   new items (it only repairs missing files).
2. **Changed item = bump that item’s `version`** (template item, special
   day item, tune entry, and the `version` of the file reference in the
   manifest when that file changes).
3. **sha256 + size in the manifest must match the real file bytes.**
   The app checks both before installing; a mismatch is rejected and the
   old copy is kept. Recompute them after *every* edit (commands below).
4. **Ids are forever.** Never reuse an id for a different template/tune/day.
   Ids: lowercase letters, numbers, `-`, `_` only (max 64 chars).
5. **Publishing only adds.** Removing an item from these files does *not*
   remove it from phones that already downloaded it, and OTA content can
   never replace a built-in template/tune/special day or the user’s own
   My Templates (built-in / user copy wins on an id clash). To fix a
   mistake, publish a corrected item with a higher `version`.
6. **Copyright-free only.** Templates, text and tunes must be original /
   free to use — same rule as the bundled content. No copied designs,
   stock assets or commercial music.
7. Keep files small: templates.json ≤ 2 MB, special-days.json ≤ 1 MB,
   each tune ≤ 12 MB (a 30–60 second loop at ~128 kbps is plenty).

## Add / change a template

Edit `templates.json`. Each entry is `{ "version": N, "template": { … } }`
where `template` uses the My Templates format. Only `id`, `name`,
`headline` and `sceneLines` are required; the rest have sensible defaults.

```json
{
  "version": 1,
  "template": {
    "id": "ota-swachh-school-drive",
    "name": "Swachh School Drive",
    "subtitle": "Cleanliness drive • New online template",
    "hindiHeadline": "स्वच्छ विद्यालय अभियान",
    "headline": "Swachh School, Sundar School",
    "sceneLines": ["Clean Campus, Healthy Students",
                   "Use Dustbins, Keep Classes Neat",
                   "Plant Trees, Save Water",
                   "Together We Keep Our School Shining"],
    "group": "School Events",
    "isBirthday": false,
    "icon": "leaf.fill",
    "colorAHex": "0B5D3B",
    "colorBHex": "2E9E5B",
    "designVariantRaw": "wave-modern",
    "footerStyleNumber": 1,
    "musicTrackID": "rise-and-shine"
  }
}
```

Field notes:

- `group` decides the gallery chip: `School Events`, `Festival`,
  `Birthday`, `Admission`, `Results`, `Greetings`, `Premium Promo`,
  `Educational`, `Trendy Reels`, `Poster Videos` (anything else still
  shows under All / School).
- `icon` is an SF Symbol name, e.g. `sparkles`, `trophy.fill`, `leaf.fill`.
- `colorAHex` / `colorBHex`: 6-digit hex without `#`.
- `designVariantRaw`: one of `royal-blue-gold`, `festive-burst`,
  `minimal-white`, `dark-premium`, `ribbon-poster`, `arch-frame`,
  `wave-modern`, `confetti-party`, `cinematic-promo`, `corporate-promo`,
  `kids-colour-promo`, `elegant-gold-promo`, `dynamic-sports-promo`,
  `swiss-minimal-promo`, `educational-pastel`, `beat-pop-reel`,
  `neon-glow-reel`, `retro-vhs-reel`, `film-strip-reel`, `bold-poster-video`.
- `musicTrackID`: a bundled tune id (e.g. `school-anthem`,
  `birthday-party-pop`, `festive`, `diwali-glow`, `topper-shine`) or the
  id of a tune published below. Unknown ids fall back to auto-matched music.
- `isBirthday: true` makes it ask for child name/age instead of school details.
- Optional extras from the custom-template format (`personName`,
  `className`, `ageText`, `dateText`, `timeText`, `venueText`,
  `phoneText`, `aspectRaw`, `languageText`, `useLogo`, `useBuilding`,
  `photoCountHint`, `eventName`, `createdAt` as seconds since 2001-01-01)
  may be included; a template copied from the app’s
  `Documents/CustomTemplates/custom-templates.json` also works as-is.

Then update the manifest: bump `contentVersion`, bump
`templates.version`, and set `templates.sha256` / `templates.size` to the
new file’s values (commands below).

## Add / change a tune

1. Put the audio file in `tunes/`, e.g. `tunes/morning-bells.m4a`
   (`.m4a` only, original/copyright-free instrumental).
2. Add an entry to the `tunes` array in `manifest.json`:

```json
{
  "id": "morning-bells",
  "title": "Morning Bells",
  "file": "tunes/morning-bells.m4a",
  "sha256": "<sha256 of the .m4a file>",
  "size": 123456,
  "version": 1,
  "mood": "Soft school-morning bells",
  "icon": "bell.fill",
  "bpm": 90,
  "group": "New Tunes"
}
```

`mood`, `icon`, `bpm` and `group` are optional (`group` is the music
picker section; default “New Tunes”). To replace a tune’s audio, upload
the new file, bump its `version`, and update `sha256`/`size`.
Bump `contentVersion` as always. The tune then appears in every
template’s music picker, and templates can reference it via
`musicTrackID`.

## Add / change a special day

Edit `special-days.json`. Each entry is `{ "version": N, "day": { … } }`:

```json
{
  "version": 1,
  "day": {
    "id": "world-hindi-day",
    "name": "World Hindi Day",
    "hindiName": "विश्व हिंदी दिवस",
    "icon": "textformat",
    "theme": "culture",
    "rule": { "type": "fixed", "month": 1, "day": 10 },
    "greeting": "Happy World Hindi Day",
    "hindiGreeting": "विश्व हिंदी दिवस की शुभकामनाएँ",
    "lines": ["Hindi Connects Hearts Across the World",
              "Our Language, Our Pride"]
  }
}
```

- `theme`: `national`, `festival`, `education`, `environment`, `health`,
  `culture`, `gratitude`, `sports` or `celebration` (colours + auto music).
- `rule.type`:
  - `fixed` — same `month`/`day` every year.
  - `nthWeekday` — e.g. Mother’s Day: `{ "type": "nthWeekday", "month": 5,
    "weekday": 1, "ordinal": 2 }` (weekday 1 = Sunday … 7 = Saturday).
  - `dated` — festival dates per year:
    `{ "type": "dated", "dates": [ { "year": 2029, "month": 10, "day": 26 } ] }`.
    Add future years here to extend festival coverage beyond the built-in
    calendar — use a new id (built-in ids cannot be overridden).
- `greeting` / `hindiGreeting` / `lines` are optional; sensible defaults
  are generated from the name and theme.

Then bump `contentVersion`, `specialDays.version`, and refresh
`specialDays.sha256` / `specialDays.size` in the manifest.

## Compute sha256 + size (after every file edit)

```sh
# macOS / Linux, from inside the content/ folder:
shasum -a 256 templates.json        # -> sha256 value
wc -c < templates.json              # -> size value (bytes)
```

Or all at once with Python:

```sh
python3 - <<'PY'
import hashlib, pathlib
for name in ["templates.json", "special-days.json"]:
    data = pathlib.Path(name).read_bytes()
    print(name, hashlib.sha256(data).hexdigest(), len(data))
PY
```

## Publish checklist

1. Edit the content file(s) / add the tune file.
2. Validate JSON: `python3 -m json.tool manifest.json` (and the others).
3. Bump item `version`(s), file-reference `version`(s) and
   `contentVersion` in `manifest.json`.
4. Refresh every changed `sha256` + `size` in `manifest.json`.
5. Commit and push to `main`. (GitHub’s raw CDN can take a few minutes
   to serve the new manifest.)
6. On the phone: About & Updates → “Check for New Templates”. The card
   shows the online content version, counts and last-checked time.
   New templates appear in AI Templates, new tunes in the music picker,
   new special days in Today’s Special / upcoming days.

## Troubleshooting

- **“Some content could not be downloaded or did not pass its safety
  check”** — sha256/size in the manifest do not match the file, the file
  path is wrong, or the JSON is invalid. Fix and republish (bump
  `contentVersion` again).
- **Nothing new arrives** — `contentVersion` was not bumped, the push is
  not on `main` yet, or the raw CDN is still serving the old manifest;
  wait a few minutes and tap Check again.
- **A template shows but with default colours/music** — check
  `colorAHex`/`colorBHex` (6 hex digits, no `#`), `designVariantRaw`
  spelling, and that `musicTrackID` is a real bundled/OTA tune id.
