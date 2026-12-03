Opens [Little Dia](Little-Dia) where and how big you last left it, instead of centred at the same size each time.

## Why use it

If you move or resize the small window as soon as it opens, this does it once. Skip it if you like it centred at the size you set with **Window Width** and **Window Height**.

## Turn it on

Open **Dia → Settings → Patches → Little Dia** and, under **Options**, switch on **Remember Size and Position**. Or run:

```sh
diatweaks enable littleDiaRemember
```

It's off by default and takes effect at once, with no relaunch.

## How it works

- Move or resize a Little Dia window, then close it. The next one opens with that size and position. That goes for a link from another app, **Open Link in Little Dia** and **File → New Little Dia Window**.
- A window you close without moving or resizing it changes nothing.
- If the remembered spot no longer fits on a screen, for example after you unplug a display, the window opens centred at the size in **Window Width** and **Window Height** instead.
- Changing **Window Width** or **Window Height** forgets the remembered spot, so the new size applies.
- One spot is kept for every profile.

## What it leaves alone

[Open Links from Tabs](Open-Links-from-Tabs) still opens its window over the page, and closing that window doesn't change what's remembered.

## Needs

[Little Dia](Little-Dia). Settings greys out this switch until that's on, and `diatweaks enable littleDiaRemember` offers to turn it on too.

## FAQ

<details>
<summary><strong>How do I go back to centred?</strong></summary>

Switch the option off, or change **Window Width** or **Window Height**.

</details>

<details>
<summary><strong>It opened centred even though I had moved it.</strong></summary>

The spot it remembered doesn't fit on any one screen now, for example because it was on a display you've disconnected, or ran across two displays. Move the window where you want it and close it to remember a new spot.

</details>
