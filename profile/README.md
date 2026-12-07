<p align="center">
  <img src="https://assets.ezsoft.ca/logos/ezmock-logo.svg" alt="EZMock logo" width="128" />
</p>

<h1 align="center">EZMock</h1>
<p align="center"><strong>Mock APIs. Build independently.</strong></p>
<p align="center">
  Build and test API-driven features with the HTTP client your app already uses.
</p>
<p align="center">
  <a href="https://ezmock.io/">Website</a> ·
  <a href="https://ezmock.io/sdks">SDK guides</a> ·
  <a href="https://ezmock.io/how-it-works">Interactive walkthrough</a>
</p>

## Choose your SDK

| Platform | Use it with | Install |
| --- | --- | --- |
| **Android** | Jetpack Compose, XML Views, and KMP Android hosts. Keep OkHttp, Retrofit, Ktor, or your existing HTTP client. | [Android guide](https://ezmock.io/sdks/android) · [Maven Central](https://central.sonatype.com/artifact/io.ezmock/ezmock-android) |
| **iOS** | Native iOS and KMP iOS hosts. Keep URLSession or pass the server URL to shared Kotlin networking code. | [iOS guide and SwiftPM setup](https://ezmock.io/sdks/ios). Package resolution follows the SDK repository's access settings. |
| **Flutter** | Flutter apps on Android, iOS, macOS, Windows, and Linux. The SDK runs its own Dart server and works with Dio, `package:http`, and other Dart HTTP clients. | [Flutter guide](https://ezmock.io/sdks/flutter) · [`ezmock` on pub.dev](https://pub.dev/packages/ezmock) |

For **Kotlin Multiplatform**, install the Android and iOS SDKs in their
respective hosts and pass the returned URL to the shared HTTP client. A
standalone shared Kotlin SDK remains deferred.

## How mocking works

Bundle a `routes.json` manifest and JSON fixtures with your app, start EZMock
in your development setup, and give the returned loopback URL to your
existing HTTP client.

```text
App → existing HTTP client → embedded server on 127.0.0.1
    → route and scenario match → fixture-backed HTTP response → app
```

Exercise success, empty results, latency, HTTP errors, offline conditions, and
timeouts using the same request and response code your app uses with its
backend. The optional scenario picker selects from your configured scenarios.
The request inspector shows requests received by the local server, including
timing and response details.

[Try the interactive walkthrough](https://ezmock.io/how-it-works) to edit a
route or fixture and see how each change affects the response.

## EZMock CLI

The standalone fixture-authoring tool starts with `ezmock check`, which
validates route manifests and their JSON fixtures offline. The checker has been
verified locally, and public binary downloads are pending. Planned commands
include `ezmock init` for starter fixtures and `ezmock generate` for existing
projects.

## Contribute and get help

- Share feedback, report a bug, or propose an improvement. [Contribution guide](https://ezmock.io/contribute)
- Get help with an integration or report a security issue privately. [Support](https://ezmock.io/contact?topic=support) · [Security reports](https://ezmock.io/contact?topic=security)
- Support SDK development, examples, and documentation. [Donate](https://ezmock.io/donate)

The EZMock SDKs are licensed under Apache-2.0. Maintained by
[ezSoft Technologies Inc.](https://github.com/ezsoft-tech).
