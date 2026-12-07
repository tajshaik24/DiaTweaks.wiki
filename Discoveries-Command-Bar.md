Part of [Discoveries](Discoveries).

## The new tab page's bar

### It works on its own

The bar on the new tab page is `AssistantPanelUIBase.AssistantPanelRootView`. Moved into another view, even with its tab in the background, its suggestions, chats, `@` and `/` keep working, and what it opens loads in its own tab. Its "Add tabs or files" button only opens its menu while the new tab page shows, but typing `@` opens the same menu.

### Only a backdrop layer blurs the page

Snapshots and `CIFilter` backgrounds can't see web content, which Chromium's GPU process draws. A private `CABackdropLayer` with a `gaussianBlur` `CAFilter` can.

### Going back before the first draw

Focusing the previous tab from the new tab page's `-viewDidMoveToWindow` keeps the new tab page from ever showing. But Dia, still switching tabs, then takes the page's `WebContentsHostView` out of the window. The page keeps showing through Chromium's compositor layer but takes no clicks.

The fix is to add the view back before the window draws (a run loop observer on `kCFRunLoopBeforeWaiting`), pinned to its parent with constraints.

### Overlays should live in the page's card

Dia animates the card's layer when the sidebar slides, so a view placed from outside jumps to the end straight away. A subview of the card moves and clips with it.

### Closing a window's last tab

Dia opens the new tab that replaces it before the old one is gone, so for a moment both are in `appleScriptTabs`. The Close Tab shortcut in `NSApp.currentEvent` is the only sign of a close at that moment.

Closing a window's only tab closes the window, and Dia quits with it. A command bar opened on that tab should blank the page when it's dismissed, not close the tab.

### A restored bar is laid out narrow first

On a new tab restored at launch, Dia first lays the bar out 28 pt wide, which wraps the input to 87 pt instead of 23. A height measured then is wrong, so measure it again whenever the bar's width changes.

### Shortcuts before Dia

A local `NSEvent` monitor sees a menu's shortcut before the menu does, and returning `nil` stops it. The sidebar's New Tab button is `TabList.NewTabCellView`, which acts on `-mouseDown:`.

### Setting what's typed

The bar's text is an `NSTextView`. `-insertText:replacementRange:` over its whole `string` changes it as typing would, so the suggestions follow, and `-selectAll:` then leaves it selected to type over.

### A closed bar tab isn't a closed last tab

DiaTweaks keeps each window's last two active tabs, and a new tab whose previous one has vanished from `appleScriptTabs` reads as the replacement for a closed last tab, like the Close Tab shortcut does. Cancelling the bar closes the bar's own temporary tab, whether by Escape, a click outside, a switch of space or tab, or a dropped spare. If its ID stays in that pair, the next ⌘T finds a previous tab that's gone, takes it for ⌘W on the last tab and leaves the new tab blank instead of opening the bar. `DPCloseBarTab` takes the bar's tab ID out of the recent tabs first, then closes it.

### Typing while a blank tab is open

With Hide New Tab Until Opened on, a blank tab the bar leaves behind, as when it's dismissed on a window's only tab, has no bar until the first printable key opens one. That key can be meant for another field, such as Find or the address bar, and the bar would take it. It now opens only when the first responder isn't a text field outside the blank tab's own page, isn't in the Side Chat panel and isn't inside a Peek card. Keys with ⌘ or ⌃ never open it.

### Keeping a spare tab ready

Open the Bar Instantly makes a new tab ahead of time. Once Dia has been idle for two seconds over a page, in the sidebar layout, with no sheet or popover up, it sends the New Tab menu item's own action and parks the bar that opens, hidden, with the keyboard handed back to the page. ⌘T then only has to show it. It's never made in full screen, because switching to the new tab leaves full screen.

