# GhostLine — Product Specification

## Summary

GhostLine is a mobile-first, single-page check-in companion for people who want gentle, familiar reminders to care for themselves. It presents locally simulated incoming calls and a message feed under a user-selected persona. The initial prototype is a self-contained `index.html` using HTML, CSS, vanilla JavaScript, and browser APIs only.

## Product goals

- Make small acts of self-care easier to remember: medication goals, water, rest, and personal check-ins.
- Offer warm, nonjudgmental encouragement that respects the user's pace and autonomy.
- Make the experience easy to use on a phone, including assistive-technology and reduced-motion support.
- Keep the prototype private and dependable without a server, third-party scripts, external media, or network dependencies.

## Out of scope

- Placing real phone calls, sending SMS, push notifications, contacting a named person, or providing emergency response.
- Diagnosing, treating, or replacing medical or mental-health care.
- Silently impersonating a real person or sending messages on the user's behalf. Persona names are a personal presentation choice for local, simulated check-ins only.
- Cloud accounts, analytics, or syncing data across devices.

## Core experience and requirements

### Personalization

- Provide a persona selector with `Future You (2036)`, `Mom`, and `Guardian Spirit`.
- Provide editable `Contact Name` and `Care Reminder / Medication Goal` fields.
- Persist selected persona, contact name, reminder, and message history to localStorage.
- Provide a Reset action that asks for confirmation, cancels pending calls, and clears stored and in-memory data.

### Incoming check-in call

- `Trigger Incoming Call` opens a full-screen, accessible incoming-call overlay immediately.
- `Schedule Call in 10s` opens that same overlay after ten seconds and communicates that it is scheduled.
- On incoming calls, attempt a synthesized ringtone with Web Audio and vibration with `navigator.vibrate`; either capability may be unavailable or denied without blocking the experience.
- Accepting stops ringing, displays the configured reminder and call timer, speaks it with `window.speechSynthesis` when available, records the check-in in the message feed, and offers `End Call`.
- Declining stops ringing, closes the overlay, and records a caring message encouraging the user not to skip medication or care, without blame or threats.
- Ending a connected call stops speech and timer activity, closes the overlay, and records a brief supportive closeout.
- Escape closes an incoming call as a decline or ends an active call. Call controls remain usable without audio, speech, or vibration support.

### Message check-ins

- Render persisted messages with sender and local time; safely render all user-controlled text as text, never executable HTML.
- Allow free-form `Send Message` and the quick replies `Taken`, `Need 5 mins`, and `Rough day`.
- Each quick reply receives a context-appropriate supportive response. `Rough day` must affirm that the user's life matters, avoid minimizing distress, and invite reaching out to someone trusted.
- Keep messaging in this prototype local: there is no remote recipient.

## Safety, privacy, and trust

- Clearly indicate that calls are simulated in the browser and do not contact another person or substitute for professional care.
- Do not use guilt, shame, coercion, or claims that the app can keep someone safe by itself.
- Store only the editable settings and locally displayed message history. Do not send them over the network.
- Treat medication text as a user-authored reminder, not clinical advice. Do not invent dosing, timing, or medical instructions.
- Browser storage is device-local and can be cleared by the user; make Reset available.
- If a future version introduces crisis resources or real notifications, review safety, consent, privacy, and jurisdiction-specific requirements before release.

## Design and accessibility

- Mobile-first dark interface with high-contrast text, comfortable touch targets, responsive layout, visible keyboard focus, semantic labels, and accessible status announcements.
- Respect `prefers-reduced-motion` and provide graceful fallbacks for unavailable browser APIs.
- Avoid external images, audio files, fonts, CDNs, and other dependencies in the initial deliverable.

## Acceptance criteria

1. `index.html` opens directly in a modern browser and works without network access.
2. All required settings, actions, quick replies, simulated call controls, persistence, and reset behavior work.
3. Accept and decline each stop ringtone/vibration; accepting also starts the visible timer and attempts spoken reminder playback.
4. A rough-day reply explicitly affirms the user's life matters in warm, non-coercive language.
5. User-entered content is rendered safely, and no message is transmitted outside the browser.
6. `LICENSE` contains the MIT License and this spec remains the source of product intent for future changes.
