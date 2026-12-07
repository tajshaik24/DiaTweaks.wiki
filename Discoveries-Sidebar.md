Part of [Discoveries](Discoveries).

### The sidebar that floats over the page

While tabs are hidden, it's `FloatingSidebarContainerView`, a separate popover with its own tint and effect views. Restyle it on its own, not through the window.

### Dia sets its corner radius outside layout

A layout hook alone loses the change half the time. Watch the layer's `cornerRadius` with KVO, and reapply when it changes.

### The header stack keeps room for hidden views

Hiding the traffic lights (`ARCUI.WindowStandardButtons`) leaves a gap. `-setVisibilityPriority:NSStackViewVisibilityPriorityNotVisible forView:` closes the gap and can be undone. Changing `detachesHiddenViews` drops the view from the stack for good.

The stack also keeps its 18 pt leading inset once the traffic lights are gone, so the profile button ends up 12 pt in from the pinned tabs. Move the stack in the header's own layout, after Dia has placed it, so no other stack view is touched.

### Dia hides some header views as the window appears

In Dia 1.56 it hides the recent tabs button that way, but only if the button says it's showing. One a tweak already hid gets skipped, and comes back as a second button when the tweak is turned off. Until the window is visible, answer `NO` from `-isHidden` to callers in Dia's own code (`dladdr` on the return address) for views the tweak hid. Answering AppKit too shows the view, and answering after the window shows leaves an empty space where the view was.

### Profile dots

`SpaceSwitcherItemView` redraws selection in `-updateLayer`, not `-layout`. Dia also moves the items outside layout, so spacing changes belong in `-setFrame:`. Profiles are keyed by `spaceID`, which survives renames.

The footer centers `SpaceSwitcherView` between its Chats and Recent Tabs buttons, so hiding one of them pulls the dots off center. After the footer lays out, give the switcher the wider of its two gaps on both sides.

### Pinned tab border

The colored border round the selected pinned tab is its own view, `SelectionOutlineView`, inside each `TabDockItemView`.

### The tab list

It's a collection view, `TabList.TabListView.CollectionView`, laid out by `TabList.TabListCollectionViewLayout`. Section 0 is the pinned tabs and folders, and its last item is a short row that draws the line under them (Dia's Close All line). Section 1 is today's tabs and section 2 is New Tab. The profile is `viewModel.delegate.spaceID` on the `TabList.TabListView`.

### Moving rows in the tab list

Wrapping the layout's `-prepareLayout`, `-layoutAttributesForItemAtIndexPath:`, `-layoutAttributesForElementsInRect:` and `-collectionViewContentSize` moves rows without Dia knowing. A hidden row should be left out of the elements in a rect, or the list keeps a see-through view for it that still catches the pointer. Animate with `performBatchUpdates:` on the list's animator, invalidating the layout inside it.

### Drops follow Dia's own layout

Dia works out where a dragged tab lands from its own row positions, so with rows moved, wrap the `TabList.TabListView` dragging methods and hand Dia an `NSProxy` of the drag with the pointer moved back. Dia's `ArcDraggingInfo` asks `draggingDestinationWindow` right before `draggingLocation` when converting screen coordinates, so the proxy answers that pair with the real pointer and gives the shifted location otherwise, and afterwards only shifts `ArcDraggingWindow` subviews whose frame Dia actually moved during the callback so reordered rows don't shake. Dia pins a tab dropped above the middle of the first tab after the line.

### Measuring the Pinned line from Dia's own rows

Each space has its own `TabList.TabListView`, and Collapse Pinned Tabs keeps one header and one folded state per space. It finds where the Pinned line goes from the layout's rows: the first row's frame, the short row that draws the line, and the most common row height. It has to ask Dia's own `-layoutAttributesForItemAtIndexPath:` and `-layoutAttributesForElementsInRect:`, not whatever other hooks put on top of them. Frozen or parked rows from the command bar come back already moved, and measuring those feeds the shift back into the next measurement.

### Dia reads its cached rows directly

