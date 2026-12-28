# Afterbeat

A lightweight, phone-first browser rhythm game built for beginner guitar academies and trial-lesson follow-ups. No app install or login required.

**Live site:** <https://ok4l3x.github.io/afterbeat/>

## What's included

- **Rhythm challenge gameplay:** Pixel rooftop gig with a reactive crowd, Easy / Medium / Hard / Original levels, and `10s / 30s / 60s / 90s / Full` round lengths.
- **Four-beat blackout:** The last four beats disappear so players keep time on their own.
- **Pass-the-phone rematch:** Built-in handoff screen to challenge the next player on the same device.
- **Audio output latency modes:** Wired (`0 ms`), Speakers (`35 ms`), and Bluetooth (`175 ms`).
- **Safe practice mode (`?safe=1`):** Skips loading `tracks.js` and runs music-free with built-in timing cues.
- **Shareable challenge links:** Supports URL parameters (`rival`/`target`, `by`/`teacher`, `gig`, `len`, `camp`/`campaign`, `school`, `safe`/`mode`). Solo best score is protected while playing a rival challenge.

## Public draft status & safeguards

- `index.html` is currently configured as a **draft demo** (`demo: true`, `number: ""`, `publicSafe: true`) so the enquiry button copies a generic class enquiry draft instead of opening WhatsApp.
- Branch and programme references (`Mohammed Wadi`, Offline Acoustic Guitar, ages 4+, group/personal, weekday/weekend, 1- or 3-month options, website starting price from ₹3,000/month) cite Seasons Music Academy's public pages (<https://seasonsacademy.com/product/acoustic-guitar/> and <https://seasonsacademy.com/contact/>). They do **not** indicate school approval, confirmed batch timings, confirmed final fees, or a confirmed WhatsApp destination.
- **`tracks.js` is not labeled cleared for public marketing campaigns.** Public campaign or challenge links default to `?safe=1` (music-free practice mode).

## URL parameters

| Parameter | Values | Purpose |
| --- | --- | --- |
| `safe` / `mode` | `1`, `true`, `yes` / `practice`, `metronome` | Skip loading `tracks.js` (music-free practice mode) |
| `rival` / `target` | `0`–`1000` | Set a target score to beat |
| `by` / `teacher` | up to 18 chars | Optional label shown in the challenge banner |
| `gig` | `0`–`3` | Difficulty (`0` Easy, `1` Medium, `2` Hard, `3` Original) |
| `len` | `10`, `30`, `60`, `90`, `full` | Round length |
| `camp` / `campaign` | up to 16 chars | Tag appended to copied class enquiry drafts |
| `school` | up to 34 chars | Override displayed school label |

## Files to publish

Only `index.html`, `tracks.js`, and `README.md` are intended for the public GitHub Pages site (`main` / root). Keep local pitch scripts, internal notes, and staff draft kits out of the public repository.
