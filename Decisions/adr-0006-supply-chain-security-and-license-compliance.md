# **ADR-0006** Supply Chain Security and License Compliance Standards

**Author**: @pfouilloux

![Accepted](https://img.shields.io/badge/status-accepted-success) ![Date](https://img.shields.io/badge/Date-06_Mar_2025-lightblue)

## Context and Problem Statement

All organization projects rely on third-party dependencies, introducing potential security risks and legal obligations. To maintain a consistent approach to these challenges, we need organization-wide standards for supply chain security and license compliance.

This standard addresses:

1. Dependency integrity and security verification across all technology stacks
2. License tracking and compatibility management for all projects
3. Automated compliance checking integrated into standard workflows
4. SBOM (Software Bill of Materials) generation for all released software

## Decision Drivers

* Consistent security posture across all projects
* Minimized maintenance burden for small team and community contributors
* Compatibility with Rust ecosystem tooling (per [ADR-0001](adr-0001-primary-programming-language.md))
* Support for diverse project types (CLI, web, libraries)
* Transparent license documentation for downstream users
* Efficient vulnerability response processes
* Compliance with industry standards (SLSA, OpenChain)

## Considered Options

* Manual dependency review and license tracking
* Dependency lock files with minimal automation
* Automated FOSS tools integration (REUSE, ORT, FOSSology, Renovate)
* Fully automated supply chain security and license compliance system
* Third-party compliance management service

## Decision Outcome

Chosen option: **Automated FOSS tools integration** standardized across all projects through:

* **REUSE** for consistent license information
* **OSS Review Toolkit (ORT)** for dependency scanning
* **Renovate** for automated dependency updates
* **FOSSology** for license analysis when needed

This approach ensures security and compliance while remaining feasible for small-team maintenance and community contributions.

### Consequences

* Good, because it fully automates checks for known vulnerabilities and license issues
* Good, because it minimizes manual intervention, making it feasible for a solo project
* Good, because it integrates with our existing CI/CD pipeline
* Good, because it provides clear documentation of dependencies and licenses
* Good, because it automates dependency updates via Renovate
* Bad, because it requires initial setup of automation tools
* Bad, because it may occasionally require intervention for complex cases

## Pros and Cons of the Options

### Manual dependency review and license tracking

* Good, because it provides full control over dependency selection
* Good, because it ensures thorough review of each dependency
* Good, because it avoids false positives from automated tools
* Bad, because it is time-consuming and not scalable
* Bad, because it is prone to human error
* Bad, because it may lead to inconsistent reviews
* Bad, because it lacks continuous monitoring

### Dependency lock files with minimal automation

* Good, because it ensures reproducible builds
* Good, because it prevents unexpected dependency changes
* Good, because it has minimal workflow impact
* Bad, because it lacks proactive security monitoring
* Bad, because it provides limited license compliance checking
* Bad, because it may lead to outdated dependencies

### Automated FOSS tools integration (REUSE, ORT, FOSSology, Renovate)

* Good, because it maximizes automation with minimal human intervention
* Good, because it scales with project growth
* Good, because it provides continuous monitoring
* Good, because it integrates with existing workflows
* Good, because it uses established FOSS tools aligned with our values
* Good, because it supports OpenChain compliance efforts
* Good, because it automates dependency updates with Renovate
* Bad, because it may produce false positives requiring occasional intervention
* Bad, because it requires initial tool setup and configuration
* Bad, because automated updates may occasionally break compatibility

### Fully automated supply chain security and license compliance system

* Good, because it minimizes human intervention
* Good, because it provides consistent enforcement
* Good, because it enables rapid response to vulnerabilities
* Bad, because it may block legitimate dependencies
* Bad, because it requires significant setup and maintenance
* Bad, because it may disrupt development workflow
* Bad, because it lacks nuanced decision-making

### Third-party compliance management service

* Good, because it leverages specialized expertise
* Good, because it reduces internal maintenance burden
* Good, because it often includes comprehensive reporting
* Bad, because it introduces external dependencies
* Bad, because it may have significant costs
* Bad, because it may not integrate well with our specific stack
* Bad, because it may require sharing sensitive code information

## More Information

### Implementation Details

#### Organization-wide Security Standards

1. **Dependency Verification by Project Type**
   * **Rust Projects**: `Cargo.lock` with checksums and version pinning
   * **Web Projects**: `package-lock.json` or `yarn.lock` with integrity hashes
   * **Build Systems**: Containerized builds with tagged base images

2. **Continuous Monitoring Strategy**
   * Global [Renovate](https://github.com/renovatebot/renovate) configuration for all repositories
   * Ecosystem-specific advisory monitoring:
     * RustSec for Rust crates
     * GitHub Advisories for JavaScript packages
   * Automated dependency updates with customized grouping and schedules
   * Auto-merge policies for non-breaking changes

3. **Build Reproducibility Requirements**
   * Deterministic builds for all released artifacts
   * Containerized CI environments
   * Documented minimum build requirements

#### License Compliance Requirements

1. **Required for All Projects**
   * SPDX headers in all source files
   * `LICENSES/` directory with all license texts
   * `.reuse/dep5` file for project metadata
   * License compatibility validation with allowed license list
   * SBOM generation at release time

2. **Standard Tooling**
   * [REUSE](https://reuse.software/) for license documentation

   ```bash
   # Validation command for all projects
   reuse lint
   ```

   * [OSS Review Toolkit](https://github.com/oss-review-toolkit/ort) for scanning

   ```bash
   # Standard analyzer command
   ort analyze -i . -o ort-results
   ```

3. **Organization License Policy**
   * Maintained in `.ort.yml` template
   * Apache-2.0 preferred for code
   * CC-BY-4.0 preferred for documentation
   * List of compatible licenses for dependencies

4. **Documentation Standards**
   * Generated `NOTICE` files
   * JSON SBOM in CycloneDX format
   * Attribution in UI for applications

#### CI/CD Integration

```yaml
# Organization standard: .github/workflows/supply-chain.yml
name: Supply Chain Security & License Compliance

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '0 0 * * 0'  # Weekly on Sundays

jobs:
  dependency-review:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      
      - name: Dependency Review
        uses: actions/dependency-review-action@v2
        with:
          fail-on-severity: high
  
  reuse-compliance:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      
      - name: REUSE Compliance Check
        uses: fsfe/reuse-action@v1
  
  ort-analysis:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      
      - name: Run ORT
        uses: oss-review-toolkit/ort-ci-github-action@v1
        with:
          run-modes: "ANALYSER, SCANNER, EVALUATOR, REPORTER"
          allow-dynamic-versions: "true"
          output-directory: "ort-results"
      
      - name: Upload ORT Results
        uses: actions/upload-artifact@v3
        with:
          name: ort-results
          path: ort-results

  renovate:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v3
        
      - name: Self-hosted Renovate
        uses: renovatebot/github-action@v39.0.5
        with:
          configurationFile: renovate.json
          token: ${{ secrets.RENOVATE_TOKEN }}
```

#### Approved License List

* GPL (any version)
* AGPL (any version)
* LGPL (any version)
* MIT
* Apache 2.0
* BSD (2-clause and 3-clause)
* ISC
* Zlib

#### Licenses Requiring Review

* MPL (any version)
* EPL (any version)
* Other OSI-approved licenses not listed above

#### Prohibited Licenses

* SSPL
* Proprietary licenses
* Non-OSI approved licenses

#### OpenChain Compliance

We will work toward [OpenChain](https://www.openchainproject.org/) compliance as a long-term goal, which includes:

1. Establishing a FOSS policy
2. Competence in FOSS license compliance
3. Awareness of FOSS license compliance requirements
4. Delivering FOSS license compliance artifacts
5. Understanding FOSS community engagement
6. Adhering to the OpenChain Specification

#### Automated Dependency Management with Renovate

```json
// renovate.json
{
  "extends": [
    "config:base"
  ],
  "packageRules": [
    {
      "matchUpdateTypes": ["minor", "patch"],
      "matchCurrentVersion": "!/^0/",
      "automerge": true
    },
    {
      "matchManagers": ["cargo"],
      "matchDepTypes": ["dev-dependencies"],
      "automerge": true
    },
    {
      "matchManagers": ["cargo"],
      "matchPackagePatterns": ["clippy", "rustfmt"],
      "groupName": "rust-linters",
      "automerge": true
    },
    {
      "matchManagers": ["cargo"],
      "matchPackagePatterns": ["clap"],
      "groupName": "cli-packages"
    },
    {
      "matchManagers": ["cargo"],
      "matchPackagePatterns": ["serde"],
      "groupName": "serialization-packages"
    }
  ],
  "vulnerabilityAlerts": {
    "enabled": true,
    "labels": ["security"],
    "assignees": ["@project-owner"]
  },
  "lockFileMaintenance": { "enabled": true, "automerge": true },
  "prConcurrentLimit": 5,
  "prHourlyLimit": 2,
  "schedule": ["every weekend"]
}
```

#### Automated Review Process

1. Automated tools flag dependencies with:  
   * Security vulnerabilities (high/critical auto-rejected)
   * Non-approved licenses (prohibited licenses auto-rejected)
   * Missing license information

2. Renovate creates PRs for updates with appropriate labels

3. CI pipeline runs compliance checks on all PRs

4. Exceptions documented automatically in dependency exception list

5. Scheduled compliance reports generated weekly

### Related Decisions

* [**ADR-0001** Primary Programming Language](adr-0001-primary-programming-language.md)
* [**ADR-0004** Release Management](adr-0004-release-management.md)
* [**ADR-0005** Security Vulnerability Scanning Tools](adr-0005-security-vulnerability-scanning-tools.md)

### External References

* [REUSE Specification](https://reuse.software/spec/)
* [OSS Review Toolkit](https://github.com/oss-review-toolkit/ort)
* [FOSSology](https://www.fossology.org/)
* [OpenChain Specification](https://www.openchainproject.org/specification)
* [Renovate](https://github.com/renovatebot/renovate)
* [SPDX License List](https://spdx.org/licenses/)
