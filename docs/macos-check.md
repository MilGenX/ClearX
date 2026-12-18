# macOS compatibility check (2026-12-18)

Host: macOS 27.2.1 (26B131), Xcode 27.3 (27C47), Apple silicon. Local build only.

## Result: builds and runs

`app/build.sh` (exit 0, 0 compiler warnings):

```
build/ClearX.app: replacing existing signature
built build/ClearX.app
```

- `codesign -v build/ClearX.app`: valid.
- Launched the binary for 4 s: still alive, no stderr output (stopped by pid afterwards).
- Build target is `-apple-macos13.0`, so the compiler only warns about APIs deprecated at or before macOS 13.

## Deprecated APIs (found by grep; the compiler is silent because of the 13.0 target)

| Where | API | Deprecated in |
|---|---|---|
| `app/Sources/main.swift:361, 621, 1020` | `NSApp.activate(ignoringOtherApps:)` | macOS 14 (use `NSApp.activate()`) |
| `app/Sources/Settings.swift:64-66` | `.onChange(of:) { newValue in }` one-parameter closure | macOS 14 (use `{ old, new in }` or `{ }`) |

None of these is removed on macOS 27; they still compile and run.

## Sandbox caveat (not a code problem)

Inside the Claude Code sandbox the build fails: `xcrun: error: couldn't create cache file ... Operation not permitted`, then
`external macro implementation type 'SwiftUIMacros.StateMacro' could not be found ... swift-plugin-server produced malformed response`
(which cascades into the `Settings.swift` "self is immutable" errors). The same sources build cleanly outside the sandbox.
Run `app/build.sh` from a normal terminal.

## Fix list

1. Optional: when the minimum target is raised to 14, switch `NSApp.activate(ignoringOtherApps: true)` to `NSApp.activate()` and the three `onChange` calls to the two-parameter form. Until then keep the 13.0 target (the new forms do not exist on 13).
2. Optional: guard with `if #available(macOS 14, *)` to adopt both now while keeping 13 support.
3. Docs: `docs/HANDOFF.md` line 19 still points to `.github/workflows/test.yml`, which was archived (no paid CI). Remove that line.
4. Docs: note in `docs/HANDOFF.md` that sandboxed builds fail with the plugin-server error above.
