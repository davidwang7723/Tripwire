# Tripwire

A macOS menu bar app that catches anyone who uses your Mac while you're away.

Once it's set up, Tripwire is always on. While you use your Mac, it does nothing and the camera stays off. When you step away, the next person to touch the Mac gets a quick face check. If it's you, nothing happens. If it's someone else, Tripwire takes their photo, records a short audio clip, and sets off an alarm. When you're back, it tells you who used your Mac.

Everything runs on your Mac. No account, no cloud, no face data leaves it.

**[Download the latest version](https://github.com/davidwang7723/Tripwire/releases/latest)**

## How it works

1. **You're here.** Nothing is checked. One timer waits for you to go idle.
2. **You're away.** After a minute with no key press, click or pointer movement (adjustable from 30 seconds to 10 minutes), or as soon as the screen locks, the display or the Mac sleeps, or you press **I'm Leaving** (menu bar, or Shift-Command-L).
3. **The next touch is checked.** A key press, click, scroll, pointer movement, trackpad gesture, desktop swipe, or unplugging the charger turns on the camera for about 3 seconds.
4. **You, or someone you trust:** back to "here", silently. Unlocking your Mac from its lock screen also counts as you.
5. **Anyone else, or no face at all:** 4 photos and an audio clip are saved, a short silent countdown runs, then the alarm.

## Features

- **Face check** that learns your face over time, so new light, a haircut or glasses keep matching.
- **Calibrate** with a few friends: scan, say whether the guess was right, and Tripwire sets how strict to be.
- **Trusted people** (family, a roommate) never set off the alarm. Their visits are logged with a photo only.
- **False alarms clear themselves.** During the countdown the camera keeps looking. If it sees you, the alarm cancels and the screen says "Recognised you".
- **Intruder log** with photos, the audio clip, time, what they touched and wrong password attempts.
- **"Someone used your Mac"** notification with their photo, shown only once you're back.
- **Alarm:** siren, beeping or your own sound, plus a spoken message (Apple Silicon). Plays through the speakers at full volume, or through headphones at your own volume. Keeps sounding with the lid shut until its time is up.
- **Quiet hours** for class: no sound, just a lock screen.
- **Pause** for a set time, or until you resume, with Touch ID.
- **Tamper protection:** a background helper reopens Tripwire if it's force quit and resumes it if it's frozen. Settings and face data live in your keychain. Quitting, pausing and uninstalling need Touch ID or your Mac password.
- **Center Stage** on Macs that have it, so someone off to the side still gets found.
- **Low energy.** While you're at your Mac it does almost nothing.

## Requirements

- macOS 26 or later
- A Mac with a camera. Apple Silicon or Intel; the spoken message needs Apple Silicon.
- Touch ID is optional but recommended

## Install

1. Download `Tripwire_v1.1.1_Universal.dmg` from [Releases](https://github.com/davidwang7723/Tripwire/releases/latest).
2. Open it and drag Tripwire onto Applications (or open it from the disk image: it copies itself to Applications).
3. Tripwire is signed but not notarized, so macOS asks the first time. Open **System Settings › Privacy & Security**, scroll down and click **Open Anyway** next to Tripwire.
4. Setup asks for the camera, microphone, Accessibility (to notice typing while you're away) and notifications, then enrolls your face and offers calibration.
5. Allow **Tripwire** in **System Settings › General › Login Items** when asked. It keeps Tripwire running and the alarm going with the lid shut, and needs an admin password once.

The **Tamper Protection** list (in setup and in General) also checks a few macOS settings that make Tripwire harder to switch off: an admin password for system settings, a password right after sleep, FileVault, and no automatic login.

To update, open the new version. It asks the old one to quit (Touch ID) and cleans up older copies.

## Limits

Tripwire is not Face ID and not a replacement for locking your Mac.

- There's no depth sensor and no liveness check: a clear photo or video of you held up to the camera can pass.
- Someone who sits down within the away time after you leave isn't checked. Lower the time, or press I'm Leaving.
- Anyone who knows your Mac password counts as you when they unlock it.
- Holding the power button, or `sudo` in Terminal with your admin password, can still stop it.
- The camera light turns on for every check.

## Privacy

Face data, photos and audio stay on your Mac. Face data and settings are kept in your keychain; photos and audio in `~/Library/Application Support/Tripwire`, readable only by your account. Tripwire makes no network requests, except a one-time download of the voice model if you turn on the spoken message.

## Changes

See [CHANGELOG.md](CHANGELOG.md).
