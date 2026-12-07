# Swift Codemap Guidance

## Discovery Tools

- `tree -L 3 -I .build -I DerivedData -I .ci Sources/` for layout
- Read `project.yml` (XcodeGen), `Package.swift` (SPM + local packages under `Packages/`), or `.xcodeproj` schemes/targets
- Search public/internal types: `rg -n '^(public |internal |final )?(actor |class |struct |protocol |enum )' Sources/`
- Find entry points and framework markers: `@main`, `App`, `Scene`, `AppDelegate`, `UIViewRepresentable`, `@Observable`, `@MainActor`
- Check companion non-Swift code (e.g., `plugin/`, `scripts/`, embedded host scripts) in multi-language iOS/macOS apps

## What to Capture

### Targets, Packages & Build
- App targets, extensions (`NotificationService`, `Widgets`, etc.), and local SPM packages (`Packages/*`)
- Build/test commands (`xcodebuild`, `swift test`, remote build host if applicable)
- Test frameworks (`Swift Testing` `@Suite`/`@Test` vs `XCTest`)

### Architecture & Concurrency Seams
- Actor isolation boundaries (`@MainActor` UI stores vs background `actor` transports/engines)
- State ownership (`@Observable` stores, SwiftUI view roots, UIKit bridges via `UIViewRepresentable`)
- Lifecycle/retention seams (scene phases, offscreen view retention, background tasks)

### Wire Protocols, Data & Persistence
- Transport layers (SSH, WebSockets, URLSession, RPC framing, compression, reconnection)
- Codable wire models, local stores (SQLite, SwiftData, Core Data, Keychain, UserDefaults, App Groups)

## Codemap File Suggestions

| File | When to create |
|------|---------------|
| `architecture.md` | Target/package layout, commands, task router, data flow, actor/concurrency invariants |
| `ui.md` (or `frontend.md`) | SwiftUI/UIKit view hierarchy, navigation, `@Observable` stores, UIKit bridges |
| `transport.md` | SSH/network/RPC/terminal attach protocols and host scripts |
| `data.md` | Core models, persistence, Keychain/App Groups, indexing/caching |
| `backend.md` | Server-side routes, middleware, database (Vapor) |
