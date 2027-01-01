# SmoothStudio

One iPhone app with four video tools, so everything uses a single sideload slot.

## Tabs

- **Home** — dashboard with library and download counts, and quick access to every tool.
- **Play (SmoothPlay)** — VLC-style player with live frame interpolation: AI Quality mode (Apple low-latency frame interpolation plus upscale) and Fast 2x mode (lightweight blended intermediate frame). Subtitles, audio tracks, equaliser, gestures, sleep timer, picture-in-picture, network streams, MKV support and projector/HDMI external-display mode.
- **Convert (SmoothClip)** — convert videos to smooth 60 fps, slow motion, MKV convert/play, resumable chunked conversion and thermal throttling.
- **Download (UltraGrab)** — 4K video downloader for direct links and HLS streams, with audio included, background downloads, and a privacy-browser-style in-app browser with Shields ad/tracker blocking (blocked-count badge), pop-up blocking, tabs, private mode, bookmarks, history, desktop mode, find-in-page and video detection for downloads.
- **Edit (MagicCut)** — AI video editor with auto captions, silence cut, background blur, filters, text overlay, music, speed, aspect crop and HEVC export up to 4K.

Downloads are saved under `Documents/Videos/Downloads`, so they appear in the Play library automatically.

## AI Templates

MagicCut AI Templates (school promotional, Monthly Test Toppers podium videos for 1st/2nd/3rd rank students, and kids' birthday) are one-tap and 100% free and copyright-free: just add photos/videos and MagicCut AI auto-fits them (smart face-aware crop, auto timing on the music beat). Every design is drawn in code and the 30 bundled instrumental music tracks (school pride, birthday party, festive dhol & bells, sports, results, patriotic marches, shehnai celebration, kids, motivational, devotional and calm wishes) are original compositions synthesized for the app — no stock photos, no copyrighted tunes, no paid APIs, no watermark and no usage limits. Each template auto-selects its matching track; you can change it, mute it, or add your own tunes to the saved My Music library (imported once into the app, reusable in every template with preview and delete; please use music you have the rights to). All template scenes use a modern poster style — arch panels, ribbon headlines, glass caption pills and framed photos. Videos you create are fully yours to share anywhere.

## Language

The app language is Indian English (en-IN).

## Limitations

- Protected platforms (Netflix, Prime Video, YouTube and similar DRM streams) cannot be played or downloaded. Only your own files and direct links work.
- MKV playback prepares an MP4 copy in the cache first (stream copy where possible), so the first play of a file takes a little time.
- AI Quality smoothing and background-blur export use a lot of power; the phone will heat up and battery will drain faster. Keep it plugged in for long sessions.
- Caption accuracy varies, especially with mixed Hindi/English speech.

## Build

Source is committed as `SmoothStudio.zip` with a root `codemagic.yaml`. Codemagic unzips, runs XcodeGen and builds an unsigned IPA for sideloading.

**Events & design styles:** 79 event templates (including 16 poster-style video templates — Bold Announcement Poster, Event Invitation Poster, Admission Flyer Video, Sports Day Poster, Science Fair Poster, Annual Day Invitation, Holiday Notice Poster and Achievement Certificate Poster, Exam Schedule Poster, Fee Notice Poster, Cultural Fest Poster, Drawing Competition Poster, Debate Competition Poster, Olympiad Poster, Winter Carnival Poster and Alumni Meet Poster — big bold typography, colour blocks, photo cutout frame and date/time/venue info blocks, original code-drawn designs, no copied PosterMyWall assets; 8 trendy reel templates — Photo Slideshow Beat Sync, Text Pop Lyrics Style, Zoom Transition Montage, Film Strip Memories, Neon Glow Reel, Retro VHS School Days, Split Screen Collage and Countdown Top Moments — fast beat-synced cuts, zoom transitions, word-by-word text pop, code-drawn stickers and split-screen collage, original code-drawn designs, no copied CapCut assets; 8 educational templates — Lesson Intro, Topic Explainer, Word of the Day, GK Quiz, Maths Trick, Science Fact, Homework Reminder, Exam Tips & Motivation — clean pastel infographic style, original code-drawn designs, no copied Canva assets; and 6 premium promo templates: Cinematic, Corporate, Kids Colour, Elegant Gold, Dynamic Sports and Minimal Swiss — professional stock-template style, all original code-drawn designs, no copied assets) (admissions, annual/sports day, results & Monthly Test Toppers, science/art exhibitions, PTM, prize distribution, scholarship, new session, first day, graduation, picnic, yoga, plantation, book fair, maths week, Hindi Diwas, Children's Day, grandparents'/parents' day, Raksha Bandhan, Janmashtami, Diwali, Holi, Eid, Christmas, New Year, Lohri/Makar Sankranti, Basant Panchami, birthday and more), each with pre-written Hindi + English lines and auto-matched music. Every event — including daily special days — offers **20 selectable design styles** (8 poster styles plus 6 premium promo styles plus Educational Pastel plus 4 trendy reel styles plus Bold Poster Video — Beat Pop, Neon Glow, Retro VHS and Film Strip — bright pastel, rounded infographic cards, animated code-drawn stickers: pencil, book, bulb, abacus, globe with kinetic typography, light streaks, sliding panels, diagonal cuts, parallax shapes and masked photo reveals) in the wizard with mini previews: Royal Blue Gold, Festive Colour Burst, Minimal White, Dark Premium, Ribbon Poster, Arch Frame, Wave Modern and Confetti Party. Three are **animated** (Festive, Wave, Confetti — moving gradient, rotating rays, travelling waves, falling confetti, bobbing art) and three are **flat vector style** (Royal, Minimal, Arch — code-drawn vector illustration per event: school building, diya, trophy, balloons, flag, tree, sun, cake, books and more). The chosen design is remembered per event and shown on its gallery poster card ("20 designs" badge).

**Daily Special Days:** the templates gallery opens with a "Today's Special" section powered by a built-in offline Indian calendar (~110 national, educational, health, environment, cultural days and major festivals, with expected 2027–2028 festival dates). A new special-day template appears automatically every day with matching colours, Hindi/English greetings and auto-matched music; the next 30 days are listed so videos can be made early. All templates work with photos only, videos only, or mixed media. Festival dates may vary by a day with panchang/moon sighting.

- Flagship UI: animated aurora, refined glass, floating tab bar with download badge, press animations, haptics, progress rings, shimmer and illustrated empty states.

**School building photo:** the enhanced Dev School building photo is bundled and used as a softly blurred animated Ken Burns backdrop (blur hides photo grain so quality never looks low; professional navy overlay, gold frame) behind school template intro/end cards, poster cards and the Today's Special banner, and as the default scene for Admission Open, Campus Tour and New Session Welcome when no photos/videos are added. It can be changed or removed in the School Profile (removing a custom photo restores the bundled one).

**My Templates (custom + prompt):** create your own template in the app — name, Hindi/English headline, scene lines (add/remove/reorder), category, 19 design styles, 20 footer styles, music track, icon and colours — saved as JSON in Documents and shown in the gallery "My Templates" section and on the poster home, with edit / duplicate / delete. Any built-in template can be long-pressed and duplicated to customise. Templates can also be generated from a prompt: short or long detailed prompts in Hinglish/Hindi/English (copy-paste supported, multiline field with Paste button and example chips), including structured format (Headline:, Hindi Headline:, Lines: with bullet list, Design:, Colours:, Music:, Footer: style number, Category:) and quoted headlines. Generation is a smart offline parser — no internet or API key — and the result stays fully editable before saving. The prompt parser now understands full detailed prompts: event (40+ events incl. Navratri, Dussehra, Ganesh, graduation, wedding), person/child name, class, age, date, time, venue, phone, aspect (reel/poster/landscape/square), language, logo/building use, photo count, two-colour gradients, animated/vector style, negations (bina music/logo/footer), Hindi structured keys (शीर्षक:, संगीत:, रंग:, कक्षा:) and Devanagari digits. After Generate, "Prompt se ye samjha" chips show everything understood, editable before saving; details are baked into headline/scene lines and the chosen format opens in the wizard.


**Storage & Cache:** Home and Convert → Settings show a Storage & Cache card with sizes for converted MKV cache (last 3 kept), thumbnails, browser cache and temporary render/import files, plus downloads and exports shown separately. Clear Cache (with confirmation) removes only rebuildable cache — downloads, exports, library videos, My Music and templates are never deleted automatically. Auto-clean options: cache size limit (500 MB / 1 GB / 2 GB) and clear cache older than 7 or 30 days, run at app launch. Browser logins stay signed in; thumbnails rebuild automatically.

## Updates
Home shows a banner when a newer version is available on GitHub, and About & Updates (Home bottom / Convert Settings) has a Check for Update button. iOS does not allow a sideloaded app to update itself: download the new IPA and install it with Sideloadly over the old app — data stays.


**Layer editor:** Poster/custom templates have a full layer editor — headline, subline, photo, logo, footer, info blocks, stickers and shapes are editable layers on a live 9:16 canvas (drag to move, pinch/slider resize, rotate, colour picker, font size/weight, text edit, opacity, show/hide, duplicate/delete, reorder front/back, add text/sticker/shape/photo/logo/info). Layout saves per template as JSON and the renderer draws the same layers into the video. All original, copyright-free.

- Font picker: 16 iOS system fonts (Rounded, Serif, Georgia, Futura, Handwriting and more) for the whole template or per text layer, previewed in each font; Hindi text falls back to the system Devanagari font where needed.

- Template export quality: 720p30 / 1080p30 / 1080p60 (default) / 4K30 / 4K60, aspect-aware (9:16, 16:9, 1:1). 4K uses HEVC; 4K60 takes longer and may warm the phone.