A spare left behind by a quit or a crash is a real empty tab. Its ID is saved in the settings (`commandBarSpares`, and `commandBarOpenTabs` for a bar that's open), and after the next launch the tweak closes any still empty, again at 3 and 12 seconds because Dia restores tabs over its first few seconds. It leaves one that's a space's only tab, and the one in front if the bar has text or there was input in the last 5 seconds.

### Switching spaces with the bar open

Each space is a profile with its own list of tabs: `appleScriptTabs` on the window has the front space's, and `appleScriptProfiles` has each one's. Once another space comes forward, the bar's tab isn't in the window's list any more, so `DPScriptProfileHolding` finds the space that still lists it. With Hide New Tab Until Opened on, the bar closes that tab unless a result is opening in it, the bar was opened over a blank tab, or it's its space's only tab. Midway through a swipe between spaces Dia lists no tabs at all, so the check waits up to 3 seconds for them to come back.

Each space also has its own sidebar page, and a swipe shows two at once. The stand-in Hide New Tab Until Opened draws, the New Tab button as selected, belongs only to the page that lists the hidden tab, so it's drawn only where a row of that list has the tab's ID. The answer is cached per list, as it's asked for every row on every frame of a swipe.

### Starting a chat from the bar

In Dia 1.60+, starting a chat from the new tab page's bar leaves the tab's `URL` empty instead of navigating it. The handoff shows up on `CommandBarController` as a changed `supertabSessionID`, or on its delegate `NewTabPageController` as a changed `pendingCliaCommandBarResult`, `isTornDown` turning true, or `viewModel.cliaOnboardingViewModel` appearing, and clicks can land on buttons inside `BoostCommandBar.ResponseCommandGroupView` as well as the suggestions table and toolbar Go button. Snapshot the two 16-byte IDs when the overlay opens so a submitted chat dismisses the overlay and focuses the chat tab instead of closing it as cancelled.

## ⌘L's bar

### It's the same panel

Open Command Bar puts an `AssistantPanelRootView` in a `DynamicPopover` root view on the window's frame view, set up to edit the current tab. It can be moved out like the new tab page's, and closes with the popover. `cancelOperation:` sent to its text view closes it as Escape does. A new one is made each time.

### It has its own style

- Its text is 13 points where the new tab page's is 16, kept in `BoostCommandBar.TextContainerView`'s `font` ivar.
- The first `Double` of `BoostCommandBar.RootView`'s `layoutConfiguration` (the space above the text) is 19 where the new tab page's is 21. Dia writes the 19 back a few times while it opens, after sizing the bar by it.
- It builds the bar over about 90 ms, from a 30 point strip to full height, then fades the toolbar in over 0.16 s. The toolbar's `alphaValue` turning 1 marks it built.

### The popover's root view tells when it opens and closes

Its `-viewDidMoveToWindow` runs with a window as the bar opens and without one as it closes, so the bar can be lifted out and put back there. The popover hides the bar's own `ShadowView`, drawing its shadow itself, so a lifted bar needs it shown again.

### Skipping Dia's own animations

Removing every animation from the bar's layer tree (`-removeAllAnimations`, recursively) drops the fades Dia already started, and the bar shows as it ends up.

### The placeholder

The field is an `ARCUI.TextViewWithPlaceholder`. Dia sets "Ask anything…" from Swift, so hooking `-setPlaceholderAttributedString:` sees nothing. Hook the getter, `-placeholderAttributedString`, which AppKit reads to draw it.

### Hiding a suggestion

The list is an `NSTableView` in `BoostCommandBar.SuggestionsView`, fed by a diffable data source. Asking it for a row's view while it updates throws and crashes Dia, so look at rows after `-endUpdates` and `-reloadData`. The chat row is the one with an `NSImageView` labelled "chat". `-hideRowsAtIndexes:withAnimation:` hides it with nothing left behind, but the list keeps its height for every row, so a gap stays at the bottom. Dia keeps its own idea of the selected suggestion, so landing on a hidden row has to move on with `moveUp:` or `moveDown:` on the field.

Dia 1.60+ rotates the private `P33_` class name of the suggestions `NSTableView` across builds and phrases tool-connection onboarding rows in their em-dash subtitles instead of fixed titles. Hooking `NSTableView` reloads gated on `BoostCommandBar.SuggestionsView` as `delegate` keeps row-collapse bookkeeping working when the private subclass name changes.

### Chat's menu items

Dia hides and shows some chat menu items itself, so a tweak hiding them should hook `-[NSMenuItem setHidden:]`, keep what Dia asked for, and add its own. Dia runs those items' shortcuts, custom ones included, before the menus, so a hidden item's shortcut still works until a local key monitor takes it.

## Chat

### Choosing a chat model

Dia's chat runs in a helper, the bundled `agent-server`, which Dia starts with `NSTask` and reaches over a Unix socket whose path it puts in `AGENT_SERVER_SOCKET_PATH`, as `/tmp/dia-agent.server.<profile>.sock`. The model is picked in the request, so the tweak sits in between. It hooks `-[NSTask launchAndReturnError:]`, and when the program is the bundled `agent-server` it listens on Dia's socket path itself, starts the helper on a private socket in a `mkdtemp` folder under `/tmp`, and copies newline-delimited JSON frames between the two. Each connection is checked for its peer's user and process. A `RUN` request for the `default` agent with a `prompt` and a `spec_override.settings.model` gets the chosen model, with `env.DIA_EXPLICIT_MODEL_SELECTION` set to `true`. Every other frame passes through as it came.

The hook goes in only once a filter exists, so a tweak that was never on leaves `NSTask` alone. A helper that started before the hook was in place keeps running without it, which is why switching Chat Model on can offer to relaunch Dia. A frame over 64 MB goes through unfiltered, and a filter that throws leaves the frame as Dia sent it.

### Leaving sites out of AI history search

Whether a site is in AI history search comes from `HistorySearchPrivacyController`, which reads each site's preference from `memory_key_value_store`. A site with no entry resolves to `.automatic`, which reads as included, so every new site starts in. The "no entry" arm copies `isContentSafe` into the preference. It's one instruction in the synchronous check the address-bar site menu reads, `eligibilitySync(for:)`, and one in each of the two copies of it inlined into the async `sitePreference(for:)`. Rewriting those three from an `and` with 1 to the constant for `.exclude` makes unset sites start out excluded. Sites already included or excluded keep their setting.

The three places are found by the instructions around them in `__TEXT,__text`, with branch targets masked, and are rewritten only when exactly one synchronous and two async matches turn up. Dia 1.59.0 has exactly that. The page is made writable with `mach_vm_protect` and `VM_PROT_COPY`, each word is checked before it's replaced, and the original goes back if the page can't be made executable again. A Dia update that moves the pattern leaves the tweak off. Turn Off AI reaches the same instructions, so unset sites are excluded while it's on too.
