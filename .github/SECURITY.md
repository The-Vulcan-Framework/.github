# Security Policy for The Vulcan Framework

<p>
  <a href="https://github.com/The-Vulcan-Framework/.github/blob/master/.github/SECURITY.md">
    <img
      src="https://img.shields.io/badge/Security%20Policy-Active-2EA043?style=flat&amp;logo=github&amp;labelColor=30363d"
      alt="Security Policy Active"
    />
  </a>
  <a href="#responsible-disclosure">
    <img
      src="https://img.shields.io/badge/Disclosure-Coordinated-FF5722?style=flat&amp;labelColor=30363d"
      alt="Coordinated vulnerability disclosure"
    />
  </a>
  <a href="#response-and-remediation">
    <img
      src="https://img.shields.io/badge/Response%20Target-48%20hours-FF5722?style=flat&amp;labelColor=30363d"
      alt="Initial response target of 48 hours"
    />
  </a>
</p>

The security of our users, contributors, applications, and
infrastructure is a fundamental priority of **The Vulcan Framework**.

This document defines our security principles, vulnerability
reporting procedures, assessment process, remediation practices,
and coordinated disclosure guidelines.

We encourage responsible reporting of security vulnerabilities
and appreciate the efforts of individuals and organizations
that help improve the security of the Vulcan ecosystem.

---

## Table of Contents

