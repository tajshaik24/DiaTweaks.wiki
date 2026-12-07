Part of [Discoveries](Discoveries).

### Tab order

`appleScriptWindows` and then `appleScriptTabs` list tabs in on-screen order, with `tabId`, `URL` and `close:`.

### Moving tabs

The browser delegate can create tab groups, add and remove tabs, and run `moveTabGroupWithId:toNewIndex:`. The group index counts from the first unpinned tab. To move a single tab, put it alone in a temporary group, move the group, then ungroup it.

### Front window

The key window is often Settings or a popover. Walk `NSApp.orderedWindows` front to back for the first browser window.

### Tab switcher (⌃⇥)

`RecentTabsWindowController` keeps its list in `viewModel.stateSubject.currentValue`, and doesn't refresh while open. It commits as soon as a ⌘ flag change arrives, before local event monitors run. To catch ⌘W in it, hook `-[NSApplication nextEventMatchingMask:untilDate:inMode:dequeue:]`.

### Downloads

Dia opens the downloads list itself when a download starts, usually while the click on the page's link is still the current event. To tell that apart from the user asking, check the click is on the button, and count `-accessibilityPerformPress` too, as VoiceOver and Full Keyboard Access use it.

### Native messaging hosts

They're started with `posix_spawn`. Interposing it lets a tweak start a different helper.

### A tab's page

A sidebar tab is a `TabUI.TabView`. Its `contentViews` hold a `TabContentView` per page (more than one for a split), and each one's `viewModel.delegate` is a `TabContentController` with the tab's `contentID` and `webContentURL`. It doesn't lead to the page itself, an `ArcWebContents`, and none of the page's own IDs match the tab's `contentID`. What does match is the pane the page is shown in: the page's `nativeView` sits inside a `ContentPane.ContentPaneView`, and that view's `contentPaneID` is the key of `contentViews`. Collect pages from `-[ArcWebContents setVisibility:]`, which every page gets, note each one's pane then, and look a tab's page up by that ID. Match by URL only as a last resort, and only when one tab has that address.

In Dia 1.60+, a single-pane `TabContentController` can omit `webContentURL`. Read `attributesController.active.url` on the pane's `TabContentView` first and fall back to the tab's entry in `appleScriptTabs`, and for a pinned tile check `contentID` and `contentPaneID` on the `TabContentController` when the `contentControllers` key doesn't carry the UUID.

### Unloading a page

`-[ArcWebContents discard]` asks Chromium to drop the page. The answer comes to the page's delegate, `ADK.WebContentChromium`, as `-webContents:finalizeDiscardRequest:` with a `BOOL`. Chromium says no for a page playing audio or one on screen. `-visibility` is 0 hidden, 1 occluded or 2 visible.

### Closing a page

A page made with `createWebContents:` is closed with `-close`. With some extensions installed (Quillbot is one), closing a page that still shows a site crashes Dia inside ArcCore, on a null pointer. Dia closes its own tabs with `-closeWithForegroundCommitTiming:1`, but that crashes too, and so do closing later or closing right after starting a load of `about:blank`. What works is loading `about:blank`, waiting until the page's `url` is `about:blank` (about 50 ms), and only then closing it.

### Unloading a pinned tab

A pinned tab is either a row, a `TabView` whose content view has `isInFavoritesOrPinnedContainer` set in its attributes, or a tile, a `TabUI.TabDockItemView` whose controller lists its pages in `contentControllers` rather than `contentViews`. One that isn't open has no page, and its attributes have an empty `activeURL`. A tile's page is found by its pane, as for any tab. A row with no page recorded is unloaded in place by calling `-closeButtonClicked` on its content view with the controller's `requestedCloseButtonStyle` set to 1 (the style that keeps the tab) for that one click, and putting Dia's value back right after. Dia doesn't lay out a hovered tab again after the page closes, so ask for a layout a quarter of a second later.

### ⌘W on a pinned split

⌘W goes to `-[Window.PlatformWindowController closeFocusedContent:]`. A split in the pinned row or at the top is one `TabView` with a `TabContentView` per pane, and a favorite or pinned tile is a `TabDockItemView` with one entry per pane in `contentControllers`. When the tab in front belongs to one of those, running the item's own right-click **Close** unloads both panes where they are and keeps the split together. Sheets, the command bar and Peek cards take ⌘W before the window does, so leave those alone. Dia leaves a pinned split's icon slot empty, so a tweak that wants one puts a `rectangle.split.2x1` symbol in the content view's `standardIconView`, remembering what was there to put back.

### Selecting a tab doesn't lay it out

The tab's view doesn't get `-layout` when it's selected, so a tweak can't notice there. Its page's `setVisibility:` with 2 is the cue. Whether a tab is selected is in its `viewModel.stateSubject.currentValue`, as `selectionStyle`.

### Menu icons on macOS 27

An `NSMenuItem`'s image is hidden unless its `preferredImageVisibility` is `.visible`. Dia's own tab menu items set it, so an added item without it shows no icon and sits further left than the rest. The property is new in the macOS 27 SDK, so a build with an older SDK, like the one CI uses, doesn't know it: set it by name, `[item setValue:@1 forKey:@"preferredImageVisibility"]` inside `@available(macOS 27, *)`, where 1 is `.visible`.