The pill that scrolls to the active tab, that scroll and the New Tab footer read the layout's cached `NSCollectionViewLayoutAttributes` directly, not through the hooked methods, so rows moved only in the hooks stay where they were for them. Collapse Pinned Tabs offsets the cached rows and the layout's `contentHeight` itself, and marks each attributes object it has shifted. Dia can rebuild the cache without the hooks, and the mark tells a shifted cache from a fresh one, so rows are shifted once and never twice. Dia judges the active tab against the rows only when something moves, so after the shift changes the tweak sends the `TabListView` a `-scrollViewDidScroll` on the next turn to make it judge again.

### Profile colors

Profile Color Picker keeps its colors in DiaTweaks' own settings, as `profileColors`, a dictionary from a profile's `spaceID` to a `#RRGGBB` string. Dia's own profile pane, `Preferences.DiaProfileDetailPreferencePaneViewController`, builds a `SettingsFormGroupView` with a `ColorPalette.ThemePickerView`, and the tweak adds a custom swatch circle at the end of the picker's stack that opens a popover with a color-wheel button, a `#RRGGBB` field and a clear button. While a custom color is set or the popover is open, it clears `isSelected` on Dia's `ThemeOptionButton` swatches; when restoring Dia's preset ring, it derives the enum tag offset from the runtime span of `ThemeOptionButton`'s `theme` ivar (8 bytes before the next ivar, since Dia 1.61 changed the struct's size). Clicking one of Dia's swatches (`-themeClicked:`) clears the custom color.

The window's tint is a gradient layer inside `WindowBackgroundOverlayTintView`'s `ARCUI.GradientView`. The tweak swaps that layer's `colors` for two shades of the hex, the top one lightened toward white, at an alpha that follows the tint's intensity, and keeps Dia's colors to put back. The intensity is a `Double` 0x18 bytes past the start of the tint view's `tint` ivar. Where Dia has the gradient at zero alpha, as for its Neutral color, the tweak raises that too. A window's profile comes from the selected item of its `SpaceSwitcherView`, from the page indicator dot's `focusedSpaceID` with tabs at the top, or from the window controller's `committedFocusedSpaceID` and `initialFocusedSpaceID`. Private windows are left alone.

### Deleting a profile

Dia deletes a profile properly from one place, Settings → Profiles, where right-clicking a row of the `ProfilesTableView` offers **Delete Profile…** and a confirmation sheet follows. Delete Profile from Sidebar adds its own **Delete Profile…** after Profile Settings in the sidebar's right-click Edit Profile submenu, by hooking `-menuForEvent:` on `SidebarRootView`, the sidebar container's root view and the top tab strip. Choosing it takes that same route out of sight. It opens Settings at alpha 0, ignoring the mouse and with no open animation, hidden before AppKit orders it on screen because on the first open in a session Dia makes the window inside `sendAction:`. It finds the profile's row by its label, never by position alone, since another profile can share the name. It gets the row's menu with `-menuForEvent:` and a synthetic right-click, and performs Dia's own item.

The confirmation sheet has to name the profile, with curly quotes or straight, or the tweak cancels it. Settings is put back afterwards with `-orderOut:` rather than closed, as closing it breaks its panes and toolbar for the next open.

### Opening the sidebar without the wait

A hidden sidebar or top tab bar opens when the window controller's hover decision sees an edge region reach `.hasLingered` (2) or `.hasStopped` (3). Open Sidebar Instantly changes the two compare instructions in that decision, a `cmp` and a `ccmp` against 1, to compare against 0, so the first touch of the edge counts. It used to shorten `ARCUI.MouseListener`'s shared 0.08 second wait instead, but that wait also times tab hover cards, pinned tab cards and folder popovers, so those lost their delay too. That decision is the sidebar's alone, so nothing else loses its delay.

The place is found by the 27 instructions around it, searched near where it sat in earlier builds and then through all of `__text`, and used only when exactly one match turns up. Dia 1.59.0 has one.
