# iPhone Duo skills for Capacitor and Ionic

Agent skills for adapting **Capacitor** apps to iPhone Duo and Android foldables: laying out around the crease, reading the hinge angle and posture, window size classes, the Device Posture and Viewport Segments polyfill, the outer display, and moving an Ionic tab bar to the edge iOS puts native bars on.

For native layouts and camera work, see [iPhone Duo Skills by @mirzaaghazadeh](https://github.com/mirzaaghazadeh/iphone-duo-skills), which covers SwiftUI, UIKit and AVFoundation. This collection covers the web view in Capacitor and Ionic apps built with Angular, React or Vue.

Works with Claude Code, and with any agent that reads `SKILL.md` files.

> [!IMPORTANT]
> **No crypto token.** This project has no coin or token, and never will. Any token using its name or mine (for example on pump.fun) is not mine: I did not create it, I don't endorse it, and I take no money from it. Don't buy it.

## Install

```bash
npx skills add erkamyaman/iphone-duo-capacitor-skills@capacitor-foldable
npx skills add erkamyaman/iphone-duo-capacitor-skills@iphone-duo-capacitor-optimized
```

Or copy the folders under `skills/` into your project's skills directory.

## What it covers

| Reference | What it answers |
| --- | --- |
| [`SKILL.md`](skills/capacitor-foldable/SKILL.md) | Install, the API at a glance, which platform reports what |
| [`css-layout.md`](skills/capacitor-foldable/references/css-layout.md) | Keeping content out of the crease with `--fold-*`, two-pane layouts, safe areas |
| [`api.md`](skills/capacitor-foldable/references/api.md) | Every method and event, and what each platform actually returns |
| [`ionic.md`](skills/capacitor-foldable/references/ionic.md) | Ionic specifics, including the vertical tab bar |
| [`iphone-duo.md`](skills/capacitor-foldable/references/iphone-duo.md) | Measured geometry, vertical bars, the keyboard, what iOS reports when |
| [`android.md`](skills/capacitor-foldable/references/android.md) | `androidx.window`, rear display, dual screen |
| [`testing.md`](skills/capacitor-foldable/references/testing.md) | The iPhone Duo simulator and Android foldable emulators |

[`iphone-duo-capacitor-optimized`](skills/iphone-duo-capacitor-optimized/SKILL.md) audits an app against what Apple calls optimized for iPhone Duo (the iOS 27.1 SDK locally and in CI, layout that survives resizing, bars on the vertical edge, every pose in the simulator) and sends each fix to `capacitor-foldable`.

## Status

Beta. Everything was checked against the plugin source and measured on the iPhone Duo simulator, not on hardware, since the device ships on 23 October 2026. [Report anything that misleads you.](https://github.com/erkamyaman/capacitor-foldable/issues)

The skill documents [`@erkamyaman/capacitor-foldable`](https://github.com/erkamyaman/capacitor-foldable), which is what supplies the fold state to a Capacitor web view.

## Licence

MIT.
