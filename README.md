# Modulating Alarm

A gentle alarm clock web app for iPhone. Instead of a harsh buzzer, it plays
soft melody tones that ramp up in volume over 15–120 seconds.

- 7 melody presets, all generated live (no audio files): Music Box (default),
  Soft Piano Arpeggio, Gentle Harp, Dreamy Vibraphone, Warm Marimba,
  Soft Guitar Picking, Starlight Celesta — with a 5-second audible preview
  to choose between them
- One-row rolodex time picker with ▲▼ steppers on each column (click, scroll,
  or swipe also work)
- Repeat days (Su–Sa chips): with days selected, stopping the alarm re-arms
  the next selected day automatically; no days selected = one-shot.
  "Skip next" jumps one occurrence (holiday) without losing the pattern
- Volume ramp duration slider plus a max-volume cap; after the ramp it can
  rise & hold, or repeat the swell. If the alarm is ignored for 3 minutes,
  volume escalates past the cap to full by minute 5
- Snooze length choice (5/9/15 min); while ringing, preset/ramp/repeat
  controls lock and Snooze is the big button
- Nightstand clock-only dim screen while armed (tap to show controls;
  ringing exits it, snoozing returns), brightening like a sunrise over the
  last 10 minutes before the alarm
- Settings and an armed alarm survive a page reload
- While armed it keeps the screen awake (Screen Wake Lock) and routes audio
  through the iOS playback channel so the silent switch does not mute it
  (Safari 16.4+). If the screen can't be kept awake (unsupported browser,
  failed lock, or Home Screen app on iOS before 18.4), it warns on screen
  instead of failing silently

## Use it on iPhone

1. Open the GitHub Pages link in **Safari**.
2. Tap **Share → Add to Home Screen → Add**.
3. Open **Alarm** from the Home Screen icon.
4. Pick a wake-up time and repeat days, preview the presets, set the ramp
   and max volume. Tap **Test** once to hear the full ramp (and once with
   the silent switch on).
5. At night: plug the phone in, open the app, tap **Set Alarm**, tap
   **Nightstand** for the dim clock-only screen, and leave the app open.
   The screen stays awake while armed. Turn the volume up.

## Honest limits (web app, not a native alarm)

- The app must stay open overnight. If it is closed or the phone restarts,
  there is no system alarm to fall back on. If you reopen it within 15 minutes
  after the alarm time, it rings immediately and says so.
- With no repeat days selected it is a one-shot alarm: set it each night.
  With repeat days it re-arms itself, but the app still has to stay open.
- Keep the phone plugged in; the screen stays on while armed.

## Publish on GitHub Pages

1. Create a repository (public on a free account; Pages sites are public even
   from a private repo on paid plans).
2. Upload `index.html`, `manifest.webmanifest`, `icon-180.png`, `icon-512.png`
   (and this README) to the repo root.
3. **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   branch `main`, folder `/ (root)`. Save.
4. After a minute the app is at `https://<username>.github.io/<repo>/`.

Build v23.
