# Changelog

All notable changes to this project will be documented in this file. See [standard-version](https://github.com/conventional-changelog/standard-version) for commit guidelines.

## [1.5.0](https://github.com/neoz/vscode-commit-assistant/compare/v1.4.1...v1.5.0) (2026-03-21)


### Features

* **diff:** implement smart diff summarization to fit token budget ([c3a22f8](https://github.com/neoz/vscode-commit-assistant/commit/c3a22f8e091d3a69137337bc7e6695ae9b7ec809))
* **extension:** add multi-repository auto-detection ([c5e6d1a](https://github.com/neoz/vscode-commit-assistant/commit/c5e6d1a9ddbd76d555ce53703c9a27592813e077))

### [1.4.1](https://github.com/neoz/vscode-commit-assistant/compare/v1.4.0...v1.4.1) (2026-02-22)

## [1.4.0](https://github.com/neoz/vscode-commit-assistant/compare/v1.3.0...v1.4.0) (2026-02-14)


### Features

* **commit:** add file deduplication for split commits ([2f22d17](https://github.com/neoz/vscode-commit-assistant/commit/2f22d17160585724508f8c73ba02f12aa5b1e0ce))

## [1.3.0](https://github.com/neoz/vscode-commit-assistant/compare/v1.2.0...v1.3.0) (2026-02-12)


### Features

* **extension:** add cancellation support for split commit workflow ([bd3b1eb](https://github.com/neoz/vscode-commit-assistant/commit/bd3b1ebef786c670d8380849e6685813cb400ee4))
* **git:** add staging readiness verification ([aed51b0](https://github.com/neoz/vscode-commit-assistant/commit/aed51b0a1109f5ad62be95e473900f05a2b58286))

## [1.2.0](https://github.com/neoz/vscode-commit-assistant/compare/v1.1.0...v1.2.0) (2026-02-10)


### Features

* **commit-assistant:** add split commit workflow ([190f0f8](https://github.com/neoz/vscode-commit-assistant/commit/190f0f8367c21f0ddbd991981e9103b09e28dd37))

## [1.1.0](https://github.com/neoz/vscode-commit-assistant/compare/v1.0.0...v1.1.0) (2026-02-05)


### Features

* add multi-provider support with VS Code Language Model API ([2a21c5f](https://github.com/neoz/vscode-commit-assistant/commit/2a21c5f2b67465da7bfaccc239392071edff3ad7))

## [1.0.0](https://github.com/neoz/vscode-commit-assistant/compare/v0.0.6...v1.0.0) (2026-02-05)


### ⚠ BREAKING CHANGES

* **roadmap:** first stable release with  roadmap

### Features

* **config:** add configurable timeout and custom prompt settings ([5f2e69f](https://github.com/neoz/vscode-commit-assistant/commit/5f2e69f5c918505055f780d7cb922f513e00154f))
* **extension:** add sensitive file filtering for commit message generation ([a1207b2](https://github.com/neoz/vscode-commit-assistant/commit/a1207b28be028a639a2522f4337427a9272d3dcf))


### Bug Fixes

* **config:** prevent prompt injection via workspace settings ([816834e](https://github.com/neoz/vscode-commit-assistant/commit/816834e44c9aa463c3337ae1acde62b111ce7f49))
* **git:** prevent command injection and path traversal attacks ([841ffca](https://github.com/neoz/vscode-commit-assistant/commit/841ffca47273afbbe9650c9262e28d8a71803bbd))


* **roadmap:** add GitHub Copilot provider support plan ([b547516](https://github.com/neoz/vscode-commit-assistant/commit/b5475166a39a4f1687f01e585bd61ca8fcf3f750))

### [0.0.6](https://github.com/neoz/vscode-commit-assistant/compare/v0.0.5...v0.0.6) (2026-02-04)


### Features

* **extension:** add split commit detection and staging workflow ([f484907](https://github.com/neoz/vscode-commit-assistant/commit/f484907f5e4aa58c7f1cba02f145d66c15f56c0c))

### [0.0.5](https://github.com/neoz/vscode-commit-assistant/compare/v0.0.4...v0.0.5) (2026-02-01)

### [0.0.4](https://github.com/neoz/vscode-commit-assistant/compare/v0.0.3...v0.0.4) (2026-02-01)

### [0.0.3](https://github.com/neoz/vscode-commit-assistant/compare/v0.0.2...v0.0.3) (2026-01-30)

### [0.0.2](https://github.com/your-username/your-repo/compare/v0.0.1...v0.0.2) (2026-01-30)


### Features

* **config:** add configurable settings for diff length and prompt template ([b6a5da3](https://github.com/your-username/your-repo/commit/b6a5da311e54b3367849ade34aec9b11f9349f88))

### 0.0.1 (2026-01-30)


### Bug Fixes

* **extension:** add cross-platform support for commit message generation eb45474
* **extension:** remove dangerously-skip-permissions flag from claude command d12c575
