Runs the full [uBlock Origin](https://github.com/gorhill/uBlock) in Dia, blocking ads and trackers. Dia's Chromium no longer lets Manifest V2 extensions like it run, so DiaTweaks downloads a checked release and reopens that check in memory each time Dia starts. Only in [this fork](Differences-from-the-Original).

## Why use it

uBlock Origin is the most thorough ad and tracker blocker for Chromium browsers, but it's built on Manifest V2, which Chromium now turns away. The Chrome Web Store only offers uBlock Origin Lite, which can't use dynamic filtering, the element picker on every site, or most filter lists' advanced rules.

- Handy if you want the same blocking you had before Chromium dropped Manifest V2.
- Skip it if uBlock Origin Lite or another blocker already does enough for you. Don't run two blockers at once: they block the same things twice and make broken pages harder to sort out.

## Turn it on

Open **Dia → Settings → Patches → Privacy** and switch on **uBlock Origin**. Or run:

```sh
diatweaks enable uBlockOrigin
```

Dia asks to relaunch: Chromium reads its extensions and the Manifest V2 check once, as it starts. Turning it off asks again.

The first time, DiaTweaks downloads uBlock Origin while Dia starts and holds Chromium for a moment so it loads on that same launch. On a slow connection it may not be ready in time; Dia then starts without it and offers the relaunch once it's there.

## Updates

- **Filter lists** update themselves inside uBlock Origin, as they always do.
- **uBlock Origin itself** updates with DiaTweaks. Each fork release pins the newest uBlock Origin release and the SHA-256 of its download, and DiaTweaks won't use a download that doesn't match. The relaunch that installs the DiaTweaks update also swaps in the new uBlock Origin, so there's no extra restart. If the download is slow, the old one runs once more and the new one takes over at the next launch.
- **Your settings** stay put. uBlock Origin always installs with the same extension ID, so its filters, whitelist and dashboard settings survive updates and reinstalls.

## How it works

Chromium decides whether an extension counts as Manifest V2 in five inlined copies of one check inside Dia's Chromium. DiaTweaks finds all five by their shape when Dia starts and changes them in memory so every extension passes, as [Helium](https://github.com/imputnet/helium) does in its source. Dia's files on disk are never changed, so its code signature and helper processes are unaffected.

If a Dia update reshapes that code and DiaTweaks can't find exactly five, it changes nothing and Settings shows uBlock Origin as **Not Available in This Version** until a fork release catches up. A few seconds after launch DiaTweaks also asks Dia whether uBlock Origin really started, and offers a relaunch if Chromium turned it away.

## FAQ

<details>
<summary><strong>Is it the real uBlock Origin?</strong></summary>

Yes. It's the official `uBlock0_<version>.chromium.zip` from [uBlock Origin's releases](https://github.com/gorhill/uBlock/releases), checked against its SHA-256 before it's unpacked. DiaTweaks doesn't change it.

</details>

<details>
<summary><strong>Where do I find its dashboard?</strong></summary>

Like any extension: click its icon in Dia's extensions menu (**⇧⌘X** with [Extensions Shortcut](Extensions-Shortcut)), or open `chrome://extensions`.

</details>

<details>
<summary><strong>Can I install another Manifest V2 extension the same way?</strong></summary>

The check is reopened for every extension while this is on, so an unpacked Manifest V2 extension you load from `chrome://extensions` with **Developer mode** on may work too. Only uBlock Origin is downloaded and kept up to date for you.

</details>

<details>
<summary><strong>A site breaks with it on.</strong></summary>

Click uBlock Origin's icon and turn it off for that site with the big power button, then reload. If that fixes it, the site's in uBlock Origin's hands, not DiaTweaks'. If the site is still broken, [pause every tweak](Troubleshooting) to see whether it's Dia or DiaTweaks.

</details>