### Where a link goes

Every link and `window.open` is asked about in `-[ADK.WebContentChromium webContents:decidePolicyForNavigationAction:]`, which returns a disposition: 0 ignore, 1 this tab, 2 a new tab in front, 3 a new tab behind (⌘-click), 5 a new window (Shift-click) and 6 a popup (`window.open` with a size). The action's `navigationDisposition` is what the page asked for. To make a new-tab link stay in its page, pass Dia an `NSProxy` around the action whose `navigationDisposition` is 1: no other page is made, and tweaks that look at links, like `Patches/Peek`, see an ordinary link. A popup with a size skips this and opens its own window, which sign-in pages need.

### A new tab from a popup window

A popup window has no tabs, so a new-tab link in it opens a tab in a normal window and brings that window forward. Little Arc opens such links in hidden tabs instead, so ⌘W shows the page before.

### `didCreateNewWebContent`

`-[ADK.WebContentChromium webContents:didCreateNewWebContent:targetURL:disposition:]` is shared by every page. Its first argument is the page that opened the new one, an `ArcWebContents`; `self` isn't.

### Coming forward for a link

A link clicked in another app makes macOS bring Dia forward before the link arrives. With Dia hidden, it comes in this order, about 100 ms apart overall: will unhide, did unhide, will become active, did become active, and only then the `GURL` Apple event. Every window shows for that moment. To show only some, make the others see-through in `NSApplicationWillUnhideNotification` (`alphaValue` 0), and put them back after the event, or after a quarter of a second if none comes.

### Dia 1.59's own Peek

Dia 1.59 has a Peek of its own, in the `TabPresentation` module. Each tab's `TabPresentationController` keeps a `peekController`, a `TabPeekController` with a `viewModel`, a `phase`, the `sourceContentPaneID` of the page the link came from and a `dismissalGesture`. On screen it's a `WorkspacePeekViewController` whose `hostView` is a `WorkspacePeekHostView`, with a `backgroundView`, a `cardView` and a `contentContainerView`. The host view also holds `sourceRectInWindow`, `sourceCornerRadius` and `sourceSnapshot` for the opening, and `dismissalProgress` and `contentTugAmount` for the way out. A `PeekHost` holds the controller, the background view and the transitions, and a `PeekTransitionCoordinator` records the `source` and the click's `locationInWindow`.

Older Peek code is still in the binary: a `Dialog.PeekWebViewController`, and a `legacyPeekHost` and `isPresentingLegacyPeek` on `PlatformWindowViewController`. Future Peek tweaks will build on the new classes instead of keeping a card of their own, so `Patches/Peek`, DiaTweaks' own card, is deprecated and turned off in 1.2.

In Dia 1.61, `PeekHostView` moves `transitionView`, `cardView`, `contentContainerView` and `transitionSourceImageView` into `$__lazy_storage_$_*` ivars and renames `expanded` to `isExpanded`. A Peek opened without a source snapshot leaves `transitionSourceImageView` nil until needed, so host checks shouldn't require it.

### Turning Dia's Peek on

Two Tabs settings do it, both saved in Dia's global key-value store: `shiftClickOpensPeek`, "Open Peek when clicking links with Shift held", and `linksOpenInPeekByDefault`, "Open Peek for links to other sites". Dia's analytics have `PeekOpenedEvent`, `PeekExpandedEvent` and `PeekClosedEvent`, with a `PeekOpenSource` and a `PeekExpansionDestination`, and the names `peekShiftClick` and `peekAutomatic` sit among those of the other Tabs toggles, such as `colorMatching` and `autoCleanTabs`. The settings pane shows its Peek section only while `showPeekSettings` is set. TabPresentation has `PeekLinkRequest` and `PeekLinkDestination` types for the links, and `WindowBrowserContextController` keeps `pendingPeekRequests`.

Once Peek is open, the pane's controls offer `expandPeekIntoNewTab` and `expandPeekIntoSplitView`, and `TabPaneController` watches the shortcut for the first. After one Escape, Peek's close button waits for a second Escape or a click.

### Side chat beside a page

Dia docks Side Chat in a `Window.AssistantSidebarViewController`, laid out by an `AssistantSidebarLayoutCoordinator`, with the chat itself in an `AssistantSidebarContentContainerView`. The coordinator's `-containerViewResized:` takes the resize notification of the chat's container, so it's the cue for anything that has to sit beside the chat. Edge-to-Edge finds the chat's card among the page container's subviews as a rounded, masked view taller than half the page and wider than a quarter of it. Dia lets the docked chat shrink to 320 pt even on wide windows, and from 1280 pt wide that's no longer more than a quarter, so the width test is capped at 240 pt. Hidden views are skipped.

