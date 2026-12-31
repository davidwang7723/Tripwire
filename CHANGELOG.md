# Changelog

## 1.6.0

- **Reads the light:** somebody getting up and somebody else sitting down changes the light on the screen for several seconds. After a pause, that makes a look more likely and steady light makes one less likely. It learns how much the light changes around you anyway. It uses the Mac's own light sensor, not the camera.
- **Notices a hand coming to rest:** a palm or arm laid on the Mac or its desk after 5 seconds without one gets a short look, before anything is used. A stranger is told to back off; if nobody is there it stays silent, checks the next touch, and counts towards you having left. You resting your own hands again is looked at less and less often.
- **Updating always reopens Tripwire.** After the last update the new version could quit right after opening. Updating needs no Touch ID; quitting it yourself still does.

## 1.4.1

- After an update Tripwire carries on where it was, instead of checking you again.
- Opening a new version from its disk image no longer crashes when the old one isn't allowed to quit.

## 1.4.0

- **Updates itself:** looks for a new version every day at 12 AM and shows a banner that stays. One click on Update installs it and opens Tripwire again, in the same place in the Dock.
- **New icon:** a tripwire that opens into an eye, with dark and tinted versions.
- **When Tripwire detects you left**, choose what happens: nothing, the screen saver, display sleep or MacGuard.
- **MacGuard:** covers the Mac and holds its keyboard and trackpad while AI agents keep working.
- **Fully automatic:** no I'm Leaving button. Moving or turning the Mac, the lid, the charger, a device, or a hand after a break sets off a check. The first time nobody is recognised it says "Back off", the second time it locks or sounds the alarm.
- **Far less camera and energy:** short looks, fewer of them, and never filming an empty room.
- Video of intruders instead of only photos.
- Quiet places as well as quiet hours.
- Tripwire's window no longer drops behind others after Touch ID.

## 1.1.1

- The microphone is always released after an intruder clip. When the countdown recognised you, the recording could fail to start and leave the microphone open, showing the orange indicator with nobody there.
- The camera turns off once the photos are taken and the countdown is over, instead of staying on while the lock screen waits. A wrong password still takes its own photo.

## 1.1.0

Rebuilt to run by itself, use almost no energy, and hold up against someone at your Mac.

- **Always on** after setup, with no Arm button. Pause for a set time (hour and minute wheels) or until you resume. Pausing needs Touch ID.
- **Notices you leaving:** away after a minute idle (30 seconds to 10 minutes), when the screen locks, when the display or Mac sleeps, or with I'm Leaving (menu bar or Shift-Command-L, customizable). Unlocking your Mac counts as you being back.
- **Face learning** from confident matches, and **Calibrate** with friends instead of a strictness slider. Center Stage on for Tripwire's camera.
- **False alarms clear themselves:** the countdown keeps looking and shows "Recognised you". A photo of who cancelled it is kept in Trusted Visits.
- **Covered camera:** a pointer movement with no face passes once; any further touch in the next 15 seconds with no face sets off the alarm.
- **Quiet hours:** a silent countdown, then a black full-screen lock.
- **Siren:** keeps the Mac awake, lid open or shut, for its set length (30 seconds to 10 minutes). Your Mac's own lock screen always wins: Tripwire's windows step aside, and one unlock opens everything.
- **Shutting down** during the countdown or siren is refused until the alarm is unlocked (outside quiet hours).
- **Tamper protection:** reopened within seconds if force quit, resumed if frozen, settings and faces in the keychain, uninstall needs Touch ID, the alarm locks the Mac in both layouts, and headphone volume can't be muted mid-alarm. A Tamper Protection checklist for the related macOS settings.
- **New window:** sidebar with Intruders (with photo thumbnails), Trusted Visits, Faces, Alarm and General; Face ID style enrollment; setup in three steps.
- **"Someone used your Mac"** notification with the photo, once you're back. Media keys, modifier keys and trackpad gestures count while you're away.

## 1.0.2

- Updating no longer stalls for a minute while waiting for the installer copy to quit.

## 1.0.1

- After Touch ID, Tripwire's window comes back to the front.
- Only the copy in Applications cleans up older copies.

## 1.0.0

First release. While armed, chosen actions (unplugging the charger, opening or switching to picked apps, a new window, swiping desktops) started a face check. The owner or someone trusted: nothing. Anyone else: photos and audio in the Intruder Log, and an alarm that locked the screen until the Mac password was entered. Included a siren, beeping, voice or custom sound, a grace period, the lid-closed alarm, I'm Leaving, relaunch after force quit and Touch ID for disarm, quit and settings.
