Shows a tab's own title when it starts with invisible Unicode characters that make Dia show the domain instead.

## Why use it

Some sites, such as Feishu and Lark documents, start their page title with invisible Unicode format characters like a zero-width space, joiner, direction mark, or byte order mark. Dia then falls back to showing the domain in the tab instead of the page title. This strips leading runs of those characters as Dia reads the title, on every site, while leaving the page's own `document.title` and interior characters intact. A title made up solely of invisible characters is left unchanged so a tab never goes blank.

## Turn it on

Open **Dia → Settings → Patches** and switch on **Clean Tab Titles**. Or run:

```sh
diatweaks enable tabTitles
```

Reload open tabs after changing this setting.

## FAQ

<details>
<summary><strong>Does it change the page or document?</strong></summary>

No. It only filters the title string Dia reads for the tab. The page keeps its original `document.title`.

</details>

<details>
<summary><strong>Which characters does it strip?</strong></summary>

Leading runs of zero-width spaces and joiners (`U+200B`–`U+200F`), bidirectional formatting controls (`U+202A`–`U+202E`), invisible operators and format characters (`U+2060`–`U+206F`), and a leading byte order mark (`U+FEFF`). Only characters at the start of the title are removed; characters inside the title are untouched.

</details>
