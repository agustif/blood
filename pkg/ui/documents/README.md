# ui.documents

The file paths macOS asks a desktop `ui` app to open: a double-click in Finder, "Open With",
`open -a App file.md`, files dropped on the Dock icon. Works on cold launch and while the app is
running. Pure Blood over the Objective-C runtime: no C or Objective-C source. A no-op on other
systems.

## Use

`package.blood` (the app needs no `ffi` block of its own):

```blood
Dep { name: "ui.documents", source: .Git { url: "...", rev: "...", path: "pkg/ui/documents" }, allow_ffi: true, allow_callbacks: ["blood_ui_documents_open_urls"] }
```

Blood requires every package named `ui.*` to come from the same repository as `ui`, so `ui`,
`ui.app` and any other `ui.*` dependency must use the same `.Git { url, rev }` as this one.

```blood
pub fn main() -> u8 {
    provide { ui.WindowHost, ui.documents.DocumentsSys, ui.documents.Host.Live } {
        let _ = ui.documents.install()          // once, before the first window opens
        let r = ui.app.Runner.open<Win, Msg>()
        defer r.close()
        while r.next(mut state, shell, draw, update) {
            let paths = ui.documents.take()     // Vec<str>, never blocks
            if !paths.is_empty() {
                open_documents(mut state, paths)
                r.invalidate_all()
            }
        }
    }
    0u8
}
```

- `install() -> Installed`: `Ready` on success; `Unsupported` off macOS; `NoHost` when the program
  does not link the `ui` macOS host. Call it on the main thread before the first window opens.
- `take() -> Vec<str>`: the paths received since the last call, in order. Absolute file paths,
  percent-decoding already done. Non-file URLs are skipped.
- `pending() -> u64`: how many are waiting.
- Tests: `provide { ui.documents.Host.Memory }` and `ui.documents.MemoryCtrl.open([...])`.

No timer is needed. When paths arrive, the handler posts the host's own wake event, so a blocked
`Runner.next` returns and the loop body above runs right away. With `ui.app.run` (which has no
per-turn hook), call `take()` from a `Shell.every` timer message instead.

## How it works

AppKit turns the open-documents Apple event into `application:openURLs:` on the application
delegate. The `ui` host's delegate class (`UiAppDelegate` in `pkg/ui/mac/shell_mac.m`) does not
implement that method. `install` adds it to the class with `class_addMethod`; the implementation is
a Blood `@c_fn`. Because the class exists from process start and the host only creates its delegate
instance when the first window opens, the method is in place before AppKit dispatches the launch
documents. The same method receives later requests.

The pending paths live in an `NSMutableArray` attached to the delegate class as an associated
object, so there is no Blood global. AppKit calls the delegate on the main thread and the `ui` loop
is the main thread, so nothing is locked; calls from another thread return nothing.

## Limits

- Paths arrive once the host has created `NSApplication`, which happens when the first window
  opens. An app that never opens a window (or runs `--headless-render`) receives nothing.
- Launch Services hands over non-ASCII names in decomposed form (NFD), whatever the form on disk.
  The file opens either way; to decide whether two paths are the same file, compare `lstat`
  identity (device and inode), not the strings.
- It relies on the host's delegate class name. If a later `ui` renames the class, `install`
  answers `NoHost`; if a later `ui` handles open requests itself, it answers `HostHandles`.

## Tests

```sh
blood check pkg/ui/documents/
blood test pkg/ui/documents/
```
