# **ADR-0010** Code Signing and Distribution Standards

**Author**: @pfouilloux

![Accepted](https://img.shields.io/badge/status-accepted-success) ![Date](https://img.shields.io/badge/Date-13_Mar_2025-lightblue)

## Context and Problem Statement

All organization projects that produce binary artifacts require a consistent approach to code signing and distribution across multiple platforms (Windows, macOS, Linux).

Based on our primary technology decisions (per [ADR-0001](adr-0001-primary-programming-language.md)), we need organization-wide standards for:

* Secure code signing for verifying binary authenticity
* Consistent distribution methods for all software types
* Platform-specific package formats for different application types
* Streamlined installation experience for end users

## Decision Drivers

* Cross-platform binary authenticity verification
* Platform-appropriate distribution methods
* Integration with CI/CD standards (per [ADR-0007](adr-0007-continuous-integration-and-deployment.md))
* Support for package managers on each platform
* Clean installation and uninstallation processes
* Minimal dependencies for end users
* Update mechanisms appropriate to application type
* Security standards compliance (per [ADR-0005](adr-0005-security-vulnerability-scanning-tools.md))
* Low maintenance overhead for small teams

### Platform-Specific Requirements

#### Windows

* Standalone executable with optional MSI package
* Path integration
* Code signing for security warnings prevention

#### macOS

* Homebrew formula
* Standalone binary distribution
* Code signing and notarisation

#### Linux

* Primary: DEB package for Debian/Ubuntu
* Secondary: RPM for Fedora/RHEL
* Package manager integration

## Considered Options

* Sigstore + Platform-Specific Package Tools
* GitHub Releases + Platform Package Managers
* Custom Distribution Server

## Decision Outcome

The following standards are established for code signing and distribution across all organization projects:

### Code Signing Standards

* **Primary Signing Solution**: [Sigstore](https://www.sigstore.dev/) for all distributable artifacts
  * Keyless signing with OIDC identity integration
  * Transparency log for verification
  * CI/CD integration for automated signing

### Distribution Standards by Application Type

#### Command-Line Applications

* **Windows**: Standalone executable with optional MSI using WiX Toolset
* **macOS**: Homebrew formula with standalone binary fallback
* **Linux**: DEB package (primary) with RPM package (secondary)

#### Library Packages

* **Rust**: crates.io with appropriate documentation and examples
* **JavaScript**: npm registry with TypeScript type definitions where applicable

#### Web Applications

* Docker container images with Sigstore signing
* Kubernetes deployment manifests with clear versioning

This approach provides secure code signing while enabling platform-native distribution methods across all supported application types.

### Consequences

* Good, because it standardizes binary authenticity verification across the organization
* Good, because it enables reproducible builds for all application types
* Good, because it integrates consistently with our CI/CD practices
* Good, because it delivers platform-appropriate installation experiences for end users
* Good, because it leverages package managers for smoother user experience
* Good, because it provides consistent security across all distributed artifacts
* Bad, because it requires maintaining platform-specific build configurations
* Bad, because it involves managing multiple distribution channels per project
* Bad, because it increases complexity in CI/CD pipelines
* Bad, because it requires ongoing monitoring of platform-specific package requirements

### Confirmation

Compliance with this ADR will be confirmed through:

1. Verification of Sigstore signatures on all distributed artifacts
2. Successful package manager integration testing for each platform
3. CI/CD pipeline validation of signing and distribution processes
4. End-user installation testing across target platforms
5. Artifact verification in security scanning (per [ADR-0005](adr-0005-security-vulnerability-scanning-tools.md))
6. Supply chain verification (per [ADR-0006](adr-0006-supply-chain-security-and-license-compliance.md))

## Pros and Cons of the Options

### Sigstore + Platform-Specific Package Tools

This approach uses Sigstore for code signing, complemented by platform-specific packaging tools.

* Good, because Sigstore is free and open source
* Good, because it provides secure, verifiable binaries
* Good, because it integrates well with CI/CD pipelines
* Good, because it enables platform-native installation experiences
* Good, because it supports package manager integration
* Bad, because it requires complex CI/CD setup with multiple platform-specific build steps
* Bad, because it involves platform-specific implementation challenges
* Bad, because update mechanisms have platform-specific constraints

### GitHub Releases + Platform Package Managers

Using GitHub Releases for binary distribution with platform package managers for installation.

* Good, because it leverages existing GitHub infrastructure
* Good, because it provides version tracking and release notes
* Good, because it has good integration with package managers
* Good, because it's familiar to developers
* Good, because it has minimal setup requirements
* Bad, because it has limited code signing options
* Bad, because it requires manual package manager submissions
* Bad, because it has limited automation capabilities

### Custom Distribution Server

Setting up a dedicated server for binary distribution and updates.

* Good, because it provides complete control over distribution
* Good, because it enables custom update mechanisms
* Good, because it allows detailed analytics
* Good, because it can integrate with existing systems
* Bad, because it requires server maintenance
* Bad, because it has higher operational costs
* Bad, because it involves complex implementation
* Bad, because it requires additional security measures

## Implementation Details

### Code Signing (Sigstore)

* Keyless signing with OIDC identity
* Transparency log for verification
* CI/CD integration for automated signing
* Platform-specific verification

### Windows Distribution

* Standalone executable with optional MSI
* WiX Toolset for MSI creation (if needed)
* Path integration via installer
* Sigstore signing for security

### macOS Distribution

* Homebrew formula as primary distribution method
* Standalone binary with installation script as alternative
* Notarisation workflow for security
* Path integration via package manager

### Linux Distribution

* cargo-deb for DEB package creation
* cargo-generate-rpm for RPM package creation
* Repository setup for package manager integration
* Dependency management for CLI tools

### CI/CD Integration

* GitHub Actions workflow for cross-platform builds
* Automated signing process
* Release automation
* Package generation and distribution

## Risks and Mitigations

### Risks

* Complex CI/CD Setup: Multiple platform-specific build steps
* Package Manager Requirements: Different requirements per platform
* Signing Process Failures: Potential for build pipeline issues
* Update Mechanism Complexity: Platform-specific update approaches

### Mitigations

* Comprehensive CI/CD Documentation: Clear setup instructions
* Platform Test Matrix: Regular testing across all target platforms
* Signing Fallback Process: Manual intervention procedures
* Simplified Update Checks: Built-in version checking with download links

## Related Decisions

* [**ADR-0001**: Primary Programming Language](adr-0001-primary-programming-language.md)
* [**ADR-0004**: Release Management Standards](adr-0004-release-management.md)
* [**ADR-0005**: Security Vulnerability Scanning Standards](adr-0005-security-vulnerability-scanning-tools.md)
* [**ADR-0006**: Supply Chain Security and License Compliance Standards](adr-0006-supply-chain-security-and-license-compliance.md)
* [**ADR-0007**: Continuous Integration and Deployment Standards](adr-0007-continuous-integration-and-deployment.md)
* [**ADR-0009**: Workspace Management Standards](adr-0009-workspace-management.md)