- [Scope](#scope)
- [Security Principles](#security-principles)
- [Supported Versions](#supported-versions)
- [Reporting a Vulnerability](#reporting-a-vulnerability)
- [Vulnerability Report Template](#vulnerability-report-template)
- [Security Responsibilities](#security-responsibilities)
- [Severity Classification](#severity-classification)
- [Response and Remediation](#response-and-remediation)
- [Responsible Disclosure](#responsible-disclosure)
- [Security Advisories](#security-advisories)
- [Dependency Security](#dependency-security)
- [Memory Safety and Unsafe Rust](#memory-safety-and-unsafe-rust)
- [Supply Chain Security](#supply-chain-security)
- [Commercial and Private Repositories](#commercial-and-private-repositories)
- [Security Recommendations](#security-recommendations)
- [Acknowledgments](#acknowledgments)
- [Contact](#contact)

---

## Scope

This security policy applies to all official repositories,
products, and services maintained by The Vulcan Framework,
including:

- Standard and foundational components.
- Runtime components and execution environments.
- Dependency injection and service management.
- Configuration and resource management.
- Adapters and external integrations.
- Capabilities and reusable libraries.
- Applications and development tools.
- Official Rust crates and distributed packages.
- Templates and shared configuration.
- Documentation and official websites.
- Continuous integration and deployment infrastructure.
- Organizational and supporting repositories.

This policy applies to all framework editions:

- **Vulcan Standard**
- **Vulcan Professional**
- **Vulcan Enterprise**

Individual repositories may define additional security requirements
specific to their functionality or distribution model.

## Security Principles

The Vulcan Framework follows a security-by-design approach throughout
the software development lifecycle.

Our security principles include:

- **Memory Safety** – Prioritize safe Rust and minimize unsafe operations.
- **Type Safety** – Use strong typing and compile-time validation
  to prevent invalid states.
- **Secure Defaults** – Provide secure default configurations
  wherever practical.
- **Least Privilege** – Grant only the permissions necessary
  to perform an authorized operation.
- **Defense in Depth** – Apply multiple independent layers
  of protection where appropriate.
- **Explicit Behavior** – Make security-sensitive behavior,
  configuration, and dependencies clear and predictable.
- **Minimal Dependencies** – Reduce unnecessary external dependencies
  and associated supply chain risks.
- **Input Validation** – Validate untrusted data at appropriate
  application and infrastructure boundaries.
- **Dependency Integrity** – Monitor and review third-party
  dependencies and distribution channels.
- **Continuous Improvement** – Regularly evaluate security practices,
  tooling, and architectural decisions.

Security requirements are considered during architecture design,
implementation, testing, code review, release management,
and maintenance.

## Supported Versions

The Vulcan Framework follows a defined support lifecycle
for its components and framework editions.

Security updates are provided according to the support status
of the affected release and any applicable support agreements.

| Release Status | Security Support |
| --- | --- |
| Experimental | Best effort |
| Alpha | Best effort |
| Beta | Best effort |
| Release Candidate | Prioritized before stable release |
| Stable — Supported | Supported |
| Maintenance | According to the maintenance policy |
| Long-Term Support (LTS) | According to the applicable LTS agreement |
| End of Life (EOL) | Generally unsupported |

Users are strongly encouraged to use supported releases
and apply security updates promptly.

For detailed version information, maintenance timelines,
and end-of-support dates, see the
[Supported Versions Policy](./SUPPORTED_VERSIONS.md).

## Reporting a Vulnerability

> [!IMPORTANT]
> Security vulnerabilities must be reported privately.
> Do not publish sensitive vulnerability information through
> public issues, pull requests, discussions, or social media.

If you discover a suspected security vulnerability affecting
The Vulcan Framework, please contact us through one of the
following reporting channels.

### Email

**Email:** [danijel.galic@outlook.com](mailto:danijel.galic@outlook.com)

Recommended email subject:

```text
[SECURITY] [Repository Name] Brief vulnerability description
```

### GitHub Private Vulnerability Reporting

Where available, vulnerabilities may also be reported through
GitHub's private vulnerability reporting feature.

1. Open the affected repository.
2. Navigate to the **Security** tab.
3. Select **Report a vulnerability**.
4. Complete and submit the private vulnerability report.

If private vulnerability reporting is unavailable,
use the email address provided above.

### Reporting Guidelines

Please include as much relevant information as reasonably possible:

- A clear and descriptive title.
- The affected repository or component.
- The affected framework edition and version.
- A description of the suspected vulnerability.
- The affected operating system and target architecture.
- Relevant Rust and Cargo versions.
- The conditions under which the issue occurs.
- A safe, minimal reproduction where available.
- The potential security impact.
- Relevant sanitized logs and diagnostic information.
- Suggested mitigations, if known.

Avoid including sensitive information such as:

- Passwords and authentication credentials.
- Access tokens and private keys.
- Personal or customer information.
- Confidential source code.
- Production database contents.
- Restricted infrastructure information.

If sensitive information is necessary to investigate the report,
contact the Security Team to arrange an appropriate secure
communication channel.

## Vulnerability Report Template

The following template may be used when submitting
a vulnerability report.

```markdown
## Summary

Provide a concise description of the suspected vulnerability.

## Affected Component

- Repository:
- Crate or Component:
- Vulcan Edition:
- Affected Version:
- Last Known Unaffected Version:

## Environment

- Operating System:
- Target Architecture:
- Rust Version:
- Cargo Version:
- Enabled Features:
- Compilation Profile:

## Description

Describe the affected functionality and the conditions
under which the issue occurs.

## Reproduction

Provide a safe and minimal reproduction using an isolated,
authorized environment.

## Expected Behavior

## Actual Behavior

## Security Impact

Describe the potential impact on confidentiality,
integrity, availability, or system reliability.

## Suggested Mitigation

## Additional Information

Include sanitized diagnostic information where relevant.

## Disclosure Preferences

- Preferred Contact Method:
- Public Attribution Requested:
- Preferred Attribution Name:
```

## Security Responsibilities

Security is a shared responsibility across all development,
maintenance, and infrastructure teams.

### Security Team

The Security Team coordinates:

- Vulnerability assessment and classification.
- Security-related investigations.
- Dependency security reviews.
- Security advisory preparation.
- Remediation planning.
- Coordinated vulnerability disclosure.
- Security policy maintenance.

### Maintainers

Repository Maintainers are responsible for:

- Investigating vulnerabilities affecting their components.
- Implementing and reviewing security fixes.
- Maintaining appropriate security tests.
- Coordinating compatibility and regression testing.
- Reviewing security-sensitive changes.
- Identifying affected releases and dependencies.

### Quality Assurance Team

The Quality Assurance Team assists with:

- Reproducing confirmed issues in controlled environments.
- Validating security fixes.
- Maintaining regression tests.
- Verifying affected platforms and configurations.
- Evaluating release candidates.

### Infrastructure & Operations

Infrastructure & Operations coordinates:

- Continuous integration security.
- Build and deployment security.
- Release infrastructure.
- Credential and secret management.
- Distribution and artifact integrity.

### Release Managers

Release Managers coordinate:

- Security release preparation.
- Version updates.
- Release validation.
- Changelog preparation.
- Authorized publication and distribution.

### Project Lead

The Project Lead oversees significant security decisions,
coordinates cross-repository responses, and resolves escalated
security matters.

## Severity Classification

Reported vulnerabilities are evaluated according to their
potential impact, likelihood of exploitation, affected components,
and exposure within supported environments.

Where appropriate, the Common Vulnerability Scoring System
(CVSS) may be used to assist with severity assessment.

| Severity | CVSS Score | Priority |
| --- | --- | --- |
| Critical | 9.0–10.0 | Immediate |
| High | 7.0–8.9 | High |
| Medium | 4.0–6.9 | Standard |
| Low | 0.1–3.9 | Planned |
| None | 0.0 | Informational |

Final prioritization may also consider:

- Availability of practical mitigations.
- Exposure of affected functionality.
- Impact on supported releases.
- Impact on downstream applications.
- Default configuration and feature requirements.
- Availability of evidence of active exploitation.
- Potential impact across multiple repositories.

## Response and Remediation

We aim to acknowledge security reports within **48 hours**
of receiving them.

The initial acknowledgment confirms receipt of the report.
It does not guarantee that an investigation or remediation
will be completed within that period.

### 1. Acknowledgment

The Security Team acknowledges receipt of the report
and requests additional information where necessary.

### 2. Investigation

The responsible teams investigate the reported behavior
and determine:

- Whether the vulnerability is valid.
- Which components and versions are affected.
- Which platforms and configurations are affected.
- Whether related components require investigation.
- The potential impact and severity.

### 3. Assessment

The vulnerability is classified and prioritized according
to its severity, exposure, and impact.

Temporary mitigations may be identified when an immediate
permanent fix is unavailable.

### 4. Remediation

The responsible development and maintenance teams prepare
a security fix.

Security fixes should:

- Address the underlying cause.
- Preserve existing compatibility where practical.
- Include appropriate regression tests.
- Minimize unrelated changes.
- Receive appropriate technical and security review.

### 5. Validation

The proposed fix is evaluated through the applicable testing,
review, and continuous integration procedures.

Validation may include:

- Unit tests.
- Integration tests.
- Regression tests.
- Platform compatibility tests.
- Dependency validation.
- Security reviews.

### 6. Release

Validated security fixes are distributed through authorized
release channels.

Critical security updates may be released independently
of the normal release schedule.

### 7. Disclosure

The Security Team coordinates disclosure with the reporter,
affected maintainers, and relevant third parties.

An appropriate security advisory may be published following
remediation or when disclosure is necessary to protect users.

### Response Priorities

| Severity | Response Priority |
| --- | --- |
| Critical | Immediate investigation and expedited remediation |
| High | Prioritized investigation and security release |
| Medium | Scheduled remediation based on risk |
| Low | Planned remediation during regular maintenance |

Resolution times depend on the complexity, severity,
and scope of the vulnerability.

Additional response commitments may be defined in applicable
commercial support agreements.

## Responsible Disclosure

The Vulcan Framework follows coordinated vulnerability
disclosure practices.

We ask security researchers and reporters to:

- Report suspected vulnerabilities privately.
- Allow reasonable time for investigation and remediation.
- Coordinate public disclosure with the Security Team.
- Protect sensitive information throughout the reporting process.
- Avoid accessing or modifying information belonging to others.
- Conduct testing only in environments where permission
  has been explicitly granted.
- Avoid disrupting services or compromising production systems.
- Stop testing if continued activity could cause harm.

Public disclosure should be coordinated to minimize risk
to users and downstream applications.

This policy does not independently authorize access to systems,
source code modifications, or testing beyond the permissions
granted by applicable agreements and law.

## Security Advisories

Confirmed vulnerabilities may be communicated through
official security advisories.

Depending on the affected component and distribution model,
advisories may be published through:

- GitHub Security Advisories.
- RustSec Advisory Database.
- Common Vulnerabilities and Exposures (CVE).
- Official release notes.
- Repository changelogs.
- Official Vulcan communication channels.
- Authorized customer notifications.

Security advisories should include, where appropriate:

- Vulnerability identifier.
- Affected components.
- Affected versions.
- Severity classification.
- Security impact.
- Fixed versions.
- Available mitigations.
- Upgrade recommendations.
- Reporter acknowledgment.

Public advisories must avoid unnecessarily exposing confidential
information or increasing risk to affected users.

## Dependency Security

The Vulcan Framework follows a minimal dependency philosophy.

Third-party dependencies are evaluated according to:

- Security history.
- Maintenance activity.
- Technical necessity.
- Transitive dependencies.
- License compatibility.
- Platform compatibility.
- Minimum Supported Rust Version (MSRV).
- Enabled features.
- Supply chain risk.

### Security Tools

The following tools support dependency security and validation:

| Tool | Purpose |
| --- | --- |
| Cargo Audit | Identification of known dependency vulnerabilities |
| Cargo Deny | Dependency policies, advisories, licenses, and sources |
| Dependabot | Dependency monitoring and update proposals |
| Clippy | Static analysis and detection of common implementation issues |
| RustSec | Rust ecosystem security advisories |

### Dependency Auditing

Developers and maintainers should regularly execute the
applicable dependency security checks.

```sh
cargo audit
cargo deny check
```

Dependency audit results must be evaluated in the context
of the affected component, configuration, and deployment environment.

Security advisory exceptions must be justified, documented,
reviewed, and periodically reassessed.

## Memory Safety and Unsafe Rust

Rust's ownership model, borrowing rules, and type system
provide important memory safety guarantees.

These guarantees do not eliminate all security risks.

The Vulcan Framework prioritizes safe Rust and restricts
the introduction of unsafe operations.

### Unsafe Code Requirements

The introduction of `unsafe` code requires:

- A documented technical justification.
- An evaluation of safe alternatives.
- Clearly defined safety invariants.
- Minimal unsafe code scope.
- Appropriate `SAFETY` comments.
- Relevant tests and validation.
- Technical and security review.

Where appropriate, additional validation may include:

- Miri.
- Sanitizers.
- Fuzz testing.
- Property-based testing.
- Concurrency testing.

Unsafe implementations introduced for performance reasons
must be supported by reproducible measurements.

Special attention must be given to:

- Foreign Function Interfaces (FFI).
- Manual memory management.
- Raw pointer operations.
- Shared mutable state.
- Concurrency and synchronization.
- External system boundaries.

## Supply Chain Security

The Vulcan Framework seeks to maintain the integrity of its
source code, dependencies, build systems, and release artifacts.

Security practices include:

- Reviewing external dependencies.
- Restricting repository and publication permissions.
- Protecting release branches and tags.
- Applying least-privilege permissions to automated workflows.
- Reviewing third-party GitHub Actions.
- Protecting credentials and publication tokens.
- Verifying artifact integrity.
- Maintaining traceable release processes.
- Preventing unauthorized package publication.

Build and release infrastructure must respect the distribution
requirements of each framework edition.

## Commercial and Private Repositories

Vulcan Professional and Vulcan Enterprise may include restricted
components, private repositories, and commercial distribution channels.

Security reports involving restricted components must respect
applicable confidentiality and licensing obligations.

The following information must not be disclosed publicly
without authorization:

- Restricted source code.
- Private repository contents.
- Commercial package contents.
- Customer-specific configurations.
- Internal infrastructure information.
- Confidential vulnerability reports.
- Unreleased security fixes.

Security notifications may be distributed directly to affected
customers through authorized communication channels.

Additional security and support obligations may be defined
in individual commercial agreements.

## Security Recommendations

Users of The Vulcan Framework are encouraged to:

- Use supported framework versions.
- Apply security updates promptly.
- Keep the Rust toolchain and dependencies updated
  within supported compatibility requirements.
- Regularly review dependency security advisories.
- Enable only required Cargo features.
- Validate untrusted input.
- Apply the principle of least privilege.
- Protect application credentials and secrets.
- Avoid exposing internal errors and sensitive diagnostic data.
- Review production configuration before deployment.
- Monitor applications and infrastructure for unexpected behavior.
- Maintain appropriate backup and recovery procedures.

For additional information, refer to the
[official Vulcan documentation](https://the-vulcan-framework.github.io/).

## Acknowledgments

We appreciate the efforts of security researchers, developers,
contributors, and users who responsibly report security issues.

Where appropriate and with the reporter's consent, individuals
who report confirmed vulnerabilities may receive public
acknowledgment in security advisories or release notes.

Reporting a vulnerability does not automatically establish
eligibility for financial compensation or rewards.

## Related Policies

- [Code of Conduct](./CODE_OF_CONDUCT.md)
- [Contributing Guidelines](./CONTRIBUTING.md)
- [Governance Model](./GOVERNANCE.md)
- [Support Guidelines](./SUPPORT.md)
- [Supported Versions](./SUPPORTED_VERSIONS.md)

## External Resources

- [Rust Security Policy](https://www.rust-lang.org/policies/security)
- [RustSec Advisory Database](https://rustsec.org/)
- [Cargo Audit](https://github.com/rustsec/rustsec/tree/main/cargo-audit)
- [Cargo Deny](https://embarkstudios.github.io/cargo-deny/)
- [GitHub Security Advisories](https://github.com/advisories)
- [Common Vulnerabilities and Exposures](https://www.cve.org/)
- [Common Vulnerability Scoring System](https://www.first.org/cvss/)

## Contact

For security-related questions, vulnerability reports,
or coordinated disclosure requests, please contact
The Vulcan Framework privately.

**Email:** [danijel.galic@outlook.com](mailto:danijel.galic@outlook.com)

We appreciate your assistance in keeping The Vulcan Framework
and its ecosystem secure.