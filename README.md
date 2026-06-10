# VSC Pathfinder

A quiz-style web app that routes CSUSB students to the right veteran education benefit path — then gives them a personalized checklist: how to apply, how to certify, which forms they need, and who to contact.

Built for the **CSUSB Veterans Success Center**. Three taps, one checklist, zero personal data collected.

> 🚧 **Current status: interactive mockup.** Content shown is draft — final steps and wording come from VSC staff review. See the roadmap below.

## Try It

- **Mockup (the app):** open `index.html` — or the live version via GitHub Pages
- **Flow review deck:** open `deck.html` — the slide walkthrough used in planning meetings (arrow keys to navigate)

## How It Works

1. **Where are you in your CSUSB journey?** → Prospective · Incoming · Continuing
2. **Which describes you?** → Veteran/Active Duty · Dependent/Spouse (swaps which benefits & forms appear)
3. **What do you need?** → branch-specific options
4. **Result:** a checklist page with numbered steps, required forms, contacts, a take-home QR code, and one action button (book an appointment / Zoom drop-in + pre-filled email / add deadline to calendar)

Designed mobile-first for two settings: students scanning a QR code on their phone, and an iPad kiosk at tabling events.

## Design Principles

- **3 taps max** — nobody does a 10-question quiz at a tabling event
- **Link, don't restate** — official steps live on csusb.edu / va.gov / calvet.ca.gov; the app routes to them so it can't go stale
- **No PII** — anonymous routing only; no logins, no data collection, nothing to breach
- **Content as data** — all copy lives in one content object (future `quiz-content.json`), editable without touching code

## Roadmap

- [x] Quiz flow design (whiteboard session with VSC staff)
- [x] Interactive mockup (this repo)
- [ ] Staff review: confirm certification steps, deadlines, and procedures
- [ ] Production build: Vite + React + TypeScript PWA, JSON-driven content, real QR codes
- [ ] Field test at a VSC tabling event
- [ ] Official rollout

## Project Structure

```
index.html   # interactive mockup — full quiz flow, all 3 tracks
deck.html    # flow-review slide deck for planning meetings
```

---

*GI Bill® is a registered trademark of the U.S. Department of Veterans Affairs (VA).*
