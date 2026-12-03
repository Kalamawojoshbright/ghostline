# GhostLine

GhostLine is a quiet, mobile-first care companion that turns a user-chosen reminder into a familiar, locally simulated check-in call or message. With configurable personas, spoken reminders, gentle timers, and supportive quick replies, it helps people make space for everyday care—medication as prescribed, hydration, rest, and emotional grounding—without judgment or pressure. Everything stays on the device; GhostLine does not contact anyone or replace care from people or professionals.

## The problem and who it is for

Small care tasks can be easy to lose track of during busy, tiring, or emotionally difficult days. GhostLine is for people who would find a kind, customizable nudge useful, and who want a simple way to track check-ins without creating an account or sending personal information to a service.

## Features

- Four personas—Future You (2036), Mom, Best Friend, and Guardian Spirit—with distinct icons, tone, and best-effort spoken voice styling.
- Editable contact name, display-only phone label, care goal category, and reminder text.
- Simulated incoming calls with a synthesized Web Audio ringtone, optional vibration, speech synthesis, transcript, timer, and accept/decline/end controls.
- Call now, call in ten seconds, custom one-time call or message timers, plus a roughly 20-second guided demo.
- Chat feed with timestamps, free-form messages, and Taken, Need 5 mins, and Rough day replies. Need 5 mins schedules a follow-up call in five minutes; Rough day receives grounding support and a visible safety note.
- A Today summary for Taken, Need 5 mins, and Rough day check-ins; voice on/off and small/medium/large text options.
- Local persistence with a confirmation-based Reset. No account or network messaging.
- Mobile-first dark theme, keyboard focus indicators, accessible labels and status announcements, and reduced-motion support.

## How to run it

Open `index.html` directly in a modern browser, or visit the [GhostLine live demo](https://kalamawojoshbright.github.io/ghostline/) if GitHub Pages is enabled for this repository. Tap **Start GhostLine** once to let the browser prepare optional audio and speech features. The app is a self-contained HTML file and has no external libraries, fonts, images, or audio files.

## How to demo

1. Open GhostLine and tap **Start GhostLine**.
2. Choose a persona and edit the name or care reminder if you like.
3. Tap **Demo mode** to hear/see an incoming simulated call, auto-accept, and view the chat quick replies.
4. Try **Taken**, **Need 5 mins**, and **Rough day**; check the **Today** summary and the five-minute follow-up timer.
5. Try **Call in 10s** or set a short custom timer, then use **Reset** if you want to clear the demo data.

## Limitations

- Calls are simulations in the browser. GhostLine does not place phone calls, send texts, or contact a real person.
- Browser speech voices and audio behavior vary by device and browser; vibration may not be supported. The on-screen transcript remains available.
- Scheduled calls and messages require the page to remain open. Background tabs or device sleep can delay a reminder; this is not a guaranteed alarm or push notification.
- Settings, timer details, and messages are saved in this browser's local storage. Clearing browser data removes them; storage availability can depend on browser settings.
- GhostLine is a gentle reminder tool, not a medical device, crisis service, or replacement for advice from a doctor or mental health professional.

## AI assistance

The first version and later updates of this project were generated with GitHub Copilot, guided by prompts I wrote and reviewed.
