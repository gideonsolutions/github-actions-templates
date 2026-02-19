# GitHub Actions Templates

Ready-to-use GitHub Actions CI/CD workflow files for all mainstream languages and frameworks.

## Available Templates

| Language | CI Workflow | Publish/Deploy |
|----------|-------------|----------------|
| Python | `pytest` + `ruff` + `mypy` | PyPI (trusted publishing) |
| JavaScript | `npm` + `eslint` + `jest` | npm |
| TypeScript | `npm` + `tsc` + `eslint` + `vitest` | — |
| Rust | `cargo test` + `clippy` + `fmt` | crates.io |
| Go | `go test` + `go vet` + `golangci-lint` | — |
| Java (Maven) | `mvn verify` | — |
| Java (Gradle) | `gradle build` | — |
| C# / .NET | `dotnet build` + `dotnet test` | — |
| Ruby | `bundle install` + `rspec` | — |
| PHP | `composer install` + `phpunit` | — |
| Swift | `swift build` + `swift test` | — |
| Kotlin | `gradle build` | — |
| C/C++ | CMake + CTest | — |
| Elixir | `mix test` + `mix format` | — |
| Dart | `dart analyze` + `dart test` | — |
| Scala | `sbt test` | — |
| Docker | Build + push to GHCR | GHCR |

## Usage

1. Copy the workflow file for your language from `workflows/<language>/` into your project's `.github/workflows/` directory.

2. Adjust as needed (e.g., change language versions in the matrix, add environment variables, etc.).

**Example:**

```bash
# Copy the Python CI workflow into your project
mkdir -p .github/workflows
cp workflows/python/ci.yml .github/workflows/ci.yml
```

Or simply copy the raw YAML contents from this repo into your workflow file.

## Design Principles

- **Triggers:** Each CI workflow runs on `push` and `pull_request` to `main`
- **Matrix builds:** Multiple language/runtime versions tested where applicable
- **Dependency caching:** Built-in caching for pip, npm, cargo, Go modules, Maven, Gradle, Bundler, etc.
- **Minimal:** Just what you need to get CI running — not bloated

## Publish Workflows

Publish workflows trigger on version tags (`v*`). Required setup:

| Target | Required Secret / Config |
|--------|--------------------------|
| PyPI | [Trusted publishing](https://docs.pypi.org/trusted-publishers/) (no secret needed) |
| npm | `NPM_TOKEN` secret |
| crates.io | `CARGO_REGISTRY_TOKEN` secret |
| GHCR | Uses built-in `GITHUB_TOKEN` (no secret needed) |

## License

[Apache 2.0](LICENSE)
