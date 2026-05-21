# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Current State

This repository is effectively empty. The only tracked files are:

- `README.md` — single line (`# realCookies`), no project description yet
- `LICENSE` — MIT, © 2025 fornew21c
- `.gitignore` — Flutter's standard ignore list (Dart/Flutter build artifacts, Android/iOS/macOS/Windows/Linux platform output, Pub caches, coverage, symbols)

There is no source code, no `pubspec.yaml`, no platform folders (`android/`, `ios/`, `lib/`, etc.), and no build/test tooling checked in yet. Treat any "how do I build/lint/test" question as not-yet-applicable until project scaffolding lands.

## Intended Stack (Inferred)

The `.gitignore` is the verbatim Flutter ignore template — every section (Flutter/Dart/Pub, Android, iOS/Xcode, macOS, Windows, Linux, coverage, symbols) is Flutter-specific. This is a strong signal that **realCookies is intended to be a Flutter application**. Until the project is initialized (e.g. `flutter create .`), do not assume a `lib/main.dart`, packages, or platform configuration exists.

If scaffolding the project, the `.gitignore` already covers the standard Flutter outputs, so a plain `flutter create` should not need ignore-file changes.

## Branch Conventions

The active development branch for AI-assisted work is `claude/add-claude-documentation-wm41O`. Commit and push work there; do not push to `main` without explicit instruction.

## When Adding Project Scaffolding

When real code lands, update this file with:

1. Concrete build / run / test / lint commands (e.g. `flutter pub get`, `flutter run`, `flutter test`, `flutter test path/to/file_test.dart`, `flutter analyze`).
2. The big-picture architecture (entry point, state management approach, routing, platform-specific code organization) — anything that requires reading multiple files to understand.
3. Any project-specific conventions that aren't obvious from a single file (naming, layering rules, code-generation steps such as `build_runner`).

Until then, this file intentionally stays brief — there is no architecture to summarize.
