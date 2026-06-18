# Loom Script: Automotive Voice AI Receptionist

**Target length:** 3–4 minutes
**Tone:** Casual, confident. Like you're showing a friend something cool you built.

---

## [0:00–0:20] Hook — Open on the problem

"Auto workshops lose between 15 and 30 percent of their booking revenue to unanswered after-hours calls. The phone rings, no one picks up, the customer calls a competitor. That's it.

I built a system that fixes this entirely. Let me show you how it works."

---

## [0:20–1:00] Show the Retell AI voice agent live

*[Screen: Retell AI dashboard, show the agent config]*

"This is the Retell AI voice agent. When a customer calls after hours, it answers immediately. Natural voice, real conversation — not a phone tree.

*[Play a short recording or demo call clip if available]*

I tuned the voice activity detection to 600 milliseconds silence threshold. That stops the AI from cutting people off mid-sentence when they're thinking. Small detail, but it's what makes it sound human."

---

## [1:00–1:45] Show the n8n booking workflow

*[Screen: n8n workflow canvas]*

"When the customer confirms a time slot, the voice agent fires a webhook to n8n. This workflow does three things: checks GHL calendar for open slots, creates the appointment, and sends the customer a confirmation SMS via Twilio.

The whole thing — call answered, booking confirmed, SMS sent — happens in under 90 seconds."

---

## [1:45–2:30] Show the speed-to-lead flow

*[Screen: n8n speed-to-lead workflow]*

"This is the web lead flow. Someone fills in a form, Facebook Lead Ad, whatever — the webhook hits n8n instantly. n8n triggers a Twilio whisper call to the workshop manager. The manager picks up, hears the lead's name, presses 1, and Twilio bridges them directly to the prospect.

Response time: 38 seconds from form submit to live phone call."

---

## [2:30–3:15] Show the reactivation campaign

*[Screen: GHL workflow or n8n reactivation sequence]*

"This is the dormant database reactivation. Any customer who hasn't booked a service in 6 months goes through this sequence: first an SMS offer, then a voice AI callback if no reply, then a voicemail drop.

For one workshop group, this pulled 189 service bookings in 30 days. $42,000 in gross revenue from a list that was just sitting there."

---

## [3:15–3:45] Close

"The whole stack costs under $1.80 per booked call to run.

If you run a workshop or manage workshops for clients and want something like this built, I'm Kulthum from Autooly. Link is in the description. Happy to hop on a quick call and scope it out."

---

## Recording Notes

- Record desktop screen + face cam (face cam builds trust)
- Keep cursor movement slow and deliberate
- Pause 1 second before each new section
- No background music — keep it clean
- Upload to Loom, set to "anyone with link can view"
- Copy the share link and add to Upwork portfolio
