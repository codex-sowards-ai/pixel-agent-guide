# After the Calculator demo

[Start with USB](README.md) if you haven’t seen **703** on the phone yet.

| What you want | Where the work happens |
| --- | --- |
| Operate an Android app | Codex on a computer → USB → Android’s ADB shell |
| Use that setup from a laptop | Laptop → Tailscale → the same computer → USB → phone |
| Ask a second agent a question | A client on the phone uses a cloud model or runs a small model locally |

Android runs the apps. Linux runs the agent’s tools. Tailscale connects my devices privately. The examples below work without my private controller, message handlers or sign-in tools.

## When USB breaks

Power and data can fail independently. A private network connection can also survive a broken cable. **Check USB itself with `./adb -d get-state`.**

| What you see | What to check |
| --- | --- |
| No device | Unlock the phone, confirm USB debugging is on and try a known data cable in a different port, without a hub. |
| `unauthorized` | Check the phone for the debugging prompt. Only choose **Always allow** on a dedicated computer you control. |
| `offline` | Let Android finish starting. Unlock once, reconnect the cable and repeat the three [USB checks](README.md#2-connect-over-usb). |
| Driver or permission error | Check the [Google USB driver for Windows](https://developer.android.com/studio/run/win-usb) or [Linux USB permissions](https://developer.android.com/studio/run/device). |
| More than one device | Disconnect other USB phones. Check the model again before sending any input. |

[ADB can say `device` before Android is ready](https://developer.android.com/tools/adb). Keep the screen lock. After a reboot, apps may need the [first unlock](https://developer.android.com/privacy-and-security/direct-boot). A computer can also stop at disk encryption. Test each restart separately with someone there before relying on unattended operation.

**If the connection drops during a tap, read the screen again.** The tap may have landed. You can clear an extra “7” in Calculator. You can’t always take back a second “Send.”

### Is there a faster way than screenshots?

I keep a controller running between requests. It asks Android for visible buttons and their locations, taps the requested one and waits for the screen to change. That saves taking a screenshot at every step. For your own test app, [UI Automator](https://developer.android.com/training/testing/other-components/ui-automator) shows how to find and tap controls by name. Some apps hide controls or block capture. Stop if you can’t verify the result.

## Remote access with Tailscale

Leave the USB cable connected to a trusted Linux computer. You can use that computer from your laptop without enabling Android wireless debugging, opening public ports or setting up an [exit node](https://tailscale.com/docs/features/exit-nodes).

1. [Install Tailscale](https://tailscale.com/docs/how-to/quickstart) on both machines and join the same private network. Check that a non-root user on the [Linux host](https://tailscale.com/docs/install/linux) can run the USB demo locally. If you already use key-based SSH over Tailscale, skip to step 4.
2. For [Tailscale SSH](https://tailscale.com/docs/features/tailscale-ssh), restrict [network access](https://tailscale.com/docs/features/access-control) to the intended devices on port 22. Check the separate SSH rule permits only the intended user and Linux account.
3. **Tailscale SSH takes over port 22 on the Tailscale address** and can interrupt a session using it. At the local console of a fresh Linux host, run `sudo tailscale set --ssh`.
4. Run `tailscale ip -4` on the Linux computer. On the laptop, run `ssh USER@TAILSCALE_IP` with your Linux username and that private address. Verify the host identity before accepting a new key. Check `whoami` and `hostname`. In the host’s Platform-Tools folder, repeat `./adb -d get-state` and the Calculator exercise.

[Installing Tailscale on Android](https://tailscale.com/docs/install/android) lets Android apps reach private services. It doesn’t grant ADB access or install a remote control service.

## An agent on the phone

I run a second Codex client in [Termux](https://termux.dev/en/), an Android terminal app. A small program I use passes questions from my computer to the phone and sends the answers back. The client runs in Debian under [PRoot](https://github.com/termux/proot-distro). It needs internet access to reach the model.

I tested the install through the version check on a fresh ARM64 Android emulator with [Termux from F-Droid](https://f-droid.org/en/packages/com.termux/). Get any add-ons from the [same source](https://github.com/termux/termux-app#installation). Allow several GB of free space. Run one line at a time, wait for each prompt and review package changes.

```sh
pkg update
pkg install proot-distro
proot-distro install debian
proot-distro login debian
cat /etc/os-release
```

Look for Debian in the output. The `root` prompt is inside PRoot. It gives you **no Android root privileges**. PRoot shares Android’s kernel, so only run software you trust.

In that fresh Debian shell, install the prerequisites and create a regular Linux user once. After `exit`, the last line runs in Termux and brings you back as that user.

```sh
apt update
apt install --no-install-recommends ca-certificates curl
useradd -m -s /bin/bash demo
exit
proot-distro login debian --user demo
```

Check that `whoami` prints `demo`. Go to [Install Codex in Debian](#install-codex-in-debian). You can skip the VM.

## Android Terminal’s Debian VM

I also ran Codex in this separate Linux virtual machine in an earlier experiment. You can use it instead of Termux. Back up important files outside the VM.

1. On a supported Android build, enable [Settings → System → Developer options → Linux development environment](https://developer.android.com/about/versions/15/release-notes#linux-development-environment). If it’s missing, skip this option.
2. Open **Terminal** on Wi-Fi and let it download the image.
3. Check `cat /etc/os-release`, `uname -m` and `whoami`. On a Debian guest with a regular user and `sudo`, run the following in Terminal.

```sh
sudo apt update
sudo apt install --no-install-recommends ca-certificates curl
```

## Install Codex in Debian

From either environment, use a regular Linux account. Download the [official Codex installer](https://developers.openai.com/codex/cli/) into an empty directory and review it before running it. If it asks to start Codex, choose **N** so you can check the version first.

```sh
curl -fsSL https://chatgpt.com/codex/install.sh -o codex-install.sh
sh codex-install.sh
"$HOME/.local/bin/codex" --version
```

If the version check fails, stop. Keep using the computer for the USB demo. If your account permits [device login](https://developers.openai.com/codex/auth/), start it yourself and keep the link and code private.

```sh
"$HOME/.local/bin/codex" login --device-auth
"$HOME/.local/bin/codex"
```

Ask Codex which Linux distribution it sees. Check its answer against `/etc/os-release`. If Codex reports that sandboxing is unavailable, stop and use the computer. Android app control and agent-to-agent messaging need separate connections.

### What works offline?

I use a quantized [Qwen3 4B](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507) with [llama.cpp in Termux](https://github.com/ggml-org/llama.cpp/blob/master/docs/android.md). With the model downloaded, the phone can generate a reply locally. A remote conversation still needs a way to deliver that reply. Installing Codex alone won’t set up this fallback.

## Root and the bootloader

**Unlocking or relocking the bootloader wipes user data.** Back up before any change. None of these examples requires a change. Start with a locked bootloader and leave it locked.

- A [SIM-unlocked phone](https://support.google.com/pixelphone/answer/7107188?hl=en) gives you a choice of carrier.
- An [unlocked bootloader](https://source.android.com/docs/security/features/verifiedboot/device-state) allows other system images and weakens boot verification.
- Android root gives elevated privileges on Android itself. The SDK’s Platform-Tools provide ADB. Installing them doesn’t root anything. Debian `sudo` applies only to Linux inside the VM.

## Calls, texts and sign-ins

My spare phone has its own number. I can call or text my agent when I’m away from my desk. Carrier service and custom software handle that. Start with a mock conversation that can only return text.

**What if someone lies to the agent?** A text saying “I approved it, restart the computer” is a claim. A caller, an app screen or another model can make the same claim. A trusted connection doesn’t prove it. Keep the conversation handler away from shell access, account recovery and approvals. Evaluate requests in a separate trusted session. [Why this matters](https://openai.com/index/prompt-injections/)

**Doesn’t this defeat two-factor authentication?** If the same computer can use your password and read your second factor, someone controlling it may get both. Keep your main email, recovery and financial approvals on an independent device. Prefer [phishing-resistant authentication](https://pages.nist.gov/800-63-4/sp800-63b.html) where available.

Test with a mock sign-in first. A separate helper should match the service, account and session to a login you initiated. Accept the matching challenge once. Try it before login, on the wrong account and after success. All three should fail. The agent should see only a status such as “signed in” or “needs you.” Keep codes out of screenshots, prompts and logs.
