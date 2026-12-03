Deletes a profile from the sidebar's right-click menu, so you don't have to open Settings to do it.

## Why use it

Dia only deletes a profile in **Settings › Profiles**, which is a trip away from the sidebar you're already in. This adds **Delete Profile…** to **Edit Profile** in the menu you get by right-clicking the sidebar or the tab bar.

It runs Dia's own delete, so a profile goes the way it would from Settings. Dia still asks you to type the profile's name first, and it still won't delete the last profile a window has.

## Turn it on

Open **Dia → Settings → Patches** and switch on **Delete Profile from Sidebar**. Or run:

```sh
diatweaks enable deleteProfileMenu
```

Then right-click the sidebar or tab bar, choose **Edit Profile › Delete Profile…**, and type the profile's name in Dia's confirmation.

## FAQ

<details>
<summary><strong>Which profile does it delete?</strong></summary>

The one the window is using, the profile **Profile Settings** opens. The item only appears when the window has more than one profile, since Dia won't delete the last one. Private windows have no profiles, so they don't offer it.

</details>

<details>
<summary><strong>Where does the profile go?</strong></summary>

The same place it goes from Settings. Nothing of Dia's is edited by hand: the tweak opens Settings out of sight, runs Dia's own delete, and puts Settings back, so the confirmation and the cleanup are Dia's.

</details>

<details>
<summary><strong>Does it touch my other profiles?</strong></summary>

No. Only the profile you confirm is deleted. If you cancel, or close the confirmation, nothing changes.

</details>
