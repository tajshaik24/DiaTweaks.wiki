Opens a link that leaves a pinned tab's site in Dia's built-in Peek, like Arc, instead of in a new tab. Links on the same site still open in the pinned tab.

![Peek from Pinned Tabs, off and on](https://raw.githubusercontent.com/wiki/JaceThings/DiaTweaks/previews/vertical-peekPinnedLinks.png)

## Why use it

A pinned tab is meant to stay on one site. Without this, a link that leaves the site opens a new tab and adds clutter next to your pins.

Use it for pinned mail, chat or feed tabs where you often follow links out. Turn it off if you want those links as normal tabs.

## Turn it on

It's off by default. Open **Dia → Settings → Patches**, find **Links**, and switch on **Peek from Pinned Tabs**. Or run:

```sh
diatweaks enable peekPinnedLinks
```

It works alongside Dia's own setting: in **Dia → Settings → Tabs**, turn on **Open Peek when clicking links with Shift held**. On an older version of Dia without its built-in Peek, Settings reads **Unavailable on this Dia version** unless [Peek on Shift-Click](Peek-on-Shift-Click) is on.

## Works with

[Genie Animation for Peek](Genie-Animation-for-Peek), [AI Side Chat in Peek](AI-Side-Chat-in-Peek), [Show Peek Indicator on Tabs](Show-Peek-Indicator-on-Tabs) and [Hide URL Bar in Peek](Hide-URL-Bar-in-Peek) all apply to Peeks opened from pinned tabs.

[Peek on Shift-Click](Peek-on-Shift-Click). If you switch DiaTweaks' deprecated Peek back on, links leaving a pinned tab open in DiaTweaks' card instead.

## FAQ

<details>
<summary><strong>Doesn't Dia already have an option for links to other sites?</strong></summary>

Dia's **Open Peek for links to other sites** in **Dia → Settings → Tabs** only covers Favorites and Chat tabs. This tweak covers pinned tabs in the sidebar or tab bar.

</details>

<details>
<summary><strong>How do I keep the page?</strong></summary>

Press **⌘O** or click the expand button, as with any Peek.

</details>
