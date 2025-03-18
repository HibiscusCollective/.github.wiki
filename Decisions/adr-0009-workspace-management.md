# **ADR-0009** Workspace Management Standards

**Author**: @pfouilloux

![Accepted](https://img.shields.io/badge/status-accepted-success) ![13 March 2025](https://img.shields.io/badge/Date-13_Mar_2025-lightblue)

## Context and Problem Statement

All organization projects require a consistent approach to workspace management that ensures reproducible development environments across different platforms and project types.

Based on our primary technology decisions (per [ADR-0001](adr-0001-primary-programming-language.md)), we need workspace standards that enable:

* Consistent developer experiences across Windows, macOS, and Linux
* Reproducible build environments for various project types
* CI/CD environment parity with local development
* Simplified onboarding for new contributors
* Standardized development tooling across projects

## Decision Drivers

* Cross-project consistency for contributor experience
* Cross-platform compatibility (Windows, macOS, Linux)
* Minimized setup time for new contributors
* Integration with package management standards (per [ADR-0008](adr-0008-package-management-and-documentation.md))
* Support for CI/CD practices (per [ADR-0007](adr-0007-continuous-integration-and-deployment.md))
* Flexibility for different project types (CLI, web, GUI applications)
* Enablement of security scanning standards (per [ADR-0005](adr-0005-security-vulnerability-scanning-tools.md))
* Low maintenance overhead for small teams

## Considered Options

* Mise-en-place + Dagger
* Nix
* DevContainers
* direnv + asdf
* Dagger (standalone)

## Decision Outcome

The following standards are established for workspace management across all organization projects:

* **Primary Development Environment Tool**: [Mise-en-place](https://mise.jdx.dev/)
  * Standardized `.mise.toml` configuration in all repositories
  * Centralized task definitions for common operations
  * Consistent toolchain version management

* **CI/CD Environment Compatibility**: [Dagger](https://dagger.io/)
  * Standardized pipeline configurations
  * Local development/CI environment parity
  * Cross-platform build verification

This combination provides an effective balance between developer experience, cross-platform compatibility, and CI/CD pipeline reproducibility while maintaining simplicity for small teams and volunteer contributors.

### Consequences

* Good, because standardized environment configuration reduces "works on my machine" issues
* Good, because mise-en-place provides cross-platform compatibility with simple commands
* Good, because Dagger ensures local/CI environment parity
* Good, because onboarding new contributors becomes significantly simpler
* Good, because no system-level package manager requirements reduces setup friction
* Good, because Windows support enables broader contributor participation
* Good, because task standardization creates consistent workflows across projects
* Bad, because maintaining shared configurations requires organizational coordination
* Bad, because complex projects may still need additional platform-specific configurations
* Bad, because some contributors may be unfamiliar with these tools initially

### Confirmation

Compliance with this ADR will be confirmed through:

1. Presence of standardized `.mise.toml` configuration in all repositories
2. Successful cross-platform environment setup verification in CI
3. New contributor onboarding time metrics
4. Consistent integration with organization CI/CD workflows
5. Cross-project compatibility of shared development tasks

## Pros and Cons of the Options

### Mise-en-place + Dagger

This combination uses Mise-en-place for environment management and task running, and Dagger for CI/CD reproducibility.

* Good, because cross-platform support through Mise-en-place
* Good, because Mise-en-place provides consistent commands and task running
* Good, because Dagger enables CI/CD reproducibility
* Good, because no system-level package manager requirements
* Good, because it works well with Windows development environments
* Good, because it integrates with existing tooling choices

### Nix

A purely functional package manager that enables reproducible builds.

* Good, because it provides reproducible builds
* Good, because it has declarative configuration
* Good, because it has a large package ecosystem
* Good, because it has good caching
* Bad, because it has limited Windows support
* Bad, because it has a complex learning curve
* Bad, because it has poor IDE integration
* Bad, because it has challenging WiX integration
* Bad, because it requires system-level changes

### DevContainers

Container-based development environments that can be integrated with IDEs.

* Good, because it has good IDE integration
* Good, because it provides platform independence
* Good, because it enables reproducible environments
* Good, because it allows easy onboarding
* Bad, because of Windows performance issues
* Bad, because it is resource intensive
* Bad, because it requires Docker
* Bad, because it has limited offline support
* Bad, because it makes multi-platform builds complex

### direnv + asdf

A combination of environment variable management and version management tools.

* Good, because it has simple configuration
* Good, because it provides language version management
* Good, because it has shell integration
* Good, because it is lightweight
* Bad, because it has limited Windows support
* Bad, because it requires manual tool installation
* Bad, because it lacks build reproducibility
* Bad, because it is redundant with Mise-en-place
* Bad, because it has poor IDE integration

### Dagger (standalone)

A programmable CI/CD engine that runs pipelines in containers.

* Good, because it provides CI/CD reproducibility
* Good, because it uses container-based builds
* Good, because it has cross-platform support
* Good, because it has good caching
* Good, because it has a modern architecture
* Bad, because it has a learning curve
* Bad, because it has limited local development features
* Bad, because it has container overhead
* Bad, because it is a new technology
* Bad, because it has documentation gaps

## More Information

### Implementation Details

#### Standard Development Environment Configuration

* Mise-en-place configuration (`.mise.toml`) containing:
  * **Core Tools**:
    * Rust toolchain management (specified version per project)
    * Node.js (for web applications)
    * Project-specific build tools

  * **Standard Tasks**:
    * `mise run setup` - Initial project setup
    * `mise run test` - Run project tests
    * `mise run lint` - Run linting tools
    * `mise run build` - Build project artifacts
    * `mise run docs` - Generate documentation

* Language-specific configurations integrated with quality tools (per [ADR-0002](adr-0002-linting-and-formatting-standards.md), [ADR-0003](adr-0003-quality-and-testing-tools.md))

#### Standard CI/CD Integration

* Dagger pipeline configurations with:
  * Common pipeline components shared across repositories
  * Environment parity between local development and CI
  * Testing matrix for multi-platform compatibility
  * Integration with security scanning (per [ADR-0005](adr-0005-security-vulnerability-scanning-tools.md))
  * Supply chain verification (per [ADR-0006](adr-0006-supply-chain-security-and-license-compliance.md))
  * Release management automation (per [ADR-0004](adr-0004-release-management.md))

#### Platform-Specific Setup

##### Windows

* WiX toolset integration through direct installation
* Visual Studio Build Tools management
* Code signing tools

##### macOS

* XCode command line tools
* pkgbuild and productbuild
* Notarization tools

##### Linux

* Standard build tools
* Debian packaging utilities
* AppImage creation tools

### Risks and Mitigations

#### Risks

* Platform-specific tool availability
* Build reproducibility across environments
* CI/CD environment consistency
* Learning curve for new developers
* Limited IDE integration

#### Mitigations

* Comprehensive documentation
* CI/CD validation of builds
* Automated environment setup
* Platform-specific test matrices
* IDE configuration templates

### Related Decisions

* [**ADR-0001**: Primary Programming Language](adr-0001-primary-programming-language.md)
* [**ADR-0002**: Code Quality Standards](adr-0002-linting-and-formatting-standards.md)
* [**ADR-0003**: Testing Standards](adr-0003-quality-and-testing-tools.md)
* [**ADR-0004**: Release Management Standards](adr-0004-release-management.md)
* [**ADR-0005**: Security Vulnerability Scanning Standards](adr-0005-security-vulnerability-scanning-tools.md)
* [**ADR-0006**: Supply Chain Security and License Compliance Standards](adr-0006-supply-chain-security-and-license-compliance.md)
* [**ADR-0007**: Continuous Integration and Deployment Standards](adr-0007-continuous-integration-and-deployment.md)
* [**ADR-0008**: Package Management and Documentation Standards](adr-0008-package-management-and-documentation.md)
