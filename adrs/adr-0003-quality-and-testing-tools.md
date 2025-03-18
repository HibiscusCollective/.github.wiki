# **ADR-0003** Testing Standards

**Author**: @pfouilloux

![Accepted](https://img.shields.io/badge/status-accepted-success) ![Date](https://img.shields.io/badge/Date-13_Mar_2025-lightblue)

## Context and Problem Statement

All Rust projects within the organization need a consistent testing standard to ensure reliability, correctness, and maintainability. This decision establishes the core testing frameworks and methodologies that apply across projects.

Based on our primary programming language decision (per [ADR-0001](adr-0001-primary-programming-language.md)), we need a testing approach that leverages Rust's strengths while accounting for different project types including:

* System utilities and CLI tools
* Library crates and shared components
* Web applications using Leptos (where applicable)
* GUI applications using Tauri (where applicable)

## Decision Drivers

* Consistency with Rust ecosystem standards
* Cross-project test result compatibility
* Minimal CI/CD pipeline overhead
* Ease of setup for new contributors
* Coverage metrics for critical components
* Balance between testing thoroughness and development velocity
* Support for diverse testing patterns (property-based, integration, fuzz)

## Considered Options

* **Rust Testing Stack**: Rust's built-in testing framework + proptest + cargo-tarpaulin
* **Enhanced Rust Testing**: Rust testing stack + cargo-insta + playwright for web app / tauri app testing  
* **Minimal Testing Approach**: Only use language-native testing tools with minimal external dependencies

## Decision Outcome

Chosen option: **Rust Testing Stack** consisting of:

* Rust's built-in testing framework (`#[test]` attribute)
* Property-based testing with `proptest` crate
* Coverage reporting with `cargo-tarpaulin`
* Snapshot testing with `cargo-insta` for complex outputs
* UI testing with `playwright` for web app / tauri app testing

### Standard Implementation

Organizational projects will implement:

1. Required unit tests for cross-module/public apis
2. Integration tests for user-facing functionality
3. 80% minimum coverage for core libraries
4. Property-based tests for complex algorithms
5. Snapshot tests for UI components (where applicable)
6. UI tests for web app / tauri app (where applicable)

### Consequences

* Good, because it establishes consistent test patterns across projects
* Good, because it leverages Rust's built-in testing capabilities
* Good, because it supports both simple and advanced testing methodologies
* Good, because it enables objective quality measurement
* Bad, because implementing property tests requires additional expertise
* Bad, because full coverage tracking adds CI overhead

## Pros and Cons of the Options

### Rust Testing Stack

* Good, because it's well-integrated with the Rust ecosystem
* Good, because it has minimal external dependencies
* Good, because it provides property-based testing via proptest
* Good, because it avoids unnecessary mocking
* Good, because it's well-suited for testing CLI applications
* Bad, because some complex testing scenarios may require additional tools
* Bad, because setting up test fixtures for file system operations can be verbose

### Enhanced Rust Testing

* Good, because it extends Rust's native testing capabilities with additional tools
* Good, because mockall provides powerful mocking capabilities when needed
* Good, because cargo-insta enables snapshot testing for complex outputs
* Good, because it maintains compatibility with the Rust ecosystem
* Good, because it offers more sophisticated testing approaches for complex scenarios
* Bad, because it introduces additional dependencies
* Bad, because it has a steeper learning curve for contributors

### Minimal Testing Approach

* Good, because it's simple to set up and maintain
* Good, because it has the lowest learning curve
* Good, because it integrates well with language-native tooling
* Bad, because it may miss important testing scenarios
* Bad, because it lacks specialized testing capabilities for complex operations
* Bad, because it provides limited coverage reporting without additional tools

## More Information

* [**ADR-0001** Primary Programming Language](adr-0001-primary-programming-language.md)
* [**ADR-0002** Code Quality Standards](adr-0002-linting-and-formatting-standards.md)
* [**ADR-0004** Release Management](adr-0004-release-management.md)