Chat's reads of the page go through ArcCore. The text comes from `-[ArcBrowserContextPageContentExtraction getExtractedContentForWebContents:completion:]`, and the rest from the `ArcWebContents`: `executeJavascript:completion:`, `selectedText`, `captureViewport:`, `captureFullPage:`, `captureRegion:completion:`, `contentsMimeType`, `pdfController` and the accessibility tree. `Patches/Peek` answered each of those with the card's page while a card was open, and sent KVO change notifications for the source page's `selectedText` and `inputEvent` when the card's selection, address or loading state changed, so Dia's cached scrape refreshed.

### Little Dia is a popup window

Only Dia's browser engine can make a small window, so Little Dia ships a tiny extension, "DiaTweaks Little Dia". It's written to a folder named after a hash of its worker script, because Chromium keeps an extension's worker from its first run, and loaded with `--load-extension`. An unpacked extension's ID is the first 16 bytes of the SHA-256 of its folder path, written with the letters a to p, so it can be worked out without asking Chromium.

A link goes in as one line of JSON, sent with the browser's `-triggerExtensionOmniboxInput:inputText:disposition:`. The worker's omnibox listener turns it into a `chrome.windows.create` of type `popup`, at the frame in the request, and drops it once the request's `until` time has passed, so a late one can't open a second copy after the link fell back to a tab. Chromium crashes on input for an extension that isn't loaded and on, as after it's turned off in Extensions, so look at `isExtensionSystemReady` and the extension's `enabled` from `-getExtensionInfo:` first. The window that appears is a `Popup.PlatformPopupWindow`. It's matched to the request by address, falling back to the host in case the site redirects.

### Links from other apps arrive two ways

A link clicked in another app usually comes as the `GURL` Apple event, handled by `OpenURLClient.OpenURLEventManager`'s `-handleEvent:withReplyEvent:`. On a cold launch, or a direct Launch Services open, it can reach the app delegate's `-application:openURLs:` before the event manager has registered, so Little Dia hooks both. The event's direct object can be a list of links, and each one opens its own window. Only `http` and `https` links are taken. Links Dia sends itself are left alone, which is how one Little Dia hands back opens as a tab, and so are links opened with Option held.

With Dia hidden, Little Dia orders the other windows out before it routes the link, so `NSApp.orderedWindows` has no browser window by then. To find a browser to send the request through, look at the windows it put away first, then at any other visible or minimised window that isn't a Little Dia one.

### Windows behind Settings look inactive

Settings is a window of Dia's own, so while it's key, macOS draws the browser windows behind it with the inactive look. AppKit asks `-[NSWindow _hasActiveAppearance]` and `-hasKeyAppearance` on every draw, and Keep Windows Active answers yes for every titled, non-panel window that isn't Settings. The same answers cover the time Settings is key even with the tweak off, so those windows keep their shadow, sidebar color and buttons. Settings is told by its content view controller or its toolbar's delegate. The answer comes from two flags, set from the key window notifications, and a refresh is queued once on the main queue, only touching a window whose answer changed.

### Adding items to Dia's tab menus

Dia builds the tab menu's items in a menu of its own, lets go of it and moves the items into Tabs. Hooking `-addItem:` and `-insertItem:atIndex:` to place an item of your own autoreleases that menu, so it's still alive when Dia moves the items, and `-[NSMenu insertItem:atIndex:]` throws "Item to be inserted into menu already is in another menu". It quit Dia with Group Tabs by Domain on. Placing the item inside its own `@autoreleasepool` lets the menu go as soon as Dia lets go of it.

The hook ignores its own inserts with a flag, and an exception from AppKit in the middle left that flag set, so every later menu was skipped. Clear it in `@finally`.

### Launch flags

Dia passes its arguments to Chromium through `ArcBrowserApplicationConfiguration`'s `-init:argv:profilePath:applicationID:…`, so changing `argv` there changes the flags Chromium starts with. Apps opened from the Dock or a link start with none of their own, so this is the place to add them. Chromium keeps only the last of a flag, so `--enable-features=`, `--disable-features=`, `--load-extension=` and `--host-resolver-rules=` given more than once are merged into one, with repeated values dropped. Item 0 of `argv` is the program, so every loop stops before it.

A relaunch Dia starts itself repeats the flags it ran with. The flags added last time are saved in the settings, so they're taken out of `argv` first, which makes removing a flag really remove it. A paused Dia drops them too.

### The Morning Brief's language

The Morning Brief's instructions live in `Contents/Resources/agent-server-resources/dist/prompts/skills/morning-brief/SKILL.md`, and Dia 1.61 adds `brief-stories/SKILL.md`, `brief-stories-preview/SKILL.md` and `dist/prompt-bundle-configuration.json`. None of those prompts names a language to write in. When `diapatch` builds the patched Dia, it strips any trailing `## Output language: ` section from each present brief skill file, appends a new one with the chosen language and fixed wording that overrides the language of the examples and sources, and writes `[]` to `prompt-bundle-configuration.json` (keeping the original at `.diapatch-orig` to put back when the tweak is off) so the bundled list doesn't shadow the edited files on disk. It's the prompt files that change, not the Mach-O, and the dylib checks all present files against that heading to see which language the installed Dia writes in.
