# Awesome macOS CI [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

> A curated list of tools, services and reading for iOS/macOS CI/CD — hosted runners, self-hosted virtualization, signing, caching and more.

**[Macrunara](https://macrunara.com?utm_source=awesome-macos-ci) — dedicated Mac mini M4 runners for GitHub Actions, up to 2× faster than hosted M1 runners. [Install →](https://github.com/marketplace/macrunara)**

*This list is maintained by the Macrunara team. Competitors are listed honestly — the value of the list is its neutrality. Macrunara holds the first slot of the Hosted Runners section as list maintainer; every other entry is alphabetical.*

## Contents

- [Hosted Runners & CI Services](#hosted-runners--ci-services)
- [Self-Hosted Virtualization](#self-hosted-virtualization)
- [Signing & Distribution](#signing--distribution)
- [Build & Test Tooling](#build--test-tooling)
- [Caching & Speed](#caching--speed)
- [Monitoring & Analytics](#monitoring--analytics)
- [Cross-Platform Stacks](#cross-platform-stacks)
- [Must-Read Articles & Docs](#must-read-articles--docs)
- [Contributing](contributing.md)
- [License](#license)

## Hosted Runners & CI Services

*Buy build minutes or dedicated machines — no hardware to own.*

- [Macrunara](https://macrunara.com) - Dedicated Mac mini M4 runners for GitHub Actions with a preinstalled iOS/macOS CI toolchain — zero environment setup.
- [Bitrise](https://www.bitrise.io) - Mobile-first CI/CD platform with managed macOS stacks for iOS builds.
- [Buildkite](https://buildkite.com) - Hybrid CI whose agents run on your own Mac hardware behind a hosted control plane.
- [CircleCI](https://circleci.com) - Hosted CI service offering dedicated macOS executors for Apple platform builds.
- [Cirrus Runners](https://cirrus-runners.app) - Managed Apple Silicon runners for GitHub Actions, built by the makers of tart.
- [Codemagic](https://codemagic.io) - CI/CD service focused on Flutter and native mobile apps with macOS build machines.
- [GitHub Actions](https://github.com/features/actions) - GitHub's built-in CI with hosted macOS runners, free for public repositories.
- [MacStadium](https://www.macstadium.com) - Dedicated Mac hosting and Orka virtualization for private CI clouds.
- [MacWeb](https://www.macweb.com) - Mac mini and Mac Studio colocation and rental for build farms.
- [Namespace](https://namespace.so) - Hosted CI runners including Apple Silicon macOS instances with remote caching.
- [WarpBuild](https://www.warpbuild.com) - Drop-in faster runners for GitHub Actions, including Apple Silicon macOS.
- [Xcode Cloud](https://developer.apple.com/xcode-cloud/) - Apple's own CI/CD service integrated into Xcode and App Store Connect.

## Self-Hosted Virtualization

*Run ephemeral macOS VMs on your own Apple hardware.*

- [Anka](https://veertu.com) - Veertu's virtualization platform for building and orchestrating macOS VMs on Apple hardware.
- [Cilicon](https://github.com/traderepublic/Cilicon) - Self-hosted macOS CI runner that provisions ephemeral VMs with tart.
- [Cirrus CLI](https://github.com/cirruslabs/cirrus-cli) - CLI for running CI pipelines inside tart VMs or containers on your own machines.
- [GitHub Actions Runner](https://github.com/actions/runner) - Official self-hosted runner agent with macOS support for your own hardware.
- [ipsw](https://github.com/blacktop/ipsw) - Swiss-army-knife CLI for downloading and researching Apple firmware, handy for VM images.
- [tart](https://github.com/cirruslabs/tart) - Virtualization toolset for building, running and managing macOS VMs on Apple Silicon.
- [VFKit](https://github.com/crc-org/vfkit) - Lightweight command-line virtualization for macOS built on Virtualization.framework.

## Signing & Distribution

*Certificates, provisioning profiles, beta distribution and notarization.*

- [App Store Connect API](https://developer.apple.com/documentation/appstoreconnectapi) - REST API for automating provisioning, TestFlight and App Store workflows without Apple ID passwords.
- [fastlane](https://github.com/fastlane/fastlane) - Automation toolkit for iOS and Android builds, signing and release.
- [Firebase App Distribution](https://firebase.google.com/products/app-distribution) - Google's beta distribution channel for pre-release iOS and Android builds.
- [match](https://docs.fastlane.tools/actions/match/) - fastlane's approach to syncing signing certificates and profiles via a git repo.
- [Notarizing macOS Software](https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution) - Apple's official guide to Developer ID notarization before distribution.
- [Runway](https://www.runway.team) - Release management platform that coordinates mobile releases across teams and tools.
- [TestFlight](https://developer.apple.com/testflight/) - Apple's beta testing service for distributing pre-release apps to testers.

## Build & Test Tooling

*xcodebuild's surroundings: project generation, output formatting, test reports.*

- [actionlint](https://github.com/rhysd/actionlint) - Static checker for GitHub Actions workflow files.
- [Mint](https://github.com/yonaskolb/Mint) - Package manager for installing and caching Swift command-line tools.
- [SwiftLint](https://github.com/realm/SwiftLint) - Style and convention enforcement for Swift, typically run as a CI gate.
- [Tuist](https://github.com/tuist/tuist) - Project generation and content-addressed build caching for large Xcode codebases.
- [XCTestHTMLReport](https://github.com/XCTestHTMLReport/XCTestHTMLReport) - HTML report generation from Xcode test results for CI artifacts.
- [XcodeGen](https://github.com/yonaskolb/XcodeGen) - Generates Xcode projects from a YAML spec so project files stay git-friendly.
- [xcbeautify](https://github.com/cpisciotta/xcbeautify) - Pretty-printer and formatter for xcodebuild output in CI logs.
- [xcodes](https://github.com/XcodesOrg/xcodes) - CLI for installing and switching between multiple Xcode versions.
- [xcpretty](https://github.com/xcpretty/xcpretty) - Classic formatter for xcodebuild output with JUnit-style reports.

## Caching & Speed

*Dependency caches, build caches and acceleration techniques.*

- [actions/cache](https://github.com/actions/cache) - Official caching action for dependencies and build outputs in GitHub Actions.
- [Bazel](https://bazel.build) - Build system with hermetic, content-addressed remote caching used by large iOS codebases.
- [ccache](https://ccache.dev) - Compiler cache for C-family languages that speeds up rebuilds of native dependencies.
- [Gradle Build Cache](https://docs.gradle.org/current/userguide/build_cache.html) - Reusable task-output caching for Android builds on macOS runners.
- [sccache](https://github.com/mozilla/sccache) - Shared compilation cache for C, C++ and Rust with cloud storage backends.

## Monitoring & Analytics

*CI duration, failure rates, flaky tests and cost tracking.*

- [BuildPulse](https://buildpulse.io) - Flaky test detection and test analytics for CI pipelines.
- [Datadog CI Visibility](https://www.datadoghq.com/product/ci-cd-monitoring/) - Pipeline, test and flaky-test observability across CI providers.
- [Trunk](https://trunk.io) - CI analytics and flaky test management with an optional merge queue.
- [xcresultparser](https://github.com/a7ex/xcresultparser) - Parses xcresult bundles into human- and machine-readable reports.

## Cross-Platform Stacks

*Flutter, React Native and KMP pipelines that run on macOS runners.*

- [EAS Build](https://expo.dev/eas) - Hosted build service for React Native and Expo apps, including iOS submissions.
- [Flutter CI/CD](https://docs.flutter.dev/deployment/cd) - Official guide to continuous delivery setups for Flutter apps.
- [Kotlin Multiplatform](https://kotlinlang.org/docs/multiplatform.html) - Shared Kotlin code across Android and iOS with CI implications for both.
- [React Native](https://reactnative.dev) - Cross-platform framework whose iOS builds exercise the full macOS CI toolchain.

## Must-Read Articles & Docs

*Worth your time — including, when they're published, our own engineering posts.*

- [About billing for GitHub Actions](https://docs.github.com/en/billing/managing-billing-for-your-products/managing-billing-for-github-actions/about-billing-for-github-actions) - How macOS minute multipliers work on hosted runners.
- [About self-hosted runners](https://docs.github.com/en/actions/hosting-your-own-runners) - GitHub's documentation for running your own runner infrastructure.
- [Cirrus Labs Blog](https://cirruslabs.org/blog/) - Engineering posts on macOS virtualization and CI from the tart team.
- [fastlane Docs](https://docs.fastlane.tools) - Reference documentation for the whole fastlane toolchain.
- [Xcode Cloud Documentation](https://developer.apple.com/documentation/xcode-cloud) - Apple's reference for its hosted CI/CD service.

<!-- TODO after publishing the Macrunara engineering blog series (see internal
     blog/ directory): add the four posts here, mixed in with external articles,
     never as a separate section. -->

## Contributing

Contributions welcome — please read the [contribution guidelines](contributing.md) first. One entry per pull request.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, [Macrunara](https://macrunara.com) has waived all copyright and related or neighboring rights to this work.
