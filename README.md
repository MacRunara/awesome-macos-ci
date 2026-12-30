<!--lint ignore awesome-heading-->
# Awesome macOS CI [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

> A curated list of tools, services and reading for iOS/macOS CI/CD — hosted runners, self-hosted virtualization, signing, caching and more.

Maintained by the team behind **Macrunara** — dedicated Mac mini M4/M6 runners for GitHub Actions, up to 2× faster than hosted M1 runners. [Install from the Marketplace →](https://github.com/marketplace/macrunara)

*This list is maintained by the Macrunara team. Competitors are listed honestly — the value of the list is its neutrality. Macrunara holds the first slot of the Hosted Runners section as list maintainer; every other entry is alphabetical.*

<!-- All 51 entries link-checked on 2026-11-21 (accessibility for sites,
     pushed_at/stars via GitHub API for repos). Per-entry results are in the
     HTML comments next to each entry. Re-run before each monthly update. -->

## Contents

- [Hosted Runners & CI Services](#hosted-runners--ci-services)
- [Self-Hosted Virtualization](#self-hosted-virtualization)
- [Signing & Distribution](#signing--distribution)
- [Build & Test Tooling](#build--test-tooling)
- [Caching & Speed](#caching--speed)
- [Monitoring & Analytics](#monitoring--analytics)
- [Cross-Platform Stacks](#cross-platform-stacks)
- [Must-Read Articles & Docs](#must-read-articles--docs)

## Hosted Runners & CI Services

*Buy build minutes or dedicated machines — no hardware to own.*

- [Macrunara](https://macrunara.com) - Dedicated Mac mini M4/M6 runners for GitHub Actions with a preinstalled iOS/macOS CI toolchain — zero environment setup.  <!-- ✓ 2026-11-21 -->
- [Bitrise](https://www.bitrise.io) - Mobile-first CI/CD platform with managed macOS stacks for iOS builds.  <!-- ✓ 2026-11-21 -->
- [Buildkite](https://buildkite.com) - Hybrid CI whose agents run on your own Mac hardware behind a hosted control plane.  <!-- ✓ 2026-11-21 -->
- [CircleCI](https://circleci.com) - Hosted CI service offering macOS executors for Apple platform builds.  <!-- ✓ 2026-11-21 -->
- [Codemagic](https://codemagic.io) - CI/CD service focused on Flutter and native mobile apps with macOS build machines.  <!-- ✓ 2026-11-21 -->
- [Embody Runners](https://www.testmuai.com/embody/github-actions-runners/) - Managed runners for GitHub Actions on Apple Silicon macOS and Linux, with a fresh virtual machine for each job.
- [GitHub Actions](https://github.com/features/actions) - GitHub's built-in CI with hosted macOS runners, free for public repositories.  <!-- ✓ 2026-11-21 -->
- [MacStadium](https://www.macstadium.com) - Dedicated Mac hosting and Orka virtualization for private CI clouds.  <!-- ✓ 2026-11-21 -->
- [MacWeb](https://www.macweb.com) - Mac mini and Mac Studio colocation and rental for build farms.  <!-- ✓ 2026-11-21 -->
- [Namespace](https://namespace.so) - Hosted CI runners including Apple Silicon macOS instances with remote caching.  <!-- ✓ 2026-11-21 -->
- [WarpBuild](https://www.warpbuild.com) - Drop-in faster runners for GitHub Actions, including Apple Silicon macOS.  <!-- ✓ 2026-11-21 -->
- [Xcode Cloud](https://developer.apple.com/xcode-cloud/) - Apple's own CI/CD service integrated into Xcode and App Store Connect.  <!-- ✓ 2026-11-21 -->

## Self-Hosted Virtualization

*Run ephemeral macOS VMs on your own Apple hardware.*

- [Anka](https://veertu.com) - Veertu's virtualization platform for building and orchestrating macOS VMs on Apple hardware.  <!-- ✓ 2026-11-21 -->
- [Cilicon](https://github.com/traderepublic/Cilicon) - Self-hosted macOS CI runner that provisions ephemeral VMs with tart.  <!-- ✓ 2026-11-21 · last push 2026-09-14 · 1.2k★ -->
- [Cirrus CLI](https://github.com/cirruslabs/cirrus-cli) - CLI for running CI pipelines inside tart VMs or containers on your own machines.  <!-- ✓ 2026-11-21 · last push 2026-06-23 · 294★ -->
- [GitHub Actions Runner](https://github.com/actions/runner) - Official self-hosted runner agent with macOS support for your own hardware.  <!-- ✓ 2026-11-21 · last push 2026-11-20 · 6.4k★ -->
- [ipsw](https://github.com/blacktop/ipsw) - Swiss-army-knife CLI for downloading and researching Apple firmware, handy for VM images.  <!-- ✓ 2026-11-21 · last push 2026-11-20 · 4.0k★ -->
- [tart](https://github.com/cirruslabs/tart) - Virtualization toolset for building, running and managing macOS VMs on Apple Silicon.  <!-- ✓ 2026-11-21 · last push 2026-11-17 · 8.0k★ -->
- [VFKit](https://github.com/crc-org/vfkit) - Lightweight command-line virtualization for macOS built on Virtualization.framework.  <!-- ✓ 2026-11-21 · last push 2026-11-16 · 438★ -->

## Signing & Distribution

*Certificates, provisioning profiles, beta distribution and notarization.*

- [App Store Connect API](https://developer.apple.com/documentation/appstoreconnectapi) - REST API for automating provisioning, TestFlight and App Store workflows without Apple ID passwords.  <!-- ✓ 2026-11-21 -->
- [fastlane](https://github.com/fastlane/fastlane) - Automation toolkit for iOS and Android builds, signing and release.  <!-- ✓ 2026-11-21 · last push 2026-11-20 · 42.4k★ -->
- [Firebase App Distribution](https://firebase.google.com/products/app-distribution) - Google's beta distribution channel for pre-release iOS and Android builds.  <!-- ✓ 2026-11-21 -->
- [match](https://docs.fastlane.tools/actions/match/) - fastlane's approach to syncing signing certificates and profiles via a Git repo.  <!-- ✓ 2026-11-21 -->
- [Notarizing macOS Software](https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution) - Apple's official guide to Developer ID notarization before distribution.  <!-- ✓ 2026-11-21 -->
- [Runway](https://www.runway.team) - Release management platform that coordinates mobile releases across teams and tools.  <!-- ✓ 2026-11-21 -->
- [TestFlight](https://developer.apple.com/testflight/) - Apple's beta testing service for distributing pre-release apps to testers.  <!-- ✓ 2026-11-21 -->

## Build & Test Tooling

*xcodebuild's surroundings: project generation, output formatting, test reports.*

- [actionlint](https://github.com/rhysd/actionlint) - Static checker for GitHub Actions workflow files.  <!-- ✓ 2026-11-21 · last push 2026-07-16 · 4.4k★ -->
- [Mint](https://github.com/yonaskolb/Mint) - Package manager for installing and caching Swift command-line tools.  <!-- ✓ 2026-11-21 · last push 2026-01-03 · 2.5k★ -->
- [SwiftLint](https://github.com/realm/SwiftLint) - Style and convention enforcement for Swift, typically run as a CI gate.  <!-- ✓ 2026-11-21 · last push 2026-11-21 · 19.8k★ -->
- [Tuist](https://github.com/tuist/tuist) - Project generation and content-addressed build caching for large Xcode codebases.  <!-- ✓ 2026-11-21 · last push 2026-11-21 · 5.9k★ -->
- [XCTestHTMLReport](https://github.com/XCTestHTMLReport/XCTestHTMLReport) - HTML report generation from Xcode test results for CI artifacts.  <!-- ✓ 2026-11-21 · last push 2026-11-09 · 772★ -->
- [XcodeGen](https://github.com/yonaskolb/XcodeGen) - Generates Xcode projects from a YAML spec so project files stay git-friendly.  <!-- ✓ 2026-11-21 · last push 2026-11-19 · 9.0k★ -->
- [xcbeautify](https://github.com/cpisciotta/xcbeautify) - Pretty-printer and formatter for xcodebuild output in CI logs.  <!-- ✓ 2026-11-21 · last push 2026-08-10 · 1.6k★ -->
- [xcodes](https://github.com/XcodesOrg/xcodes) - CLI for installing and switching between multiple Xcode versions.  <!-- ✓ 2026-11-21 · last push 2026-11-11 · 4.9k★ -->
- [xcpretty](https://github.com/xcpretty/xcpretty) - Classic formatter for xcodebuild output with JUnit-style reports (maintenance mode, still bundled with fastlane).  <!-- ✓ 2026-11-21 · last push 2025-03-26 · 4.0k★ -->

## Caching & Speed

*Dependency caches, build caches and acceleration techniques.*

- [actions/cache](https://github.com/actions/cache) - Official caching action for dependencies and build outputs in GitHub Actions.  <!-- ✓ 2026-11-21 · last push 2026-07-15 · 5.6k★ -->
- [Bazel](https://bazel.build) - Build system with hermetic, content-addressed remote caching used by large iOS codebases.  <!-- ✓ 2026-11-21 -->
- [ccache](https://ccache.dev) - Compiler cache for C-family languages that speeds up rebuilds of native dependencies.  <!-- ✓ 2026-11-21 -->
- [Gradle Build Cache](https://docs.gradle.org/current/userguide/build_cache.html) - Reusable task-output caching for Android builds on macOS runners.  <!-- ✓ 2026-11-21 -->
- [sccache](https://github.com/mozilla/sccache) - Shared compilation cache for C, C++ and Rust with cloud storage backends.  <!-- ✓ 2026-11-21 · last push 2026-11-21 · 8.0k★ -->

## Monitoring & Analytics

*CI duration, failure rates, flaky tests and cost tracking.*

- [BuildPulse](https://buildpulse.io) - Flaky test detection and test analytics for CI pipelines.  <!-- ✓ 2026-11-21 -->
- [Datadog CI Visibility](https://www.datadoghq.com/product/ci-cd-monitoring/) - Pipeline, test and flaky-test observability across CI providers.  <!-- ✓ 2026-11-21 -->
- [Trunk](https://trunk.io) - CI analytics and flaky test management with an optional merge queue.  <!-- ✓ 2026-11-21 -->
- [xcresultparser](https://github.com/a7ex/xcresultparser) - Parses xcresult bundles into human- and machine-readable reports.  <!-- ✓ 2026-11-21 · last push 2026-11-21 · 151★ -->

## Cross-Platform Stacks

*Flutter, React Native and KMP pipelines that run on macOS runners.*

- [EAS Build](https://expo.dev/eas) - Hosted build service for React Native and Expo apps, including iOS submissions.  <!-- ✓ 2026-11-21 -->
- [Flutter CI/CD](https://docs.flutter.dev/deployment/cd) - Official guide to continuous delivery setups for Flutter apps.  <!-- ✓ 2026-11-21 -->
- [Kotlin Multiplatform](https://kotlinlang.org/docs/multiplatform.html) - Shared Kotlin code across Android and iOS with CI implications for both.  <!-- ✓ 2026-11-21 -->
- [React Native](https://reactnative.dev) - Cross-platform framework whose iOS builds exercise the full macOS CI toolchain.  <!-- ✓ 2026-11-21 -->

## Must-Read Articles & Docs

*Worth your time — including, when they're published, our own engineering posts.*

- [About billing for GitHub Actions](https://docs.github.com/en/billing/managing-billing-for-your-products/managing-billing-for-github-actions/about-billing-for-github-actions) - How macOS minute multipliers work on hosted runners.  <!-- ✓ 2026-11-21 -->
- [About self-hosted runners](https://docs.github.com/en/actions/hosting-your-own-runners) - GitHub's documentation for running your own runner infrastructure.  <!-- ✓ 2026-11-21 -->
- [fastlane Docs](https://docs.fastlane.tools) - Reference documentation for the whole fastlane toolchain.  <!-- ✓ 2026-11-21 -->
- [Xcode Cloud Documentation](https://developer.apple.com/documentation/xcode/xcode-cloud) - Apple's reference for its hosted CI/CD service.  <!-- ✓ 2026-11-21 -->

<!-- TODO after publishing the Macrunara engineering blog series (see internal
     blog/ directory): add the four posts here, mixed in with external articles,
     never as a separate section. -->

## Contributing

Contributions welcome — please read the [contribution guidelines](contributing.md) first. One entry per pull request.

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the Macrunara team has waived all copyright and related or neighboring rights to this work.
