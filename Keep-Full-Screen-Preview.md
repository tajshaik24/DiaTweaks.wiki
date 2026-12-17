Keeps Dia's full screen preview visible in the Spaces bar at the top of Mission Control. Leave and re-enter full screen after turning it on or off.

## Why use it

Dia reports a zero titlebar height in full screen, which makes macOS collapse or blank out Dia's space thumbnail in Mission Control after a moment. Returning a 1-point minimum keeps macOS showing the live window preview without adding a visible titlebar. Skip it if Dia's preview already stays put for you.

## Turn it on

It's off by default. Open **Dia → Settings → Patches**, find **Window**, and switch on **Keep Full Screen Preview**. Or run:

```sh
diatweaks enable keepFullScreenPreview
```

Windows already in full screen pick up the change the next time they enter full screen.

## Works with

[Edge-to-Edge Web Pages](Edge-to-Edge-Web-Pages) and [Only in Full Screen](Only-in-Full-Screen). Full screen pages still fill the screen with no extra bar.

## FAQ

<details>
<summary><strong>Why do I have to leave and re-enter full screen?</strong></summary>

macOS reads the full screen titlebar height when it creates the full screen space. A window that's already in full screen keeps the space it has, so exit full screen and enter it again after switching the tweak on or off.

</details>

<details>
<summary><strong>Does it add a 1-point bar on screen?</strong></summary>

No. Dia's full screen layout stays unchanged. The 1 point is only the height macOS reads, and nothing is drawn for it.

</details>
