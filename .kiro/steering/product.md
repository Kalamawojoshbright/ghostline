# Product Steering — GhostLine

## Product identity

GhostLine is a private, mobile-first companion for gentle reminders about care the user has chosen for themselves. Familiar personas make local simulated check-ins feel approachable. The atmosphere can be quietly magical; the language must remain clear, grounded, honest, and kind.

## Product principles

1. **User agency always.** Users choose and edit the persona, contact display, goal, and timer; they can decline, end, or reset without penalty.
2. **Care without coercion.** Encourage rather than scold. Never use shame, threats, guilt, dependency, or fabricated urgency.
3. **Honest simulation.** A browser call is not a real call. The phone label is display-only. GhostLine never contacts a person or impersonates someone in outbound communication.
4. **Support, don't substitute.** Do not diagnose or provide treatment advice. Medication reminders repeat the user's own care goal. Do not claim to keep someone safe or replace trusted people, clinicians, or emergency services.
5. **Private by default.** Keep app data local to the browser. Do not add analytics, external assets, third-party scripts, network messaging, or cloud sync without a separate privacy review and explicit product decision.
6. **Access for different needs.** Essential functions must work without sound, speech, vibration, motion, or a network. Preserve keyboard access, semantic names, visible focus, live status updates, and reduced-motion behavior.

## Persona voice direction

- **Future You (2036):** reflective and hopeful; measured pace, gently confident delivery.
- **Mom:** warm and reassuring; unhurried, affectionate delivery without assuming every user's relationship history.
- **Best Friend:** bright and easygoing; conversational pace, supportive rather than flippant.
- **Guardian Spirit:** calm, gentle, and grounded; soft pace and low-key delivery, never ominous or supernatural in a frightening way.
- Icons and speech parameters should be distinct but are presentation cues, not identity verification. Browser voice selection is best effort; never promise a particular voice or accent.
- A user-customized displayed name must not be overwritten when changing the persona.

## Tone rules

- Use plain language, short supportive messages, and no judgment about delays or missed goals.
- For medication, say to follow the user's own care plan; never invent dose or timing instructions or recommend changing treatment.
- For a rough day, validate without minimizing, offer a simple grounding invitation, affirm that rough days pass and the user's life matters, and gently suggest a trusted human connection. Avoid guarantees, diagnosis, or making the app the only source of support.
- Declined-call messages may encourage not skipping self-care, but must be compassionate, non-coercive, and free of medical direction.

## Timers and privacy boundaries

- Timers are one-time, user-started, local reminders that can trigger the call UI or add a local message. Persist deadlines and resume/check when the page is running or becomes visible.
- Browser suspension may delay timers. Explain that background delivery is best effort; do not imply push notifications or guaranteed scheduling.
- Clear timer, persona settings, goal text, and messages through Reset. Avoid storing unnecessary personal data.
- Web Audio, vibration, and speech synthesis are optional browser features; errors or unavailable APIs must not block other controls.

## Success indicators

- People can personalize a reminder and understand that every call is simulated.
- Timer/call outcomes are predictable, dismissible, and recover gracefully from browser limitations.
- Messages are warm, life-affirming, and free of coercion; data is easy to clear.
- The complete experience works on a small screen and without external network dependencies.
