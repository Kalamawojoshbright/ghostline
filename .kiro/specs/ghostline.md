# GhostLine — Final Product Specification

## Product summary

GhostLine is a mobile-first, single-page self-care companion. Users configure a familiar persona and a self-chosen daily care goal, then run local simulated calls or timed message/call reminders. The final prototype is a self-contained `index.html` using HTML, CSS, vanilla JavaScript, localStorage, and optional browser APIs.

## Product goals

- Support the user's own medication plan, hydration, rest, and emotional grounding goals with kind, practical check-ins.
- Make check-ins recognizable and personal through user-selected persona, displayed contact name, and phone label.
- Keep user agency, privacy, accessibility, and honesty about simulated calls central to the experience.

## Requirements

### Persona and contact settings

- Offer `Future You (2036)`, `Mom`, `Best Friend`, and `Guardian Spirit`, each with a distinct icon, written tone, and best-effort spoken voice style (rate, pitch, and available browser voice preference).
- Allow editing of displayed contact name, phone label, daily goal category (`medication`, `hydration`, `rest`, or `emotional grounding`), and reminder text.
- Selecting a new persona updates the displayed name only when it has not been independently customized.

### Calls and reminders

- `Trigger Call Now` opens a full-screen incoming-call overlay; `Call in 10s` schedules that same experience.
- Provide a one-time timer with a user-selected duration in seconds or minutes and an outcome of simulated call or chat message.
- Persist timer deadline and outcome. Check remaining time while the page is running, execute overdue reminders when the page becomes active, and clear the timer once it fires.
- Be explicit that browser scheduling is best effort and may pause when the page/browser/device is suspended; no promise of background delivery or actual calls.
- Attempt a two-tone Web Audio ringtone and `navigator.vibrate` pattern. Gracefully operate when audio, vibration, permissions, or APIs are unavailable.
- Accepting stops ringing, starts a visible call timer, displays and speaks the personalized reminder using `window.speechSynthesis`, updates a live transcript where boundary events are available, and logs the call to chat.
- Declining stops ringing, closes the overlay, and posts a gentle follow-up encouraging the user not to skip medication or self-care, without blame or medical direction.
- Ending a call stops timer and speech activity and logs a supportive closeout. Escape declines an incoming call or ends an active one.

### Chat and persistence

- Show scrollable message history with timestamps, sender labels, free-form `Send Message`, and quick replies `Taken`, `Need 5 mins`, and `Rough day`.
- Reply to each quick action warmly. The rough-day response validates the moment, grounds the user, says rough days pass and their life matters, and suggests contacting someone trusted without claiming to replace human or professional support.
- Persist persona, editable contact/goal settings, pending timer, and at most 150 local messages in localStorage. Use text rendering for user-provided content.
- `Reset` confirms before clearing all app-owned stored settings, timer, and messages.

## Safety, privacy, and trust

- Calls and messages are simulations local to this browser. Do not send SMS, call a real person, create deceptive outbound impersonation, or transmit app data.
- A persona is a user-selected presentation style for the user's own check-ins; phone label is display text only.
- Medication reminders repeat user-authored goals only; never invent dosage, treatment, or instructions to alter a care plan.
- Do not use guilt, shame, threats, coercive urgency, or promises of safety. GhostLine is not an emergency service or a substitute for clinical or trusted-person support.
- Store only app settings, timer metadata, and displayed messages locally. Handle unavailable storage gracefully and explain reset behavior.

## Design and accessibility

- Mobile-first, responsive dark interface; semantic labels; keyboard-visible focus; accessible call dialog and status regions; sufficiently sized controls; reduced-motion support.
- All essential actions remain available without speech, audio, vibration, animation, or network access.
- No external image, audio, font, CDN, or other asset dependencies.

## Acceptance checks

1. Open `index.html` directly in a modern browser without network requests or external dependencies.
2. Verify all four personas, their unique icons and tone/voice parameters, editable display fields, all four care goal categories, and local persistence.
3. Test call now, ten-second call, seconds/minutes timer, call/message timer outcome, persisted timer restoration, and reset cancellation.
4. Accept/decline/end call and verify ringtone/vibration cleanup, accessible visible timer/transcript, spoken reminder attempt, feed entries, and fallback operation.
5. Verify the three quick replies, life-affirming rough-day response, message timestamping, safe text rendering, and local-only behavior.
