Adds a full macOS color picker and `#RRGGBB` hex field in Profile Settings so each profile can use any tint color instead of only Dia's eight presets.

| Tabs in the sidebar | Tabs at the top |
|:---:|:---:|
| ![Profile Color Picker off, then on, with tabs in the sidebar](https://raw.githubusercontent.com/wiki/JaceThings/DiaTweaks/previews/vertical-profileColorPicker.webp) | ![Profile Color Picker off, then on, with tabs at the top](https://raw.githubusercontent.com/wiki/JaceThings/DiaTweaks/previews/horizontal-profileColorPicker.webp) |

## Why use it

Dia's built-in profile settings limit you to eight preset swatches.

- Handy when you separate work, client, or personal profiles and want to match exact brand colors.
- Supports both macOS's color picker (wheel, sliders, palettes, and eyedropper) and direct `#RGB` or `#RRGGBB` hex entry.
- Works with Dia's intensity dial, light and dark mode, Window Material, and Private Window Theme.

## Turn it on

Open **Dia → Settings → Patches** and switch on **Profile Color Picker**. Or run:

```sh
diatweaks enable profileColorPicker
```

Then open **Dia → Settings → Profiles**, choose a profile, click the **+** swatch at the end of the theme row, and pick a color from the color wheel or type a hex code in the popover. Click the **×** button in the popover (or choose any built-in swatch) to return to Dia's preset.

## Works with

- [Window Material](Window-Material) tints the chosen material or Liquid Glass with your custom profile color.
- [Private Window Theme](Private-Window-Theme) copies your custom profile color to private windows.

## FAQ

<details>
<summary><strong>Does it change Dia's profile database?</strong></summary>

No. Dia's profile database only accepts its eight preset names, so custom hex colors are saved separately in `com.diapatches`. Turning the tweak off, pausing tweaks, or uninstalling DiaTweaks leaves your profiles untouched and restores Dia's built-in preset immediately.

</details>

<details>
<summary><strong>Does Dia's intensity dial still work?</strong></summary>

Yes. Clicking the active colored swatch still opens Dia's intensity dial, and spinning it adjusts the strength of your custom color in real time.

</details>

