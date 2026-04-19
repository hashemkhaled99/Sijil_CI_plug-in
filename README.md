Hyper-Strict Polyglot CI
========================

A bleeding-edge, zero-configuration Continuous Integration pipeline for modern engineering teams.

This project provides an ultra-fast, highly parallelized CI engine designed for monorepos utilizing Python, Go, and React. By abandoning legacy toolchains (like ESLint, Black, and Flake8) in favor of high-performance, Rust-backed linters, this plug-in enforces aggressive code quality standards without sacrificing developer speed.

Key Features
------------
* Zero-Config Plug-in: Developers simply call the action; all strict rulesets (biome.json, pyproject.toml, .golangci.yml) are centrally managed and automatically applied.
* Intelligent Execution: Utilizes advanced path-filtering to detect exactly which language files were changed. If a developer only edits React components, the Go and Python checks are bypassed, drastically reducing compute costs and wait times.
* True Parallelization: Spins up isolated environments for each language, running all required checks simultaneously.
* Dynamic Matrix Reporting: Automatically generates a clean, readable Markdown summary table in the GitHub Actions UI showing what was detected, run, or skipped.

The Tech Stack & Enforced Rules
-------------------------------
This pipeline establishes a "Zero Legacy" policy, enforcing best-in-class standards across the board:

* Python (Powered by Ruff)
  - Replaces Flake8, Black, and Isort with a single unified engine.
  - Strictness: Enforces ALL rules (select = ["ALL"]).
  - Complexity: Caps McCabe complexity at a maximum of 5.
  - Documentation: Mandates strict Google-style docstrings.

* Go (Powered by Golangci-lint)
  - Runs on the cutting-edge Go 1.26.1 toolchain, compiled from source at runtime to guarantee zero binary-mismatch errors.
  - Strictness: Implements an aggressive depguard.
  - Logging: Permanently bans the standard fmt and log packages, forcing developers to use structured log/slog.

* React / JavaScript / TypeScript (Powered by Biome v2)
  - Completely eradicates ESLint and Prettier for lightning-fast formatting, linting, and import sorting.
  - Complexity: Strictly caps Cognitive Complexity at 5.
  - Immutability: Enforces strict immutable const declarations.

Why Use This?
-------------
This pipeline is built for teams that want to eliminate "nitpick" code-review comments and catch junior mistakes instantly. It guarantees that no matter who commits the code, the resulting architecture remains highly modular, rigorously tested, and easily scalable.
