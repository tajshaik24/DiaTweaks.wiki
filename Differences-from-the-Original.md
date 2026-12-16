This wiki belongs to [tajshaik24/DiaTweaks](https://github.com/tajshaik24/DiaTweaks), a fork of [JaceThings/DiaTweaks](https://github.com/JaceThings/DiaTweaks). The fork takes in every change from the original each day and adds the things below on top. Everything else on this wiki is the original's, copied here every day so there's one place to look.

## Tweaks only in the fork

| Tweak | Section | What it does |
|---|---|---|
| [uBlock Origin](uBlock-Origin) | Privacy | Runs the full uBlock Origin, with Chromium's Manifest V2 check reopened in memory, and keeps it up to date |
| [Hide Pinned Tabs](Hide-Pinned-Tabs) | Horizontal Tabs | Takes pinned tabs out of the tab bar when tabs are at the top |
| [Hide Profile Name](Hide-Profile-Name) | Horizontal Tabs | Shows only the profile dots beside the window buttons, without the name |
| [Dark Mode for Websites](Dark-Mode-for-Websites) | Page | Draws light websites dark with Chromium's own dark mode for pages, whatever Dia's appearance. Takes a relaunch |
| [Let Command-Line Tools Control Dia](Let-Command-Line-Tools-Control-Dia) | App | Lets scripts and coding agents list, open, read and run JavaScript in your tabs with `diatweaks browser`. Takes a relaunch |

With either Horizontal Tabs tweak on, the box beside the window buttons goes once it has neither pinned tabs nor a name to show, and your tabs move up beside the window buttons.

## Updates

- **An update window like other Mac apps'.** Check for Updates shows the release notes for every version since yours, a download bar, and an option to install updates automatically. While Dia is closed for the install, a small window shows each step. The menu item says when an update is available, downloading or ready.
- **Checking yourself always asks again.** Check for Updates, Check Now and `diatweaks update` find a release published a minute ago, instead of reusing the last 5 minutes' answer.

## App icon

- **Ardia** is a choice under Dia in [App Icon](App-Icon): [Ardia](https://github.com/ardia-browser/ardia)'s painted hills and sun, with its own dark and tinted versions. Used under the Apache License 2.0.

## Fixes only in the fork

- **Google Meet calls don't reload.** With [Open New Tabs in Command Bar](Open-New-Tabs-in-Command-Bar) on, **⌘T** during a call used to switch back to the call behind the bar and move its page by hand, which could reload the call. Now the bar stays on its own new tab, cancelling goes back to the call, and **⌘L** goes to Dia's own address bar.
- **One command bar per window.** A second command bar can't pile up on the first, and Dia no longer crashes reaching for one that's gone.
- **Dia doesn't crash building its menus.** Dia sometimes quit seconds after launch with "Item to be inserted into menu already is in another menu". The fork takes such an item out of its old menu first.
- **Dia 1.58's new tab logo** stays hidden with [Hide New Tab Logo](Hide-New-Tab-Logo).
- **Window buttons line up in full screen.** With tabs auto-hidden in full screen, [Compact Sidebar Header](Compact-Sidebar-Header) and [Hide Toolbar](Hide-Toolbar) now line the window buttons up with the toolbar instead of leaving them a few points low.
- **The command bar stays centred on its window.** With the command bar placed like Spotlight, it centres on the part of the window that's on screen, in full screen and in a small window off to one side.
- **[Hide Sidebar Button](Hide-Sidebar-Button) leaves no gap.** The back button moves up beside the window buttons, and in the auto-hidden sidebar the profile icon does too.
- **"Apple could not verify 'DiaPatches.dylib' is free of malware."** A Mac that installed DiaTweaks from a browser download could block it. Installing, updating and `diapatch repair` now clear macOS's download mark from DiaTweaks' files and the patched Dia, and put back a DiaPatches.dylib that the alert's Move to Bin button took. `diapatch status` says when the mark is there.
- **Dia 1.62.** [Edge-to-Edge Web Pages](Edge-to-Edge-Web-Pages), [Minus Button on Open Pinned Tabs](Minus-Button-on-Open-Pinned-Tabs), [Show Repo on Pull Requests](Show-Repo-on-Pull-Requests), [Exclude Sites from AI History Search](Exclude-Sites-from-AI-History-Search) and [Unload Pinned Splits](Unload-Pinned-Splits) work again, and the window buttons line up with the toolbar. All five fixes are offered to the original too.
- **The Debug menu** goes last in the menu bar, after Help.
- **Quitting is a real quit.** Dia quits without the usual notice, so an update waiting to install on quit never did, and safe mode counted any quit in the first three minutes as a crash. The fork runs that work as Dia exits.
- **`diatweaks update-dia`** looks for a newer Dia even when a DiaTweaks rebuild is waiting, instead of needing a relaunch and a second run.
- **Source builds say what they are.** Software Update shows a build from source as, for example, `v1.2.0.4 (source build)` instead of "Development build".

## Updates and releases

- **Updates come from the fork.** DiaTweaks' Software Update and `diatweaks update` install [the fork's releases](https://github.com/tajshaik24/DiaTweaks/releases), not the original's.
- **Release names** add one number to the original's: `v1.2.0.2` is the fork's second release built on the original's 1.2.0.
- **A daily job** merges the original's new changes, pins the newest uBlock Origin, builds and tests everything, and publishes a release when anything changed. When a merge conflicts or a test fails, Claude tries to fix it on the build machine first; if it can't, nothing ships and an issue named "Upstream sync needs a hand" is opened.
- **This wiki** is updated by the same job: the original's pages are merged in each day, next to the fork's own.

## For people building it

- **`make test` uses its own Dia.** It runs in a separate, sandboxed copy of Dia with its own data and settings, so testing never touches your Dia, your tabs or your DiaTweaks settings.
- **Both tab layouts.** Every test runs with tabs in the sidebar and with tabs at the top, each with Dia's Auto-Hide Tabs off and on.
- **Faster CI.** Compiled objects are cached between runs with ccache, and the Rust command's build folder with [cargo-gc](https://github.com/leostera/cargo-gc), which keeps it near the size of a clean build.
- **`make check`** also fails on conflict markers left by a merge and on shell scripts that don't parse.

## Moving between them

The fork reads and writes the same settings as the original, so you can switch either way and keep your tweaks. Install the fork with its [install steps](https://github.com/tajshaik24/DiaTweaks#install); install the original from [its README](https://github.com/JaceThings/DiaTweaks#install). Settings for the fork's own tweaks are ignored by the original.
