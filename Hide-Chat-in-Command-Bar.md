Hides the chat bar under the input (Add tabs or files, dictation and Go) and the chat suggestions in Dia's command bar. Pressing Return still opens the site or search you typed.

## Why use it

If you use the command bar only to open sites, switch tabs and search the web, the chat row and the chat suggestions take up space on every keystroke. Hiding them keeps the bar focused on navigation. Skip it if you start chats from the command bar.

## Turn it on

It's off by default. Open **Dia → Settings → Patches**, find **Command Bar**, and switch on **Hide Chat in Command Bar**. Or run:

```sh
diatweaks enable hideCommandBarChat
```

## Works with

[Turn Off AI](Turn-Off-AI). Turn Off AI already hides the chat controls and chat suggestions in the command bar, so Hide Chat in Command Bar has nothing extra to hide while it's on.

[Compact Command Bar](Compact-Command-Bar) and [Open New Tabs in Command Bar](Open-New-Tabs-in-Command-Bar). Hide Chat in Command Bar works on its own, so you don't need Compact Command Bar on with it. It covers the same bar they do: the one from ⌘L, the one on the new tab page and the one that Open New Tabs in Command Bar opens over the page. Compact Command Bar keeps Go beside the input, and this hides Go too.

## FAQ

<details>
<summary><strong>Do Return and web search suggestions still work?</strong></summary>

Yes. Press Return to open the site or search you typed. Searches, links, history and open tabs show as before. Only the chat row and the chat suggestions go.

</details>

<details>
<summary><strong>Does chat still work outside the command bar?</strong></summary>

Yes. Chat beside the page, the Chat button and Ask Dia when you right-click selected text are untouched. This only hides the chat row and the chat suggestions inside the command bar. To remove Dia's AI everywhere, use [Turn Off AI](Turn-Off-AI).

</details>
