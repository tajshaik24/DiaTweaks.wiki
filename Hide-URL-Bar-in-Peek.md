Hides the address bar across the top of Dia's built-in Peek so the page fills the card, fading smoothly when switched on or off.

## Why use it

Dia's built-in Peek shows a full navigation and address bar across the top of the card. For quick previews where you already know what link you clicked, hiding that strip gives more room to the page without hiding the toolbar on regular tabs. Leave it off if you use Peek's back, reload or expand buttons with the mouse.

## Turn it on

It's off by default. Open **Dia → Settings → Patches**, find **Links**, and switch on **Hide URL Bar in Peek**. Or run:

```sh
diatweaks enable hidePeekURLBar
```

There are no options. It works alongside Dia's own Peek (Dia 1.59 Early Birds and later): in **Dia → Settings → Tabs**, turn on **Open Peek when clicking links with Shift held**. On a version of Dia from before its built-in Peek, Settings reads **Unavailable on this Dia version** and leaves the switch off.

## Works with

[Hide Toolbar](Hide-Toolbar). Hide URL Bar in Peek works on its own when Hide Toolbar is off, and stays hidden in Peek even when [Show Toolbar with Sidebar](Show-Toolbar-with-Sidebar), [Show Toolbar with Tabs at the Top](Show-Toolbar-with-Tabs-at-the-Top) or [Show Toolbar on New Tabs](Show-Toolbar-on-New-Tabs) keeps the toolbar showing on normal tabs. With [Show Toolbar on Hover](Show-Toolbar-on-Hover) on, pointing at the top edge of the Peek card slides its bar back down while you point there.

[Genie Animation for Peek](Genie-Animation-for-Peek), [AI Side Chat in Peek](AI-Side-Chat-in-Peek), [Preload Peek on Hover](Preload-Peek-on-Hover), [Drag Links to Peek](Drag-Links-to-Peek) and [Peek from Pinned Tabs](Peek-from-Pinned-Tabs) all build on the same built-in Peek and work alongside this tweak.

## FAQ

<details>
<summary><strong>How do I close or keep the Peek page without the bar's buttons?</strong></summary>

Click outside the card or press **Escape** or **⌘W** to close it, and press **⌘O** to open it as a tab.

</details>

<details>
<summary><strong>What if a site in Peek asks for permission?</strong></summary>

Dia anchors its Allow and Block prompt to the bar's site controls, so the bar shows while the prompt is open and hides again once you answer or dismiss it. The page moves down with it while it is open.

</details>
