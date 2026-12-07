Part of [Discoveries](Discoveries).

### SF Symbols differ between macOS versions

A symbol name that's new in macOS 27, such as `circle.on.app.liquid.glass.fill`, gives `nil` on macOS 26, and `+[NSImageView imageViewWithImage:nil]` throws, which took down the whole Settings pane. Give each icon older fallbacks and use the first that exists.

`/System/Library/CoreServices/CoreGlyphs.bundle/Contents/Resources/name_availability.plist` lists the year each symbol arrived, and its `year_to_release` maps each year to a macOS version (2025 is macOS 26, 2026 is macOS 27), so you can check a name without an older Mac.

### Glass hints instead of tooltips

macOS 26's hints, the glass bubbles with an arrow that System Settings shows, are an `NSPopover` with a label in it. A few things it needs:

- Give the content view its `fittingSize` as its frame, and the view controller its `preferredContentSize`, before showing it. Otherwise a wrapping label lays out at zero width and the popover opens as a tall sliver.
- `NSPopoverBehaviorTransient` closes it on any click, and the click still reaches what it was aimed at, such as a Settings row.
- An `NSTrackingArea` doesn't retain its owner. Keep the owner alive with the view, and remove the area before letting the owner go.

`DPSetHint` in StdPatch does all of this.

### Resizable turns on the green button

The Patches pane makes the Settings window resizable so it can grow taller, and that turns on the green button, which then zooms or goes full screen. Disable `NSWindowZoomButton` and set `NSWindowCollectionBehaviorFullScreenNone` while the pane shows, and put both back when it goes.

### Rows that appear slide over the row above

Unhiding a row in an `NSStackView` while an animation is running makes it ride down from the top of its group over the row above, and hiding one inside an animation fades it out while it moves, which leaves a ghost behind. Hide or unhide inside an `NSAnimationContext` group with a duration of 0 and `allowsImplicitAnimation` off, so only the rows around it slide. A row that appears starts at alpha 0 and fades in once the gap has opened, about 0.2 seconds later. Take its separator with it, the view before it in `arrangedSubviews`.

### Recording a shortcut

Settings' shortcut field, like the one on Dia's Shortcuts page, records with a local `NSEvent` monitor for key-down events while it's recording, and returns `nil` from it so the keys don't reach Dia. It saves the key code, the modifier flags masked to ⌘⌃⌥⇧, and the characters for showing it. Ask for ⌘, ⌃ or ⌥ unless it's a function key, or plain letters get taken from text fields. Delete clears it and Escape cancels. `DPShortcutField` and `DPShortcutMatches` in StdPatch do this.

### Sections and headings

Settings sorts its sections by the `order` of each section's first tweak, and lists Hide tweaks last in each, shortest title first. An option, a tweak with `requires`, shows on its parent's page instead, under a heading named by its own `section`, or **Options** if it has none. A parent's own rows go under the heading their view's `identifier` names. Options this Dia can't use go in **Not Available in This Version**, last.

### Folders and experimental tweaks

A tweak with `group` set shows inside a folder row, which sits where the group's first tweak would, in that tweak's section. The folders are the `DPFolders` table in `Folder.m`, each with its own icon and description: Pinned Tabs, Hide AI Prompts & Buttons and Password Managers. A tweak marked `experimental` stays out of Settings until **Show Experimental Tweaks** in **Home**, or **Show** at the bottom of **Patches**, is used, unless it's already on. Its options hide the same way.

### Previews

A tweak's preview comes from the wiki's `previews/` folder and is kept in `~/Library/Caches/DiaPatches/previews`. For your tab layout, then the other one, Settings looks for `<layout>-<key>-onoff.webp`, then `<layout>-<key>.mp4`, then `<layout>-<key>.png`. A copy already in the cache shows at once, with no request. Otherwise the names are fetched in turn: a 404 moves on to the next one, and any other failure shows nothing. A file is checked before it's saved, so an error page never lands in the cache: an `.mp4` must start with `ftyp` and an image must decode. Every installed DiaTweaks reads these files by name, so a file in `previews/` can't be renamed or removed without breaking that preview. Local tweaks have none.

