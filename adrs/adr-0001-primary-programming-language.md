# **ADR-0001** Primary Programming Language

**Author**: @pfouilloux

![Accepted](https://img.shields.io/badge/status-accepted-success) ![Date](https://img.shields.io/badge/Date-13_Mar_2025-lightblue)

## Context and Problem Statement

We need to establish a primary programming language for system-level tool development that:

* Ensures memory safety without garbage collection pauses
* Provides cross-platform Linux compatibility with Windows, MacOS and others as nice to have.
* Enables safe low-level system interactions
* Supports community contribution through approachable tooling

The main pillars of our tool and library design are:

* Performance: The tool/library must be efficient and responsive, providing a smooth user experience.
* Security: The tool/library must handle system operations securely.
* Simplicity: The tool/library must be intuitive and easy to use.

## Decision Drivers

* Performance requirements for resource-constrained environments
* Security needs for privileged system operations
* Packaging and distribution simplicity across Linux flavors
* Ecosystem maturity for system programming tasks
* Community familiarity and learning curve considerations
* Multithreading/Async support: The language needs to handle multiple operations concurrently, such as extracting archives while creating desktop entries.
* OS Integration: The language needs to integrate with Linux desktop environments and file systems.
* Configuration management: We need to securely store and manage user preferences and application configurations.
* Command-line interface: The language must provide an intuitive CLI experience.
* Cross-platform support across Windows/MacOS and embedded platforms (nice to have)
* Rich ecosystem of libraries for file operations and desktop integration (nice to have)
* Strong type system to prevent bugs at compile time (nice to have)
* Memory safety guarantees to ensure security and stability (nice to have)

## Considered Options

* Rust with [tokio](https://tokio.rs/) and [config](https://github.com/rust-cli/config-rs)
* Go with [viper](https://github.com/spf13/viper)
* Python
* NodeJS

## Decision Outcome

Chosen option: **Rust with [tokio](https://tokio.rs/) because:

* Tokio's async runtime meets our concurrency needs for system utilities
* Cargo provides unified dependency management across projects
* Rust's borrow checker prevents common security vulnerabilities
* [tokio](https://tokio.rs/) will drive our async capabilities, allowing for concurrent operations.
* [leptos](https://leptos.dev/) will be used for website development and combined with [tauri](https://tauri.app/) for GUI development where applicable.

### Consequences

* Good, because Rust provides zero-cost abstractions and minimal runtime overhead ensuring optimal performance for installation operations
* Good, because Rust guarantees memory safety without garbage collection, critical for a system tool
* Good, because Rust's rich type system and ownership model prevent common bugs at compile time
* Good, because Tokio provides excellent concurrency support for handling multiple operations simultaneously
* Good, because of Rust's strong ecosystem for system programming and Linux integration
* Good, because Rust and Cargo support compilation for various Linux distributions
* Good, because of the active and growing community with high-quality libraries for file operations
* Bad, because Rust has a steep learning curve, especially for developers new to systems programming
* Bad, because Rust's powerful type system can lead to longer compilation times
* Bad, because finding experienced Rust developers might be challenging
* Bad, because some libraries might not be as mature as their counterparts in other ecosystems
* Bad, because Linux integration might require distribution-specific code paths

## Pros and Cons of the Options

### Rust with tokio and config

* Good, because Rust provides zero-cost abstractions and minimal runtime overhead ensuring optimal performance for installation operations
* Good, because Rust guarantees memory safety without garbage collection, critical for a system tool
* Good, because Rust's rich type system and ownership model prevent common bugs at compile time
* Good, because Tokio provides excellent concurrency support for handling multiple operations simultaneously
* Good, because of Rust's strong ecosystem for system programming and Linux integration
* Good, because Rust and Cargo support compilation for various Linux distributions
* Good, because of the active and growing community with high-quality libraries for file operations
* Bad, because Rust has a steep learning curve, especially for developers new to systems programming
* Bad, because Rust's powerful type system can lead to longer compilation times
* Bad, because finding experienced Rust developers might be challenging
* Bad, because some libraries might not be as mature as their counterparts in other ecosystems
* Bad, because Linux integration might require distribution-specific code paths

### Go with viper

Go was considered as a potential alternative due to its simplicity and strong concurrency model.

* Good, because the language is simple and easy to learn
* Good, because of Go's excellent concurrency support with goroutines
* Good, because of its fast compilation times
* Good, because of the strong standard library
* Good, because of cross-platform support across Linux distributions
* Bad, because Go has less fine-grained control over system resources
* Bad, because garbage collection might impact performance
* Bad, because Go's type system is less expressive
* Bad, because of Go's limited metaprogramming capabilities

### Python

Python was evaluated for its extensive ecosystem and development speed.

* Good, because python has a large ecosystem of libraries
* Good, because python supports rapid development and prototyping
* Good, because of excellent package management via pip
* Good, because of strong community support
* Good, because of rich data science and automation tools
* Bad, because the performance limitations due to interpreter
* Bad, because GIL limits true multithreading
* Bad, because dynamic typing can lead to runtime errors
* Bad, because package distribution complexity
* Bad, because it's resource intensive for desktop applications

### NodeJS

NodeJS was considered for its strong GUI framework support and JavaScript ecosystem.

* Good, because electron has a rich ecosystem for GUI development (Electron)
* Good, because js/ts is familiar to many developers
* Good, because of the large and active package ecosystem (npm)
* Good, because of nodejs' strong async programming model
* Good, because of the active community
* Bad, because electron apps are resource intensive and less performant than native solutions
* Bad, because of security concerns with npm dependencies
* Bad, because nodejs has limited system-level programming capabilities
* Bad, because it has high memory overhead

## More Information

* [**ADR-0002** Linting and Formatting Standards](adr-0002-linting-and-formatting-standards.md)
* [**ADR-0004** Release Management](adr-0004-release-management.md)
* [**ADR-0008** Shared Package Management Strategy](adr-0008-package-management-and-documentation.md)
* [**ADR-0009** Workspace Management](adr-0009-workspace-management.md)
* [**ADR-0011** Installers](adr-0011-installers.md)
