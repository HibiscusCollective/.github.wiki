# **ADR-0002** Code Quality Standards

**Author**: @pfouilloux

![Accepted](https://img.shields.io/badge/status-accepted-success) ![Date](https://img.shields.io/badge/Date-13_Mar_2025-lightblue)

## Context and Problem Statement

All organization projects using Rust (per [ADR-0001](adr-0001-primary-programming-language.md)) must enforce:

1. Consistent code formatting across contributors
2. Common vulnerability prevention patterns
3. Unified development environment setup
4. Cross-project maintenance efficiency

Typically, long style guides and documentation are ineffective as they require a lot of mental effort and time to read and understand. Changes are difficult to communicate, and maintaining the spec is time consuming. This is amplified in a distributed team of voluntary contributors. Therefore we need automated tools to analyze the code in real time, identify potential issues and suggest improvements. We also need a more comprehensive set of validations to run prior to each commit and in the CI/CD pipeline for each pull request.

## Decision Drivers

* Security requirements from ADR-0001
* Community contribution scalability
* CI/CD pipeline performance
* VS Code/rust-analyzer compatibility
* Alignment with Rust ecosystem best practices
* Performance: Minimal impact on developer workflow and CI runtime
* Security: Audit-friendly configuration and vulnerability-free dependencies
* Configurability: Balance between strict defaults and project-specific needs
* Error prevention: Catch common Rust memory issues and safety concerns
* Learning curve: Accessible to contributors new to systems programming

## Considered Options

* **Rustfmt + Clippy** - Official Rust tools
* **dprint** - Unified formatter with Rust support
* **Custom combination** - Mix of rust-analyzer integrations and other tooling

## Decision Outcome

Chosen option: **rustfmt + clippy** configured through:

1. Shared configuration presets
2. `.rustfmt.toml` in project roots for project specific lints
3. `[lints]` table in Cargo.toml for project specific config

### Consequences

* Good, because uses battle-tested tools with strong IDE integration
* Good, because meets all Rust language support requirements
* Good, because aligns with Rust community standards
* Good, because provides a consistent development experience
* Good, because simplifies cross-project maintenance
* Bad, because may require customization for project-specific rules

### Verification

Implementation will be verified by:

1. `cargo fmt --check` in CI pipeline
2. `cargo clippy -- -D warnings` pre-commit hooks
3. `cargo audit` in nightly builds

## Pros and Cons of the Options

### Rustfmt + Clippy

* Good, because official Rust tools with guaranteed compatibility
* Good, because strong IDE integration (rust-analyzer/VS Code)
* Good, because security-scanned dependencies from crates.io
* Good, because comprehensive Rust-specific linting rules
* Good, because regular updates and maintenance from the Rust team
* Neutral, because configuration options are somewhat limited

### dprint

* Good, because unified configuration format
* Good, because faster formatting through parallel processing
* Bad, because limited Rust linting capabilities
* Bad, because less mature than Clippy
* Bad, because less Rust-specific optimizations

### Custom combination

* Good, because maximum flexibility
* Good, because can be tailored to project-specific needs
* Bad, because high maintenance overhead
* Bad, because inconsistent contributor experience
* Bad, because requires more documentation and onboarding

## More Information

* [**ADR-0001** Primary Programming Language](adr-0001-primary-programming-language.md)
* [**ADR-0003** Quality and Testing Tools](adr-0003-quality-and-testing-tools.md)
