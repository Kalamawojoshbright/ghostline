# Product Steering — GhostLine

## Product identity

GhostLine is a quiet, mobile-first self-care companion. It uses familiar, user-configured personas for local simulated check-ins that make everyday care feel approachable. Its tone is warm, grounded, and respectful—not spooky in a frightening way, and never manipulative.

## Who it serves

People who appreciate a gentle nudge to follow through on self-chosen care goals, such as taking their prescribed medication as directed, drinking water, resting, or pausing to check in with themselves.

## Product principles

1. **Care without coercion.** Encourage rather than scold. Never use shame, threats, guilt, false urgency, or emotional dependency to drive engagement.
2. **User agency first.** The user chooses the persona, contact name, reminder, and whether to accept a check-in. They can decline, end, edit, or reset at any time.
3. **Be honest about what the product is.** A browser-based incoming call is simulated. GhostLine does not actually call or message the user, a family member, or another contact, and must not imply that it does.
4. **Support, don't substitute.** Do not diagnose or provide treatment guidance. Reminders should reflect user-authored goals and avoid invented medication instructions. The product is not an emergency service or a replacement for trusted people or professional care.
5. **Protect privacy by default.** Keep the initial experience offline-capable and local-only. Avoid analytics, external assets, third-party scripts, and transmitting personal settings or messages.
6. **Make access inclusive.** Design for small screens and keyboard use; label controls; announce important updates; offer non-audio fallbacks; respect reduced-motion preferences.

## Voice and language

- Sound like a steady, kind presence: brief, plainspoken, specific, and nonjudgmental.
- Validate difficult feelings without minimizing them or promising outcomes.
- When someone says they are having a rough day, affirm that their life matters and gently suggest contacting someone they trust. Do not presume a diagnosis or make the app the user's only source of support.
- Use medication language as a reminder to follow the user's own care plan; do not suggest changing doses or skipping clinician instructions.
- Avoid claims that GhostLine can keep someone alive or guarantee health or safety.

## Experience boundaries

- Personas (`Future You (2036)`, `Mom`, `Guardian Spirit`) are presentation labels selected by the user for their own check-ins. Do not build deceptive outbound impersonation or unauthorized contact features.
- Local simulated call sounds, speech synthesis, and vibration are optional enhancements; failure or browser permission restrictions must not prevent use.
- Store user settings and feed entries in local browser storage only. Explain reset/data behavior and handle storage unavailability gracefully.

## Success indicators for the prototype

- A person can configure a self-chosen reminder and understand how a check-in works without setup friction.
- Every call can be answered or dismissed, and messaging actions provide useful, kind feedback.
- The user retains control and can remove their local data easily.
- The experience remains usable without sound, vibration, animation, or network access.
