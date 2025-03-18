# **ADR-0011** Documentation Style and Linting Standards

**Author**: @pfouilloux

![Accepted](https://img.shields.io/badge/status-accepted-success) ![Date](https://img.shields.io/badge/Date-13_Mar_2025-lightblue)

## Context and Problem Statement

All organization projects require consistent documentation standards to ensure clarity, inclusiveness, and maintainability across our diverse project types.

Based on our primary technology decisions (per [ADR-0001](adr-0001-primary-programming-language.md)), we need organization-wide documentation standards that apply to:

* API documentation for Rust libraries
* Command-line interface documentation
* Web application user documentation
* Internal technical documentation
* README files and contribution guides

These standards should be accessible to non-native English speakers, support efficient translation workflows, and integrate with our CI/CD practices (per [ADR-0007](adr-0007-continuous-integration-and-deployment.md)).

## Decision Drivers

* Cross-project consistency for documentation
* Inclusive language standards
* Translation-friendly structure
* Integration with CI/CD standards (per [ADR-0007](adr-0007-continuous-integration-and-deployment.md))
* Project-specific documentation requirements (CLI, library, web)
* IDE integration and developer experience
* Contribution guidance for community contributors
* Readability metrics and accessibility
* Minimal maintenance overhead for small teams

## Considered Options

* RedHat Style Guide + Vale CLI
* Google Developer Documentation Style Guide
* Microsoft Style Guide
* Grammarly
* textlint

## Decision Outcome

The following documentation standards are established for all organization projects:

### Style Guide Standards

* **Primary Style Guide**: [RedHat Documentation Style Guide](https://redhat-documentation.github.io/supplementary-style-guide/)
  * Focus on clear, concise technical communication
  * Translation-optimized guidelines
  * Command reference standardization
  * Inclusive language requirements

### Documentation Linting Standards

* **Primary Linting Tool**: [Vale CLI](https://vale.sh/)
  * Standardized `.vale.ini` configuration in all repositories
  * Custom rule extensions for organization-specific terminology
  * Integration with CI/CD workflows
  * IDE plugin support

This combination provides clear, translation-optimized guidelines with flexible, automated enforcement for organization-wide documentation consistency.

### Consequences

* Good, because standardized documentation styles improve cross-project consistency
* Good, because the RedHat Style Guide is translation-optimized
* Good, because Vale CLI integrates with existing CI/CD workflows
* Good, because these tools focus specifically on technical documentation
* Good, because automated linting reduces manual review burden
* Good, because consistent documentation improves contributor and user experience
* Good, because organization-specific terminology can be enforced
* Good, because IDE integration improves developer workflow
* Bad, because it adds a learning curve for new contributors
* Bad, because it requires maintaining Vale configurations across projects

### Confirmation

Compliance with this ADR will be confirmed through:

1. Presence of standardized `.vale.ini` configuration in all repositories
2. Successful Vale linting checks in CI/CD pipelines
3. Documentation adherence to RedHat guidelines in project reviews
4. Improved translation efficiency metrics
5. Contributor feedback on documentation processes

## Pros and Cons of the Options

### RedHat Style Guide + Vale CLI

This approach combines the RedHat Documentation Style Guide with Vale CLI for automated enforcement.

* Good, because the RedHat Style Guide provides clear, concise guidelines
* Good, because it has a translation-optimized approach
* Good, because it focuses on technical documentation
* Good, because it is actively maintained
* Good, because it has wide industry adoption
* Good, because Vale CLI offers flexible rule configuration
* Good, because it supports multiple styles
* Good, because it has good CI/CD integration
* Good, because it is actively developed
* Good, because it has a strong community
* Bad, because it has a learning curve for contributors
* Bad, because it may produce false positives in linting
* Bad, because it adds translation complexity
* Bad, because it creates maintenance overhead

### Google Developer Documentation Style Guide

A comprehensive style guide for technical documentation developed by Google.

* Good, because it has comprehensive coverage
* Good, because it is well-maintained
* Good, because it is an industry standard
* Good, because it provides clear examples
* Good, because it is suitable for technical content
* Bad, because it is complex for new contributors
* Bad, because it has less translation focus
* Bad, because some rules are too strict
* Bad, because it has Google-specific conventions
* Bad, because it has limited Vale integration

### Microsoft Style Guide

A style guide focused on clarity and accessibility for technical content.

* Good, because it has an accessibility focus
* Good, because it is translation friendly
* Good, because it receives regular updates
* Good, because it has a clear structure
* Good, because it provides good examples
* Bad, because it contains Microsoft-specific terms
* Bad, because it has complex voice rules
* Bad, because it has some dated conventions
* Bad, because it has limited Vale rules
* Bad, because it overlaps with other tools

### Grammarly

A commercial writing assistant with AI-powered suggestions.

* Good, because it is easy to use
* Good, because it provides real-time feedback
* Good, because it has good UI/UX
* Good, because it offers AI-powered suggestions
* Good, because it supports multiple style options
* Bad, because it is closed source
* Bad, because it has a subscription cost
* Bad, because it raises privacy concerns
* Bad, because it has limited CI/CD integration
* Bad, because it lacks custom rules

### textlint

An open-source linting tool for text and markdown.

* Good, because it is extensible
* Good, because it has a good plugin ecosystem
* Good, because it is open source
* Good, because it supports multiple languages
* Good, because it allows custom rule support
* Bad, because it has a complex setup
* Bad, because it is less maintained
* Bad, because it has limited IDE support
* Bad, because it has performance issues
* Bad, because it is redundant with Vale

## More Information

### Implementation Details

#### Style Guide Implementation

* Adopt RedHat style guide rules
* Create custom style extensions
* Document exceptions and overrides
* Provide quick reference guides

#### Standard Vale Configuration

```yaml
StylesPath: styles
MinAlertLevel: suggestion
Vocab: wrapp

Packages:
  RedHat: https://github.com/redhat-documentation/vale-at-red-hat
  alex: https://github.com/errata-ai/alex
  write-good: https://github.com/errata-ai/write-good
  Readability: https://github.com/errata-ai/readability
  CLI: https://github.com/errata-ai/Microsoft

Formats:
BasedOnStyles:
  - RedHat
  - alex
  - write-good
  - Readability
  - CLI

# Customize alert levels
RedHat.Passive: warning
write-good.Weasel: suggestion
Readability.FleschKincaid: warning
alex.Ablist: error
CLI.Clarity: warning
```

#### Standard CI/CD Integration

```yaml
documentation:
  stage: lint
  script:
    - vale sync
    - vale docs/**/*.md README.md CONTRIBUTING.md
  rules:
    - changes:
      - docs/**/*
      - README.md
      - CONTRIBUTING.md
      - .vale.ini
```

#### Translation Workflow

* Structured content guidelines
* Term glossary maintenance
* Translation memory setup
* Review process definition

### Style Priorities

1. **CLI Documentation Clarity**

   * Short, actionable sentences
   * Active voice for command descriptions
   * Simple words for technical concepts
   * Consistent command syntax formatting
   * Clear structure for command references
   * Standardized option documentation

2. **CLI Reference Standardization**

   * Consistent command syntax formatting
   * Standardized option documentation
   * Clear parameter descriptions
   * Consistent usage examples
   * Man page compatibility
   * Structured help text

3. **Translation Optimization**

   * Avoid idioms in command descriptions
   * Use standard punctuation in help text
   * Maintain CLI terminology glossaries
   * Consistent formatting for all commands
   * Clear references for command relationships

4. **Inclusive Language**

   * Gender-neutral terms in documentation
   * Cultural sensitivity in examples
   * Accessibility awareness in error messages
   * Bias-free command examples
   * Respectful terminology in user interactions

### Contributor Guidelines

1. **CLI Documentation Quick Start**

   * Install Vale CLI
   * Document command structure
   * Standard command reference format
   * Run local documentation checks
   * Common fixes for CLI documentation
   * Override examples for special cases

2. **Advanced Documentation**

   * CLI-specific vocabulary management
   * Command grouping best practices
   * Man page generation
   * Rule configuration for CLI docs
   * Integration with Rust doc comments
   * Performance tips for documentation tooling
   * Troubleshooting common documentation issues

### Risks and Mitigations

#### Risks

* Learning curve for CLI documentation standards
* False positives in command syntax linting
* Translation complexity for technical CLI terms
* Maintenance overhead for command reference documentation
* Keeping documentation in sync with CLI implementation

#### Mitigations

* CLI documentation templates and examples
* Comprehensive onboarding docs for contributors
* Regular rule refinement based on common patterns
* Documentation generation from code where possible
* Clear process for updating command references
* Integration with Rust documentation tools

### CLI Documentation Examples

#### Command Reference Format

```markdown
## wrapp wrap

Wrap an application in a secure container.

### Usage

```shell
wrapp wrap [OPTIONS] --app <APP_NAME>
```

### Arguments

None

### Options

* `--app <APP_NAME>`
  * Required: Yes
  * Description: Name of the application to wrap
  * Example: `--app firefox`

* `--profile <PROFILE>`
  * Required: No
  * Default: `default`
  * Description: Security profile to apply
  * Example: `--profile restricted`

### Examples

```shell
# Wrap Firefox with default profile
wrapp wrap --app firefox

# Wrap Firefox with restricted profile
wrapp wrap --app firefox --profile restricted
```

#### Error Message Style

```rust
fn main() {
    // Error message style example
    if let Err(e) = app_wrap::run() {
        eprintln!("Error: {}", e);
        eprintln!("Run 'wrapp --help' for usage information.");
        std::process::exit(1);
    }
}
```

### Related Decisions

* [ADR-0001: Primary Programming Language](adr-0001-primary-programming-language.md)
* [ADR-0002: Linting and Formatting Tools](adr-0002-linting-and-formatting-tools.md)
* [ADR-0008: Package Management and Documentation](adr-0008-package-management-and-documentation.md)
* [ADR-0010: Code Signing and Distribution](adr-0010-code-signing-and-distribution.md)
