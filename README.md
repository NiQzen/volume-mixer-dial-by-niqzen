# Volume Mixer Dial for Stream Deck

![Volume Mixer Dial](images/cover.png)

The Windows volume mixer on a single Stream Deck dial. Turn it to change the volume of an app, press it to go to the next app, hold it to mute. Every app that plays sound joins the list on its own, with its own icon, so you never assign apps to dials again.

Made for the Stream Deck + dials and touch strip. On other Stream Deck models it works on keys. No administrator rights needed. Using Elgato Wave Link 3? Its channels and mixes join the same list.

## One dial, every app
| On the dial | What it does |
|---|---|
| **Turn** | Changes the volume of the app shown on the touch strip |
| **Press** | Next app |
| **Press and turn** | Goes through the list both ways |
| **Hold** (half a second) | Mutes or unmutes the app |
| **Tap** the touch strip | Mutes or unmutes the app |
| **Touch and hold** the strip | Selects the app whose window is in front |

Apps join the list when they start using sound and leave when they close, just like in the Windows volume mixer. Turning a muted app up unmutes it.

![Press the dial to go to the next app](images/switch.png)

![Turn, press, hold](images/controls.png)

## The touch strip
- The app's own program icon and name, and its position in the list (for example *3/6*)
- The volume in big numbers, with a slider in the app's own color
- A live level meter inside the volume bar, so you can see which app is making noise
- Muted apps turn red and show *MUTED*

![Touch strip on the Stream Deck +](images/touch-strip.png)

## Elgato Wave Link 3
When Wave Link 3 is running, its channels (System, Music, Game, Chat…) join the dial's list next to your apps, with the channel's own icon and a live level meter from Wave Link. Nothing to set up.
- **Turn** changes the channel's volume, **hold** or **tap** mutes it
- **Channel level**: choose whether a turn changes the channel's own volume or its volume in one mix (for example only in your Stream Mix)
- **Wave Link mixes**: add the mixes (Personal, Stream, Chat…) to the list too
- Untick channels you don't need in the Wave Link section of the settings

Changes made in Wave Link show up on the Stream Deck right away.

![Turn the dial, the channel moves in Wave Link](images/wavelink.png)

![Wave Link channels, mixes and mute on the dial](images/wavelink-more.png)

## Keys
Each key shows the app's icon, a volume ring that pulses with the sound, and the app's name. In the key's settings, choose what a press does:
- **Next app** or **Previous app** (hold the key to mute or unmute)
- **Volume up** or **Volume down** (hold to keep changing)
- **Mute / unmute**
- **Select the app in front**

![Keys](images/keys.png)

## Groups
Every dial and key has a group (A, B, C or D). Dials and keys in the same group control the same app: for example, one key picks the app and two other keys change its volume. Give each dial its own group to keep four apps in reach at once. The plugin remembers the selected app of each group.

## Your list
These settings are shared by all dials and keys:
- **Master volume**: the volume of your default output device (on by default)
- **Microphone**: the level of your default microphone
- **System sounds**: Windows notification sounds
- **Only apps playing sound right now**: leaves out apps that are open but silent
- **Apps**: untick the apps you never want on the dial

Changes you make in the Windows volume mixer show up on the Stream Deck right away.

![Master volume, microphone and apps](images/list.png)

## Requirements
- Windows 10 / 11, Stream Deck 6.9 or later
- Stream Deck + for the dials and touch strip; other models work with keys
- Optional: Elgato Wave Link 3 for Wave Link channels and mixes

The plugin uses the same Windows audio settings as the volume mixer. No virtual audio cables, no drivers, no account. No data leaves your computer.

## Release notes

### 1.0.1
- Elgato Wave Link 3 support: Wave Link channels appear on the dial next to your apps (turn for the channel volume, hold or tap to mute, live level meter). A channel's dial can change its own volume or its volume in one mix. Wave Link mixes can be added to the list too.

### 1.0.0
- First release: one dial for every app playing sound (turn for volume, press for the next app, press and turn to browse, hold to mute); touch strip with the app's icon, a volume slider in the app's color and a live level meter; touch and hold to select the app in front; keys for next / previous app, volume up / down, mute and app in front; groups A–D; master volume, microphone and system sounds in the list; hide apps or show only apps playing sound.

## Support
Open an issue on this page.

## License
Copyright © 2026 NiQzen. All rights reserved. Use of the plugin is governed by the end user license agreement in [LICENSE](LICENSE).

Windows is a trademark of Microsoft Corporation. Stream Deck and Elgato are trademarks of Corsair Memory, Inc. This plugin is not affiliated with, sponsored or endorsed by Microsoft, Corsair or Elgato.
