# EZMock roadmap

**Mock APIs. Build independently.**

Updated 2026-12-07 · Maintained by ezSoft Technologies Inc. in the [ezMock GitHub organization](https://github.com/ezmock)

EZMock lets developers exercise their app's HTTP client against a fixture-backed server on the device. Android, iOS and Flutter have published stable 1.2.0 releases. The next milestone focuses on the time between installing an SDK and getting the first useful response from a project's own fixtures.

## Delivered baseline

| Status | Deliverable | What is available |
| --- | --- | --- |
| Complete | Android 1.2.0 | Client-independent embedded server, scenario selection and a request inspector for Android apps, including Android hosts of KMP projects. |
| Complete | iOS 1.2.0 | Client-independent embedded server, scenario selection and a request inspector for native iOS apps and KMP iOS hosts. |
| Complete | Flutter 1.2.0 | The `ezmock` package on pub.dev runs its own Dart server on mobile and desktop. |
| Complete | Specification 1.2.0 | Route manifest schema version 2 groups outcomes by endpoint with an optional logical origin. Success and failure scenarios can share defaults and override status, fixture or delay per route. The conformance corpus covers manifests with and without an origin. |
| Complete | Developer controls | The optional scenario picker and request inspector open from app-owned controls. The picker reflects configured choices, and the inspector shows traffic received by the local server. The 1.2.0 examples demonstrate both views. |
| Complete | Host adoption | Jokerary exercises the published native SDKs, including both hosts of its KMP app. Jokerary Flutter exercises the Dart SDK. |
| Complete | Distribution and website | Android ships through Maven Central, iOS through SwiftPM tags and Flutter through pub.dev. The public website and admin dashboard are live. |

The app supplies the loopback URL returned at startup to its existing client. A real backend URL belongs to the host app. All three 1.2.0 SDKs accept manifests without a logical origin, and the CLI generates them that way by default. For older SDKs that require a logical origin, pass `--base-url https://api.example.test`.

## Architecture in use

Android, iOS, and Flutter own their respective embedded servers. Each listener
binds IPv4 loopback on an OS-assigned port, runs inside the host process, and
stops with its owner or when the process exits.

```text
App → existing HTTP client → http://127.0.0.1:<assigned-port>/
    → route and scenario match → bundled fixture → HTTP response → app
```

The manifest's HTTPS `baseUrl` identifies the logical API origin. Mock requests
travel over local HTTP/1.1. Clients handle their usual deadlines, retries,
cancellation, and deserialization. A missing route returns a local 404. The
server never forwards requests to a live service.

The host owns its fixtures, startup, client configuration, and production build
policy. Startup can return a live base URL when mocking is disabled. Rebuild
clients that retain the old URL after a server restarts on a new port. Allow
local HTTP in development using the host platform's security settings and
keep development dependencies and fixtures out of production builds where
required. Turning mocking off leaves any packaged files in the application.

KMP's deferred starter operates inside the Ktor client via `MockEngine`.
It uses a platform-supplied fixture loader and a named scenario. Its Android
and SwiftUI demos use the shared Kotlin implementation, including the
`latency` scenario. Developers using KMP can use the stable Android and iOS
SDKs in their respective hosts and pass the returned URL to shared client code.

SDK versions, manifest `schemaVersion` and conformance result formats evolve independently. Static write fixtures return acknowledgments. The host owns subsequent application state.

### Adoption guides

- **Android** supports API 24+ at runtime. The current artifact requires
  compileSdk 37+. Guides cover XML Views, Jetpack Compose, KMP Android, manual
  setup, Hilt, Koin, Dagger, OkHttp, Retrofit, and Ktor.
  [Android SDK guide](https://github.com/ezmock/ezmock-android)
- **iOS** requires Swift 6 and iOS 16+. The package declares macOS 13+.
  Guides cover native URLSession and KMP iOS with a shared Ktor Darwin client.
  [iOS SDK guide](https://github.com/ezmock/ezmock-ios)
- **Flutter** requires Flutter 3.50+ and Dart 3.14+ below 4.0. The runtime and
  controls are implemented in Dart, and the package depends on neither native
  EZMock SDK. Install the published `ezmock` package from pub.dev.
  [Flutter package and installation guide](https://pub.dev/packages/ezmock)

## Next milestone — fixture authoring and host integration

Work through the passes in order. A pass is complete when its acceptance criteria work through the documented developer entry point. Proposed CLI commands below describe the intended interface.

| Pass | Status | Deliverable | Acceptance criteria |
| --- | --- | --- | --- |
| 1 | Implemented and verified locally | Standalone offline `ezmock check` (`-c`) | From a project root, discover the manifest or accept an explicit path. Validate the released schema, scenario and route rules, fixture references and JSON bodies. Report actionable file and field locations and return a failing exit code for invalid input. Run against the three SDK examples and positive and negative conformance cases. Installation and execution work without a private specification checkout or an SDK build. |
| 2 | Shipped in 1.2.0 | Make manifest `baseUrl` optional | Specify how relative routes match when the field is absent and preserve scheme, host and effective-port matching when explicitly supplied. Cover both forms in conformance, update all three parsers and the checker, then update guides, examples and website snippets. Newly generated manifests may omit the field once their target SDK supports that contract. Decide eventual removal separately from making it optional. |
| 2a | Complete; public downloads deferred until CLI 1.0.0 | Move the CLI to a private `ezmock-cli` repository | The Go checker embeds spec v1.2.0, preserves the check aliases and passed the accepted manifests, rejection vectors and all three SDK examples. The Python checker stays as an internal reference. Retain binary archives privately until the first stable CLI release, then publish them through a public download channel. |
| 3 | Implemented and verified locally | New-project scaffolding with `ezmock init` (`-i`) | Scaffold `GET /v1/users` with a synthetic success fixture and optional scenarios. Detect common Android, iOS, Flutter and KMP project layouts, with platform and destination overrides. Validate before writing and preserve existing fixture files. Both manifest forms passed `check`. Packs with an explicit origin also passed local HTTP checks with the released Android, Swift and Flutter SDKs, including both KMP host layouts. |
| 4 | Non-interactive flow verified locally. Interactive experience planned. | Fixture generation with `ezmock generate` (`-g`) | Optionally find model hints from Kotlin, Swift, and Dart serialization conventions. Generate a validated pack from the developer's HTTP method, route, status, and optional JSON body, including in an empty project. Preview changes before writing and preserve hand-edited files on repeat runs. Use the same generation flow for the future interactive experience. |
| 5 | Shipped in 1.2.0 | Open the scenario picker and request inspector from host controls | Android exposes Compose presenters, iOS exposes SwiftUI modifiers, and Flutter exposes presentation functions. The 1.2.0 examples open both views from host-owned actions. The fixed buttons are removed in 1.2.0, and programmatic selection stays available. Verified on Android API 24, iOS 18.6, and Flutter on macOS that applying a scenario changes the next response and the inspector shows traffic from the same mock runtime. |
| 6 | Next | Interactive `ezmock` | Run the guided menu in the current project or use `--path`. Reuse `init`, `generate` and `check`. Preview and validate planned files before confirming a write. Keep the existing commands available for scripts. |

The checker is shared developer tooling. Generators use the same rules before writing output, and developers can run the checker independently after hand edits or in their own CI. Bare `ezmock`, `init`, `generate`, and `check` use the current directory by default and accept `--path` to target another project. Generation uses `--route` for the HTTP endpoint. Runtime validation stays in the SDKs for bundles loaded by an app. DTOs alone cannot establish endpoint paths, status codes, failure semantics or realistic business examples. The generator should surface those decisions to the developer.

## Later priorities

- [ ] **Broaden authoring support after the first generators ship.** Prioritize additional networking and serialization patterns using adoption evidence. Measure time to first working fixture, useful routes discovered and manual corrections on real projects.
- [ ] **Extend simulation and diagnostics against concrete use cases.** Evaluate header/body matching, response templates, pagination, deterministic sequences and opt-in stateful simulation. Specify isolation and reset behavior before adding state. Track HTTPS, streaming, SSE, WebSockets and browser support separately. Consider OpenAPI import as another generator input and require explicit redaction rules before any recording feature. Give each accepted capability observable behavior, shared cases where applicable and a host demonstration before claiming parity.
- [ ] **Make the dedicated KMP SDK decision last.** Revisit only after the preceding worthwhile features have shipped. Compare a small `commonMain` prototype in Jokerary with today's working Android/iOS host integrations. Measure duplicated setup and fixture packaging eliminated, shared tests enabled and the ongoing cost of another release and conformance matrix. Require client independence, native lifecycle and resource handling, and optional UI. A Ktor-specific wrapper alone does not justify a fourth SDK. Continue with the existing native hosts if the prototype shows insufficient benefit.

## Release evidence and CI

Historical native verification includes Android API 24 and 37 with a minified Maven consumer, an independent SwiftPM consumer, the iOS 18.6 simulator and Jokerary on a physical iOS 16 device. Flutter adoption includes Jokerary Flutter. Record Windows, Linux and minimum-OS execution evidence separately for the releases tested.

Keep local runtime verification and shared conformance evidence distinct from package builds. Verify affected behavior in the relevant examples and host apps. Each SDK retains its own packaging and publication workflow. The CLI's validation exit code also lets adopting teams choose when to check their fixtures.

## Independent release process

1. Review compatibility, changelog, documentation, and exact local verification for
   the candidate. Resolve the package from a clean consumer on each claimed target.
2. For native releases, package an RC on `develop`, then promote the reviewed
   source on `main`. Android uses **Android package**, then **Maven Central
   staging** to sign and stage the retained package for maintainer review and
   publication. iOS uses **iOS package** to create the SwiftPM Git tag.
3. Resolve the published version, record its coverage and limitations, and publish
   release notes. Review repository visibility independently of package publication.

The shared contract remains private. SDK installation uses the relevant SDK
distribution and app-owned JSON. Treat P0–P3 as planning labels rather than
permanent conformance IDs or workflow names.
