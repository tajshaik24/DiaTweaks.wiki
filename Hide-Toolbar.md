
Hides the bar above the page with the address, navigation buttons and extensions, and moves the page up into its place.

![Hide Toolbar](https://raw.githubusercontent.com/wiki/JaceThings/DiaTweaks/previews/vertical-hideToolbar.webp)

## Why use it

The toolbar takes a strip of height from every page, and you may rarely use it if you open sites from the command bar or the sidebar.

- If you want the most page possible, or a focused, Arc-like window, hide it.
- Pair it with the options below so the toolbar comes back when you need the address.
- Skip it if you click the toolbar's buttons all day.

## Turn it on

Open **Dia → Settings → Patches** and switch on **Hide Toolbar**. Or run:

```sh
diatweaks enable hideToolbar
```

## Options

On the same page, once it's on:

**Showing the Toolbar**

- [Keep Bookmarks Bar](Keep-Bookmarks-Bar) keeps Dia's bookmarks bar showing at the top of the page.
- [Show Toolbar on Hover](Show-Toolbar-on-Hover) shows the toolbar while the pointer is at the top of the page.
- [Show Toolbar on New Tabs](Show-Toolbar-on-New-Tabs) keeps it on new tab pages.
- [Toggle Toolbar Visibility](Toggle-Toolbar-Visibility) hides or shows it with a shortcut, ⌃D unless you set another.
- [Show Toolbar with Sidebar](Show-Toolbar-with-Sidebar) shows it while the sidebar is open.
- [Show Toolbar with Tabs at the Top](Show-Toolbar-with-Tabs-at-the-Top) keeps it showing while your tabs are at the top.

**While It's Hidden**

- [Show Loading Progress](Show-Loading-Progress) shows Dia's loading glow along the top of the page. It's on by default.
- [Hide Site Color in Tab Bar](Hide-Site-Color-in-Tab-Bar) keeps the selected tab at the top in the page's color.

## Works with

- [Command bar](Open-New-Tabs-in-Command-Bar) opens ⌘L's bar over the page, where a new tab's opens, while the toolbar is hidden.
- [Hide Sidebar Button](Hide-Sidebar-Button) and [Hide Chat Button](Hide-Chat-Button) are greyed out in Settings while this is on, because their buttons are hidden with the toolbar.

## FAQ

<details>
<summary><strong>Where did the bookmarks bar go?</strong></summary>

Dia puts it right under the toolbar, so it hides too. With [Show Toolbar on Hover](Show-Toolbar-on-Hover), it comes back with the toolbar. Switch on [Keep Bookmarks Bar](Keep-Bookmarks-Bar) to keep it showing.

</details>

<details>
<summary><strong>Can I still click at the top of the page?</strong></summary>

Yes. The hidden toolbar doesn't take clicks, so the top of the page works as usual.

</details>

<details>
<summary><strong>What if a site asks for permission?</strong></summary>

Dia anchors its Allow and Block prompt to the toolbar's site controls, so the toolbar opens while the prompt is up and hides again when you answer or dismiss it. The page moves down with it while it is open.

</details>