An `-onoff.webp` is one image with the off state in the top half and the on state in the bottom. Settings cuts it in two and swaps the halves every second, by the clock, so every preview on screen flips together. The timer only runs while the window is visible. An `.mp4` is drawn frame by frame from an `AVPlayerItemVideoOutput` into a plain layer. An `AVPlayerLayer` can be handed to the display hardware, which draws black bars at the preview's edges.

The decoded images sit in an `NSCache` of six, keyed on path, size and modification time, so going back to a page doesn't decode them again. The tab layout is read once per turn, from the sidebar footer's `viewDidMoveToWindow`, and posted as `DPTabLayoutMayHaveChanged` to every preview that's listening, instead of each one reading it.

### Settings File

**Export…** and **Import…** in **Home** (`Config.m`) write and read one JSON file, `diatweaks-config.json` by default, and `diatweaks export` and `diatweaks import` use the same one: `{"version": 1, "tweaks": {…}, "settings": {…}}`. It holds the built-in tweaks' switches and settings. Local tweaks and the Local Tweaks switch aren't in it.

The file is read and checked once, so the preview and the import can't disagree about it. A wrong `version`, a stray top-level key, a value of the wrong type or a file over 1 MiB rejects the whole file, with up to five reasons. A key this version doesn't know is skipped and named, so a file from a newer DiaTweaks still loads.

Before anything changes, the alert shows both outcomes and how many values each would change. **Merge** sets what the file names and leaves the rest. **Replace All** also resets every tweak and setting the file doesn't mention to its default. If nothing differs, the alert says it already matches. If the file turns on Launch Flags or sets any, the alert adds that Launch Flags opens Dia with extra options, so only import them from someone you trust. After an import, the tweaks that need a relaunch are named, with **Relaunch Now**.

### Local Tweaks is a page of `.rows`

A patch's page is its switch, its option groups, then what its `rows` hook returns. A plain row from `rows` joins the group its `identifier` names, or **Options** if it has none. A whole group (`DPGroup`, a `DPFillView`) is added as it is, below the others, under a heading made from its `identifier`. Most patches return a row or two. Local Tweaks (`Local/UI.m`, `.rows = DPLocalRows`) returns nothing but groups, so the page is **Installed**, **Available**, **Manage** and **Build & Apply**, plus **Safe Mode** when local tweaks were turned off after a crash.

Nothing owns the page's controller, so the **Installed** group keeps it alive with an associated object, and it listens for `DPPatchesDidChangeNotification` to refresh. **Available** shows the saved copy of the catalog first, then asks GitHub for `tweaks/index.json` in the background with the saved `ETag`, so an unchanged list costs a 304. With no saved copy it says it's checking, and if the request fails the row says why, with **Retry**. Rows are only rebuilt when what they show has changed.

### Making Patches open quickly

The Patches pane lists 69 rows: 66 tweaks and 3 folders, out of 112 tweaks and options in 13 sections. The other 46 are options and folder members, built only when you open their page. Building the pane and laying it out took about 370 ms. What cost most:

- `-[NSSwitch intrinsicContentSize]`, about a quarter of layout. Every switch here is the same small one, so cache it.
- `NSBox` separators. A one-point view with `separatorColor`, its `alignmentRectInsets` set to (0.5, 0, -0.5, 0), draws the same line in the same place.
- Building a new symbol image per row. Look each one up and size it once, with `-imageWithSymbolConfiguration:`, and share it.

Laying a view out before it's in the window doesn't carry over: adding it costs about as much again. Adding it hidden as Settings opens and showing it on click takes about 5 ms.

### Hiding Dia's own rows

The sidebar (`Preferences.SidebarListView`) doesn't implement `-tableView:heightOfRow:`, and Shortcuts and Advanced are `NSTableView`s too. `-hideRowsAtIndexes:withAnimation:` hides rows in all of them. Unhide with the table's own `hiddenRowIndexes`: indexes saved earlier can point past the end after the list changes, and unhiding those crashes Dia.
