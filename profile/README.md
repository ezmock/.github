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
  <a href="https://ezmock.io/how-it-works">Interactive walkthrough</a> ·
  <a href="https://ezmock.io/cli">EZMock CLI</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kotlin-27292F?style=flat-square&amp;logo=kotlin&amp;logoColor=A78BFA" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Swift-27292F?style=flat-square&amp;logo=swift&amp;logoColor=FA7343" alt="Swift" />
  <img src="https://img.shields.io/badge/Dart-27292F?style=flat-square&amp;logo=dart&amp;logoColor=5AB7F5" alt="Dart" />
  <img src="https://img.shields.io/badge/Flutter-27292F?style=flat-square&amp;logo=flutter&amp;logoColor=54C5F8" alt="Flutter" />
  <img src="https://img.shields.io/badge/Go-27292F?style=flat-square&amp;logo=go&amp;logoColor=00ADD8" alt="Go" />
  <img src="https://img.shields.io/badge/Nuxt-27292F?style=flat-square&amp;logo=nuxt&amp;logoColor=00DC82" alt="Nuxt" />
  <img src="https://img.shields.io/badge/TypeScript-27292F?style=flat-square&amp;logo=typescript&amp;logoColor=60A5FA" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Python-27292F?style=flat-square&amp;logo=python&amp;logoColor=FFD43B" alt="Python" />
</p>

## Choose your SDK

| Platform | Stable version | Use it with | Install |
| --- | --- | --- | --- |
| **Android** | 1.2.0 | Jetpack Compose, XML Views, and KMP Android hosts. Keep OkHttp, Retrofit, Ktor, or your existing HTTP client. | [Android guide](https://ezmock.io/sdks/android) · [Maven Central](https://central.sonatype.com/artifact/io.ezmock/ezmock-android) |
| **iOS** | 1.2.0 | Native iOS and KMP iOS hosts. Keep URLSession or pass the server URL to shared Kotlin networking code. | [iOS guide and SwiftPM setup](https://ezmock.io/sdks/ios). Package resolution follows the SDK repository's access settings. |
| **Flutter** | 1.2.0 | Flutter apps on Android, iOS, macOS, Windows, and Linux. The SDK runs its own Dart server and works with Dio, `package:http`, and other Dart HTTP clients. | [Flutter guide](https://ezmock.io/sdks/flutter) · [`ezmock` on pub.dev](https://pub.dev/packages/ezmock) |

For **Kotlin Multiplatform**, install the Android and iOS SDKs in their
respective hosts and pass the returned URL to the shared HTTP client. A
standalone shared Kotlin SDK remains deferred.

## How mocking works

Bundle a `routes.json` manifest and JSON fixtures with your app, start EZMock
in your development setup, and give the returned loopback URL to your
existing HTTP client. With SDK 1.2.0, `baseUrl` is optional in `routes.json`.

```text
App → existing HTTP client → embedded server on 127.0.0.1
    → route and scenario match → fixture-backed HTTP response → app
```

Exercise success, empty results, latency, HTTP errors, offline conditions, and
timeouts using the same request and response code your app uses with its
backend. Open the optional scenario picker and request inspector from your app's own
controls. The picker lists your configured scenarios. The inspector shows
requests received by the local server, including timing and response details.

[Try the interactive walkthrough](https://ezmock.io/how-it-works) to edit a
route or fixture and see how each change affects the response.

## EZMock CLI

EZMock CLI 1.0.0 prepares mock HTTP fixtures offline for Android, iOS, Kotlin
Multiplatform, and Flutter. Run `ezmock` in your project to open the guided
session or use `ezmock init`, `ezmock generate`, and `ezmock check` directly.
Run `ezmock -h` for the full manual.

Install with Node.js 22 or newer on macOS, Linux, or Windows:

```sh
npm install -g @ezmock/ezmock
ezmock --version
```

On macOS, you can also run `brew install ezmock/tap/ezmock`.

[CLI installation guide](https://ezmock.io/cli) · [npm package](https://www.npmjs.com/package/@ezmock/ezmock)

## Contribute and get help

- Share feedback, report a bug, or propose an improvement. [Contribution guide](https://ezmock.io/contribute)
- Get help with an integration or report a security issue privately. [Support](https://ezmock.io/contact?topic=support) · [Security reports](https://ezmock.io/contact?topic=security)
- Support SDK development, examples, and documentation. [Donate](https://ezmock.io/donate)

The EZMock Team maintains the project. The SDKs are licensed under Apache-2.0.
