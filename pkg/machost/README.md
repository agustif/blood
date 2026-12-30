# machost

macOS desktop integration that the `ui` host does not have yet, for desktop `ui` apps:

- **Open-document requests**: the file paths macOS asks the app to open (a double-click in Finder,
  "Open With", `open -a App file.md`, files dropped on the Dock icon), on cold launch and while
  running.
- **Menu bar items**: your own menus (File, ...) and additions to the host's Edit, View and Window
  menus. Choosing an item, by mouse or key equivalent, hands the app the item's identifier.
- **Files dropped on a window**, as paths.
- **Window frames**: read back position and size, and set them.
- **Recent documents**: the system list behind the Dock menu, readable to build Open Recent.

Pure Blood over the Objective-C runtime: no C or Objective-C source. A no-op on other systems
(Linux, Windows and Wasm builds reference no Objective-C symbol).

It depends on no package and is outside the `ui.` namespace on purpose. Blood requires every
package named `ui.*` to come from the repository that provides `ui`; this one can sit beside the
released `ui`. It finds the `ui` host at run time by its Objective-C class names
(`UiAppDelegate`, `UiWinDelegate` in `pkg/ui/mac/shell_mac.m`).

## Use

`package.blood` (the app needs no `ffi` block of its own):

```blood
Dep { name: "ui", source: .Blood, allow_ffi: true, allow_callbacks: ["blood_ui_live_relayout_cb"] },
Dep { name: "ui.app", source: .Blood, allow_ffi: true },
Dep { name: "machost", source: .Git { url: "...", rev: "<full sha>", path: "pkg/machost" }, allow_ffi: true,
      allow_callbacks: ["blood_machost_open_urls", "blood_machost_menu_action", "blood_machost_validate_item",
                        "blood_machost_drag_entered", "blood_machost_perform_drag"] },
```

```blood
pub fn main() -> u8 {
    provide { std.sys.Host, ui.WindowHost, machost.Sys, machost.Host.Live } {
        let _ = machost.install()                 // once, before the first window opens
        let r = ui.app.Runner.open<Win, Msg>()
        defer r.close()
        let menus_ready = false
        while r.next(mut state, shell, draw, update) {
            let _ = machost.accept_drops()        // windows opened since last turn; cheap
            for path in machost.take_documents() { open(mut state, path) }
            for id in machost.take_commands() { run(mut state, id) }      // "file.save", ...
            for d in machost.take_drops() { open(mut state, d.path) }
            if !menus_ready { menus_ready = machost.set_menus(menus(state)) == machost.Status.Ready }
        }
    }
    0u8
}

fn menus(s: State) -> Vec<machost.Menu> {
    let file = machost.Menu.new("File")           // a new menu, placed after the application menu
    file.item("file.new", "New", "n")             // Command-N
    file.item_mods("file.save_as", "Save As\u{2026}", "s", machost.Mods { shift: true })
    file.separator()
    file.native("Close", "performClose:", "", machost.Mods {})   // an AppKit action instead of an id
    let view = machost.Menu.new("View")           // the host has a View menu: these are appended to it
    view.item("view.preview", "Show Preview", "")
    [file, view]
}
```

No timer is needed for any of it: when something arrives, the handler posts the host's own wake
event, so a blocked `Runner.next` returns and the loop body runs right away. With `ui.app.run`
(which has no per-turn hook), call the `take_*` functions from a `Shell.every` timer message.

### Open documents

- `install() -> Status`: `Ready` on success; `Unsupported` off macOS; `NoHost` when the program
  does not link the `ui` macOS host; `HostHandles` if a later `ui` implements this itself. Call it
  on the main thread before the first window opens. It also installs the drop handlers.
- `take_documents() -> Vec<str>`: the paths received since the last call, in order. Absolute file
  paths, percent-decoding already done. Non-file URLs are skipped. `pending_documents()` counts.

### Menus

- `set_menus(menus) -> Status` replaces everything this package added before and leaves the host's
  items alone, so call it again whenever the menus' content changes (an Open Recent list). It
  answers `NotReady` until the first window has opened, because the host builds its menu bar then.
