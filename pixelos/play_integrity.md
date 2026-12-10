# Device Identity and Integrity

A guide to the **Device identity and integrity** menu: what each option does, how the Play Integrity setup works, and what to try when an app fails.

> [!WARNING]
> **Please read this first.**
>
> - These options are included in the ROM, but they are **not recommended or endorsed** here. If you want this kind of workaround, you are on your own to find and evaluate it.
> - **No keybox and no fingerprint/profile is provided** with the ROM or with this guide, and this guide won't tell you where to get one.
> - Passing Play Integrity is **best-effort**. Google decides what passes on its servers, and it keeps improving its security checks. The method can stop working at any time, including after a keybox is revoked.
> - If it stops working, **that is not treated as a bug**, and no fix will be provided.
> - You are responsible for how you use these options.

## Overview

The menu has four parts:

| Section | Option | What it does |
| --- | --- | --- |
| Integrity checks | **Key attestation** | Uses a keybox you import to attest keys for selected apps |
| Integrity checks | **Play Integrity profile** | Controls the device information sent to DroidGuard (Google's integrity component) |
| Device identity | **Pixel identity** | Identifies the device as a Pixel to selected apps, which can unlock Pixel-exclusive features |
| App-specific settings | **Google Photos** | Identifies the device as a Pixel XL to Google Photos |

There is also a **Reset settings** option at the bottom.

PixelOS handles all of this in the system, so you **don't need a Magisk / KernelSU module** for it.

## Where to find it

Go to **Settings → System → Advanced → Device identity and integrity**.

On the *Key attestation* and *Play Integrity profile* rows, tap the row itself to open its settings, and use the switch on the right to turn the feature on or off.

---

# Play Integrity

## What you need

- A PixelOS build that includes this menu, **updated to the latest version**.
- A **keybox XML file** that Google hasn't revoked, already on your device.
- A **Pixel profile file** to import, already on your device.

## Step 1: Import the keybox

1. Open **Device identity and integrity → Key attestation**.
2. Tap **Import keybox** and select your keybox file.
3. When asked whether to clear Play Store data, confirm.

When it works, the status line reads **Keybox imported manually**.

> [!NOTE]
> Clearing Play Store data is needed because the Play Store caches integrity results. It clears cached integrity results and other local Play Store data, and it may sign you out of the Play Store.

## Step 2: Import the Pixel profile

1. Open **Device identity and integrity → Play Integrity profile**.
2. Tap **Import profile** and select your profile file.
3. When asked whether to clear Play Store data, confirm.

When it works, the row shows the model, for example **Configured model: Pixel 6a**.

## Step 3: Reboot the device

**Reboot your device** after importing both the keybox and the profile.

> [!IMPORTANT]
> Don't skip this step. Even with a valid profile and a keybox that hasn't been revoked, the integrity check can fail if the device isn't rebooted after importing both.

## Step 4: Check the result

Check integrity in the Play Store itself. **Don't use a third-party app for this.**

1. Open the Play Store and tap your profile picture.
2. Go to **Settings → About**.
3. Tap **Play Store version** repeatedly until it says developer mode is enabled.
4. Go back to **Settings**, open **General → Developer options**, and tap **Check integrity**.

## If the check still fails

Try these in order:

1. Make sure you **rebooted the device** after importing both the keybox and the profile.
2. Make sure both switches (**Key attestation** and **Play Integrity profile**) are **on**.
3. Make sure your keybox hasn't been revoked. A revoked keybox is the most common reason for a sudden failure.
4. Open **Play Integrity profile → Advanced settings** and turn on **Play Store build fingerprint**. Then clear Play Store data, reboot, and check again.
5. Check again after a while. Cached verdicts can take a moment to refresh.

If it still doesn't pass, it probably won't. See [Limitations](#limitations).

---

# Reference: Key attestation

Found under **Device identity and integrity → Key attestation**.

| Option | What it does |
| --- | --- |
| **Import keybox** | Imports a keybox file. |
| **Delete keybox** | Removes the stored keys and certificates from the device. |
| **Apps using attestation** | The list of apps that receive the keybox, with a total count. |
| **Import app list** | Replaces the list with one from a file. |
| **Attestation patch date** | The security patch date used for attestation. |

## Apps using attestation

Tap an app, choose a method, then open the app again. The system stops the app when you change the method so that it picks up the new one.

| Method | What it does |
| --- | --- |
| **Automatic** | Uses the imported keybox. The Play Store and Play Services are already on this. Start here. |
| **Modify existing certificate** | Re-signs a certificate the app already has. |
| **Generate certificates** | Creates a new certificate when the app asks for a key. |
| **Skip attestation changes** | Keeps the app on the list but doesn't give it the keybox. Reinstalling it later keeps this setting. |
| **Off** | Removes the app from the list. If you reinstall it, it comes back as **Automatic**. |

## Attestation patch date

By default, attestation uses the security patch date reported by the device. You can set a custom value in one of these formats:

- A date: `YYYY-MM-DD`
- A template: `YYYY-MM-05`
- Settings grouped by package name

A date more than a year old is flagged as **over a year old**.

---

# Reference: Play Integrity profile

Found under **Device identity and integrity → Play Integrity profile**.

| Option | What it does |
| --- | --- |
| **Import profile** | Imports a profile file. |
| **Delete profile** | Removes the saved device information and advanced profile settings. |

## Advanced settings

The defaults shown here are the ones that ship enabled in the current build. Leave them alone unless you have a reason to change them.

| Setting | Default | What it does |
| --- | --- | --- |
| **Device build information** | On | Gives DroidGuard the build fields from the profile. |
| **System properties** | On | Gives DroidGuard the build ID, patch level and device details from the profile. |
| **Block certificate requests** | Off | Blocks certificate chain requests from DroidGuard. **Keep off when using a keybox.** |
| **Alternative ROM signature** | Off | Presents a different signing certificate to DroidGuard. Experimental. |
| **Play Store build fingerprint** | Off | Shares the build fingerprint with the Play Store. Turn on if integrity checks fail. |
| **Play Store Android version** | On | Reports SDK 32 by default, capped at the actual Android version. Meant for testing. |

## Profile fields

The **Profile fields** list shows the values from the imported profile (for example `MODEL`, `MANUFACTURER`, `BRAND`, `PRODUCT`, `DEVICE`, `FINGERPRINT`, `SECURITY_PATCH`, `ID` and `DEVICE_INITIAL_SDK_INT`). Tap a field to edit it. Fields must not be empty, and numeric fields must be whole numbers.

> [!TIP]
> Editing fields by hand is rarely needed. If you change something and things get worse, use **Delete profile** and import it again.

---

# Pixel identity

Separate from Play Integrity, **Pixel identity** makes selected apps see the device as a Pixel. This can enable Pixel-exclusive features, such as AI wallpaper generation, wallpaper effects, and extra photo editing features in Google Photos.

Found under **Device identity and integrity → Pixel identity**.

| Option | What it does |
| --- | --- |
| **Pixel identity** (switch) | Turns the feature on or off. |
| **Pixel model** | The Pixel model the selected apps will see. |
| **Selected apps** | The apps that see the Pixel identity. Check or uncheck each one. |

Some apps are selected by default, mostly Google's wallpaper and customization apps (such as AI wallpaper, Cinematic Wallpaper, Emoji Workshop Wallpaper, Google Wallpaper Images, Pixel Live Wallpaper, Pixel Themes and Pixel Weather), along with apps like Chrome, Gemini and Google.

> [!NOTE]
> Which features appear depends on the app and on the model you choose. After changing the model or the list of selected apps, **force stop the app and clear its cache** so it picks up the change. If a feature still doesn't show up, try a different Pixel model.

## Google Photos

The **Google Photos** switch, under **App-specific settings**, identifies the device as a **Pixel XL** to Google Photos only. Turn it on if you want Google Photos' Pixel-specific features. It is independent of the **Pixel identity** list.

---

# Reset settings

**Reset settings** deletes the Play Integrity profile and the custom security patch date, then restores the default list of attestation apps.

Your **keybox** and your **on/off settings** are kept.

---

# Troubleshooting

## An app still fails or says the device is rooted

1. Open **Key attestation → Apps using attestation** and find the app.
2. Try the methods **one at a time**, in this order: **Automatic**, **Modify existing certificate**, **Generate certificates**, **Skip attestation changes**.
3. Open the app again after each change.
4. If it still misbehaves, clear that app's data and try again.

Some apps can interfere with other apps:

- Root tools such as the Magisk app or MT Manager can cause apps to fail. Try uninstalling them.
- Other rooting methods, such as KernelSU, can cause the same problem.

## The Play Store was signed out

This can happen after clearing its data. Sign in again and run **Check integrity** again.

## A Pixel feature doesn't show up

Make sure **Pixel identity** is on and the app is checked under **Selected apps**. Then **force stop the app and clear its cache**. You can also try another **Pixel model**.

---

# Limitations

- Google decides what passes on its servers, and that can change without any ROM update.
- Keyboxes can be revoked by Google at any time, which makes integrity fail without any change on your device.
- Third-party apps that claim to check integrity may give results that differ from the Play Store's.
- This is a workaround, not an official feature. No support is provided when it stops working.
