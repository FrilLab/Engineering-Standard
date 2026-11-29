# Rust setup

Copy the CI and Dependabot examples into `.github/workflows/ci.yml` and `.github/dependabot.yml`. Keep the committed Cargo.lock for applications. List each independent workspace root in Dependabot. Select the project's supported runner and toolchain and add its MSRV and target matrix when applicable.

Use the common secret scan and dependency review. Use `rust` in CodeQL's language matrix when available. CodeQL can run Rust macros and build scripts during extraction, so run that scan on reviewed main in an isolated job. Use `cargo audit` for the full lockfile and triage RustSec results. Keep all package and release credentials outside CI checks.
