Draws light websites in dark colors, using Chromium's own dark mode for web contents. Only in [this fork](Differences-from-the-Original).

## Why use it

Plenty of sites have no dark theme, so a dark Dia opens onto a bright white page.

- Handy if you read at night or keep Dia dark and want pages to match.
- Skip it if you mostly visit sites that already have a dark theme. They look right without it, and it can make their colors look off.

It doesn't follow Dia's appearance: it darkens light pages whether Dia is set to Light, Dark or System. Turn it off to see sites as they were made.

## Turn it on

Open **Dia → Settings → Patches → Page** and switch on **Dark Mode for Websites**. Or run:

```sh
diatweaks enable darkModeForWebsites
```

Dia asks to relaunch: Chromium reads this once, as it starts. Turning it off asks again.

## FAQ

<details>
<summary><strong>Does it change photos and videos?</strong></summary>

Chromium decides per image. A photo such as the Moon on Wikipedia keeps its colors.

</details>

<details>
<summary><strong>A site looks wrong with it on.</strong></summary>

Dark Mode for Websites works on how each page is drawn, so pages with unusual styling can end up with unreadable text or odd colors. Turn it off with the switch above and relaunch. If the site is still broken, [pause every tweak](Troubleshooting) to see whether it's Dia or DiaTweaks.

</details>
