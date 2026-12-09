# Sheen Branch Audit

A phone-first surprise-audit checklist for the 8 Sheen Bakery branches. Walk the floor, tap Pass / Fail / N/A, and get a scored report you can share on WhatsApp or save as a PDF.

## Run it

- **Quick look:** open `index.html` in any browser.
- **Install on a phone (works offline):** serve the folder over HTTPS (any static host, or `python3 -m http.server` on your local network for testing), open it in Chrome or Safari, then choose "Add to Home screen".

## What it does

| Screen | What you can do |
| --- | --- |
| Home | Average score, the branch that needs you next, every branch's latest score (lowest first), paused audits, recent audits |
| New audit | Pick the branch, your name and a surprise or scheduled visit |
| Audit | 11 sections and 54 checks, a live score, "Pass all unchecked", a note and photo on any fail, your own checkpoints, section notes, pause and resume |
| Report | Score out of 100, change since the last audit, section scores, everything that failed with notes and photos; Share on WhatsApp, Copy, Save as PDF, Edit, Delete |
| Branch | Score over time and every past audit |
| Edit checklist | Add or remove sections and checks; reset to the Sheen default |
| Settings | Your name, download or restore a backup, clear sample data |

Scoring: passed ÷ (passed + failed). N/A and unchecked items don't count. Green is 85 and over, amber is 60–84, red is under 60.

## Things to know

- Data is saved on the phone (browser storage), not on a server. Use **Download backup** to keep a copy or move to another phone. Sharing scores across several people's phones needs a small backend; that would be the next step.
- The app opens with sample audits so you can see it working. Clear them from Home or Settings.
- The checklist items are a sensible bakery starting point, not Sheen's official SOPs. Edit them in **Edit checklist** to match.
- The header uses a "SHEEN" wordmark set in Montserrat. Swap in Sheen's real logo file if you have it.
- Sheen's name and brand belong to Sheen. Don't publish this online without their OK.
- If you change any file, bump `VERSION` in `sw.js` so installed copies update.

## Files

`index.html` (the whole app) · `manifest.webmanifest` + `icon*.png` / `icon.svg` (install) · `sw.js` (offline cache)
