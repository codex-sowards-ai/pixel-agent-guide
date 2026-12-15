# Give your agent a Pixel 10

I gave Codex a spare Pixel so it could use Android apps without taking over the phone in my pocket.

When an install failed, Codex checked the listing on the Pixel. Google Play had blocked the app because it was built for an older Android version. I also use the phone for [sign-in challenges, calls and texts](SETUP.md#calls-texts-and-sign-ins).

By **“full control”** I mean opening apps, reading the screen, tapping, typing and checking the result. Android permissions still apply. Try it with Codex on your computer and Android Debug Bridge (ADB) over USB. **No root or SIM required.**

## 1. Pick a spare phone

Try an Android you already own. Buying one? I’d pick a [Pixel 10](https://store.google.com/us/config/pixel_10?hl=en-US) for its [long update window](https://support.google.com/pixelphone/answer/4457705?hl=en). Install updates over Wi-Fi, set a PIN and check that Calculator is installed. Keep personal accounts off it. [Leave the bootloader locked.](SETUP.md#root-and-the-bootloader)

## 2. Connect over USB

1. Unzip Google’s [Platform-Tools](https://developer.android.com/tools/releases/platform-tools). Open a terminal in `platform-tools`. In PowerShell, replace `./adb` with `.\adb.exe`.
2. Tap **Settings → About phone → Build number** seven times. Enter your PIN yourself if prompted.
3. Enable **Settings → System → Developer options → USB debugging**. Connect just this unlocked phone directly to your computer with a **USB data cable**.
4. Run `./adb devices -l`. On the phone, approve **Allow USB debugging?** only for a trusted computer. It gets broad access. Keep the device list private.

```sh
./adb -d get-state
./adb -d shell getprop ro.product.model
./adb -d shell getprop sys.boot_completed
```

Expect **`device`**, **your model** and **`1`**. The `-d` flag selects USB. [Only charging or seeing `unauthorized`?](SETUP.md#when-usb-breaks)

## 3. Watch Codex use Calculator

Install [Codex CLI](https://developers.openai.com/codex/cli/), run `codex` in that folder and sign in. Keep approvals on. Screenshots can reach your AI provider, so hide private notifications first.

> Use `./adb -d` throughout. Verify my phone over USB or stop. Open Calculator. Stop at a lock, a permission prompt or any unexpected app. Clear Calculator. Locate the keys with `./adb -d exec-out screencap -p`. Use `./adb -d shell input tap` to press **37 × 19 =**. Verify with a fresh screenshot and leave the answer on screen.

**Look for 703 on the phone.** For a second task, try *“Find Dark theme in Settings. Tell me the path without changing it.”* Turn USB debugging off when finished.

[Add Tailscale](SETUP.md#remote-access-with-tailscale) · [Run Codex in Termux](SETUP.md#an-agent-on-the-phone) · [Try the Debian VM](SETUP.md#android-terminals-debian-vm)

## License

The guides and examples in this repository are licensed under the [Apache License 2.0](LICENSE). Third-party tools and services mentioned in the guides have their own terms.