- A `Menu` whose title the menu bar already has (`"Edit"`, `"View"`, `"Window"`, or the
  application's name) gets its entries appended after a separator. Any other title becomes a new
  menu after the application menu, in the order given. `Menu.submenu` nests.
- `take_commands() -> Vec<str>`: identifiers of the items chosen since the last call.
- `set_item_enabled(id, on)`, `set_item_checked(id, on)`; `choose_item(id)` chooses an item as the
  user would; `menu_bar()` describes the whole menu bar as text, host items included.
- Key equivalents: the host offers every Command chord to the menu bar before it turns the chord
  into a key event, so a chord owned by an item arrives as that item's identifier and not through
  `v.key`. AppKit silently drops a key equivalent that another menu bar item already has, so
  Command-W stays with the host's Window > Close (which reaches the app as `Shell.on_close`);
  expect the same for the host's other chords (Quit, the Edit items, Minimize).

### Dropped files

- `accept_drops() -> u64` registers every host window not yet registered and answers how many it
  registered. Call it each turn.
- `take_drops() -> Vec<Drop>`: `Drop { window, path }`, `window` being the window's title.
- `simulate_drop(paths)` hands `paths` to the installed drop handler of the first registered
  window, for self-tests.

### Window frames

- `windows() -> Vec<Window>`: `number`, `title`, `frame`, `visible`, `key` for each host window.
  `window_titled(title)` picks one.
- `set_window_frame(number, frame) -> bool`: refused when the frame would be on no screen.
- `Frame { x, y, w, h }` is in AppKit screen coordinates: points, origin at the bottom-left of the
  main screen. `x`/`y` are what `ui.app.WindowKind.Standard.initial_origin` takes and `w`/`h` what
  `initial_size` takes, so a saved frame restores at the next launch without calling
  `set_window_frame` at all.

### Recent documents

- `note_recent(path)`, `recents() -> Vec<str>` (most recent first), `clear_recents()`. The list is
  the system's, per bundle identifier, and survives restarts. It needs the application object, so
  these answer nothing before the first window has opened.

### Tests

`provide { machost.Host.Memory }` is the test double on every platform; `machost.MemoryCtrl` feeds
it (`open_documents`, `drop_files`, `add_window`) and reads it (`item_enabled`, `item_checked`).
`choose_item` and `simulate_drop` work on it too.

## How it works

- **Open documents.** AppKit turns the open-documents Apple event into
  `application:openURLs:` on the application delegate. The host's delegate class does not
  implement it. `install` adds it with `class_addMethod`; the implementation is a Blood `@c_fn`.
  The class exists from process start and the host creates its delegate instance only when the
  first window opens, so the method is in place before AppKit dispatches the launch documents.
- **Menus.** Items are added to the host's `NSApp.mainMenu`. Each carries a mark in its `tag`, so
  a later `set_menus` removes exactly this package's items. Their target is an instance of a class
  registered from Blood (`BloodMacHost`) with two methods: the action, which queues the item's
  `representedObject` (the identifier), and `validateMenuItem:`, which reads the enabled bit from
  the `tag`.
- **Drops.** An `NSWindow` registered for dragged types forwards the dragging-destination messages
  to its delegate when it does not handle them itself. `install` adds `draggingEntered:` and
  `performDragOperation:` to the host's window delegate class; `accept_drops` registers windows for
  file URLs.
- **State.** Queues are `NSMutableArray`s attached as associated objects (to the two host delegate
  classes and to `BloodMacHost`), so there is no Blood global. AppKit calls delegates and menu
  targets on the main thread and the `ui` loop is the main thread, so nothing is locked; calls from
  another thread answer nothing.
- **Readiness.** The host creates `NSApplication` when the first window opens and turns automatic
  window tabbing off in the same step. That flag is how this package tells that the application
  exists without creating it (creating it early would change the host's start-up).

## Limits

- Everything except `install` needs the first window to have opened. An app that never opens a
  window (or runs `--headless-render`) receives nothing.
- Launch Services and the drag pasteboard hand over non-ASCII names in decomposed form (NFD),
  whatever the form on disk. The file opens either way; to decide whether two paths are the same
  file, compare identity (`std.sys.Fs.lstat(path)?.file_id()`), not the strings.
- macOS adds its own items to a menu titled Edit (Writing Tools, AutoFill, Dictation, Emoji &
  Symbols); additions to Edit come after them.
- It relies on the host's class names and on the tabbing flag. If a later `ui` renames a class,
  `install` answers `NoHost`; if it implements a handler itself, `HostHandles`; if it stops
  touching the tabbing flag, `set_menus` stays `NotReady`. Nothing is overridden in any case.
- A real drag from Finder onto a window, and the look of the menus, need a person at the screen;
  the tests drive the handlers and the menu items through AppKit without one.
- arm64 only so far: `-[NSWindow frame]` returns a struct, which on x86_64 uses a different
  message-send entry point; untested there.

## Tests

```sh
blood check pkg/machost/
blood test pkg/machost/
```

The live test builds a real application object, menu bar and window in the test process against
stand-ins for the host's classes; nothing is shown.
