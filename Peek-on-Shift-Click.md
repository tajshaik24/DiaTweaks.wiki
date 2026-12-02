Dia 1.59 includes its own Shift-Click Peek, so DiaTweaks' Peek is deprecated and turned off for everyone in 1.2 so Dia's native Peek works out of the box. DiaTweaks won't keep maintaining a separate Peek from scratch: tweaks such as [Genie Animation for Peek](Genie-Animation-for-Peek), [AI Side Chat in Peek](AI-Side-Chat-in-Peek), [Preload Peek on Hover](Preload-Peek-on-Hover), [Show Peek Indicator on Tabs](Show-Peek-Indicator-on-Tabs), [Hide URL Bar in Peek](Hide-URL-Bar-in-Peek), [Drag Links to Peek](Drag-Links-to-Peek) and [Peek from Pinned Tabs](Peek-from-Pinned-Tabs) build on Dia's Peek instead. If you still want DiaTweaks' card in the meantime, switch **Peek on Shift-Click** back on in **Dia → Settings → Patches → Links**.

Shift-click a link to preview it in a card over the page. The card grows out of the link you clicked, and shrinks back into it when you close it.

![Shift-clicking links on an X profile to peek at them](https://raw.githubusercontent.com/wiki/JaceThings/DiaTweaks/previews/vertical-peek.webp)

## Use it

Hold **Shift** and click a link. Holding Shift over a link starts loading it, so the page is usually ready by the time you click.

- **Close it:** click outside the card, press **Escape** or **⌘W**, or click **×** beside it. It shrinks back into the link.
- **Open it as a tab:** press **⌘O** or click the expand button. The card grows straight into the tab without flashing the page behind, and works while the preview is still loading.
- **Open it beside the page:** click the split button to put it in a split view.
- **Chat with the Peek page:** press **⌘E** or click the **Chat** button in the toolbar to open AI Side Chat beside the card without closing it. Chat reads the Peek page while it's open, and returns to the page behind when you hide or close Peek.

Each Peek stays pinned to the tab you opened it from. Switching to another tab hides the card while keeping its page open, and switching back restores it where you left off. Closing or unloading that tab closes its Peek automatically.

The tab you peeked from shows a small badge while its card is open.

## Why use it

Opening a link in a new tab pulls you away from the page you were reading, and you have to find your way back.

Use it to check an article, a profile or a search result and then dismiss it, or to keep it as a tab with ⌘O if it's worth it.

## Turn it on

Open **Dia → Settings → Patches**, find **Links**, and turn on **Peek on Shift-Click**. Or run:

```sh
diatweaks enable peek
```

## Options

On the same page, under **Options**:

| Option | What it does | To begin with |
|---|---|---|
| **Show Address Toolbar** | Show back, forward, reload and the address across the top of the card | On |
| **Genie effect** | The card bends as it travels, like a window going into the Dock. Switch it off for a plain zoom | On |
| **Darken the page behind** | How dark the page behind the card gets | 45% |
| **Speed** | How fast the card opens and closes, from 25% to 300% | 90% |

[Drag Links to Peek](Drag-Links-to-Peek) and [Peek from Pinned Tabs](Peek-from-Pinned-Tabs) are now standalone tweaks under **Links** for Dia's built-in Peek, and still open DiaTweaks' card while **Peek on Shift-Click** is on.

## FAQ

<details>
<summary><strong>Why doesn't Shift-click do anything right after Dia starts?</strong></summary>

Peek starts once you open or switch to a tab. Do that once and it works from then on.

</details>

<details>
<summary><strong>Can I have more than one card open?</strong></summary>

Yes, one per tab. Switching to another tab hides the current card without closing it so you can open a separate Peek on the new tab and return to the first one later.

</details>

<details>
<summary><strong>Can I use AI Side Chat on a Peek page?</strong></summary>

Yes. Press **⌘E** or click the **Chat** button in the toolbar to open AI Side Chat alongside the Peek card; the card resizes cleanly in the left pane and Chat reads the Peek page (including selected text) until you switch away or close Peek.

</details>
