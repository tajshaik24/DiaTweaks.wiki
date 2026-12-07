Part of [Discoveries](Discoveries).

### Swift fields

Most of Dia is Swift. `-safeSwiftValueForKey:` (from AXCoreUtilities, loaded in every AppKit app) reads a Swift property by name, such as `spaceID`, `itemViews` or `isSelected`.

### Swift collections come back as `__SwiftValue`

Dictionaries usually bridge, but arrays often don't. Calling `count` or other `NSArray` methods on one crashes Dia. Parse its `description` instead, for example with a UUID regex.

### Dictionaries keyed by a Swift struct

Keys such as `SpaceID` describe themselves as the ID, so `[key description]` gives you a string to compare. Held in an `Optional`, a value describes itself as `Optional(…)`, and an ID can bring a `rawValue:` and quotes with it, so strip those before comparing.

### Lazy properties

They're stored as `$__lazy_storage_$_name`, for example the profile dot `$__lazy_storage_$_dotView`.

### Setting Swift properties

`class_getInstanceVariable` finds a Swift class's stored properties by name. An object one, like the command bar's `font`, can be assigned through a `__strong` pointer at its address, which ARC retains and releases as usual.

### Key-value coding throws

`-valueForKey:` on one of Dia's objects throws `NSUndefinedKeyException` when the key isn't there. On an array it asks every element, so one without the key throws for the lot. Wrap reads and writes in `@try` and answer nil or NO, check that what comes back is the `NSArray` you expect (a Swift array often isn't one), and collect a key one element at a time instead of with `[tabs valueForKey:@"tabId"]`.

### Swift objects that aren't `NSObject`s

`-safeSwiftValueForKey:` exists only on `NSObject`s. A tab selection, with its `allSelectedTabIDs` and `primarySelectedTabID`, can be a pure Swift class rooted at `_TtCs12_SwiftObject`, and it doesn't answer. Swift's `Mirror` reads its stored properties by label instead. The same reflection unwraps an ID box through its `rawValue`, an optional or a one-field wrapper, and walks a set, a collection or a dictionary by its children.

### Value-type state inside `stateSubject`

Dia 1.59 and 1.60 moved several properties off view controllers and into value-type `State` structs inside `viewModel.stateSubject`'s `currentValue` (or onto sub-controllers, like `TabContentController`'s `currentlyRenderedLiveItem` moving to `liveItemController.liveItem`). Where `currentValue` is an inline Swift struct ivar on a generic subject class, its field offsets live in the struct metadata's field descriptor pointed to from the subject class metadata; validate every metadata and descriptor read with `vm_read_overwrite`, `malloc_size` and `class_getInstanceSize` before dereferencing, and cache the resolved offsets on the subject class.

### Counting a Swift collection

A Swift `Dictionary` or `Array` that doesn't bridge keeps its element count 16 bytes into its storage. The storage pointer is in the property's slot, and the empty singleton has 0 there, so an empty collection reads as 0 rather than as a split. Check the count is sane before trusting it.

### Observers

Page properties such as `selectedText`, `isLoading` and `url` can be observed, but the change arrives on whatever thread made it, so hop to the main queue before touching a view. Removing an observer that isn't registered throws. Observe only the keys the page answers, keep that list, clear it on the first detach so a second does nothing, detach again in `-dealloc`, and make a callback that arrives after detaching do nothing.
