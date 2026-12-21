# Contributing to The Vulcan Framework

Thank you for considering contributing to **The Vulcan Framework**!

We welcome feedback, ideas, bug reports, documentation improvements,
and authorized contributions that help improve the quality,
reliability, and usability of the Vulcan ecosystem.

This guide describes the principles, requirements, and procedures
for contributing effectively and responsibly.

> If you enjoy using Vulcan, there are many ways to support the project:
>
> - Star our repositories.
> - Share the project with other developers.
> - Reference Vulcan in your project's documentation.
> - Report bugs and unexpected behavior.
> - Suggest improvements and new capabilities.
> - Help other community members.
> - Introduce Vulcan at conferences, meetups, or workshops.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Questions and Discussions](#questions-and-discussions)
- [Contribution Types](#contribution-types)
- [Licensing and Contribution Rights](#licensing-and-contribution-rights)
- [Development Environment](#development-environment)
- [Development Standards](#development-standards)
- [Architectural Standards](#architectural-standards)
- [Contributing Code or Documentation](#contributing-code-or-documentation)
- [Pull Request Guidelines](#pull-request-guidelines)
- [Testing and Validation](#testing-and-validation)
- [Dependency Management](#dependency-management)
- [Reporting Bugs](#reporting-bugs)
- [Reporting Incidents](#reporting-incidents)
- [Suggesting Enhancements or Ideas](#suggesting-enhancements-or-ideas)
- [Reporting Security Vulnerabilities](#reporting-security-vulnerabilities)
- [Review and Acceptance](#review-and-acceptance)
- [Thank You](#thank-you)

## Code of Conduct

All participants are expected to follow the
[Code of Conduct](./CODE_OF_CONDUCT.md).

We are committed to maintaining a professional, respectful,
and constructive environment across all Vulcan repositories
and communication channels.

Technical disagreements are welcome when expressed respectfully
and supported by clear reasoning.

## Questions and Discussions

Before asking a question:

1. Review the [official documentation](https://the-vulcan-framework.github.io/).
2. Read the relevant repository's README and API documentation.
3. Search existing issues and discussions.
4. Verify that your environment meets the project's requirements.
5. Prepare a minimal example demonstrating your question, if applicable.

When asking a question, include:

- A clear description of what you are trying to accomplish.
- The relevant Vulcan component and version.
- The Rust compiler and Cargo versions.
- Your operating system and target architecture.
- Relevant configuration and code examples.
- Any solutions you have already attempted.

For additional assistance, refer to our
[Support Guidelines](./SUPPORT.md).

## Contribution Types

Contributions may take several forms.

### Bug Reports

Help identify incorrect behavior, regressions, compatibility
problems, and unexpected runtime behavior.

### Feature Requests

Suggest new functionality that improves the usefulness,
consistency, or capabilities of the framework.

### Documentation

Identify missing documentation, incorrect examples, unclear
explanations, and opportunities to improve existing guides.

### Testing

Help identify missing test coverage, edge cases, integration
problems, and platform-specific behavior.

### Performance

Provide reproducible benchmarks, profiling results, and proposals
for improving CPU efficiency, memory consumption, or execution time.

### Architecture

Propose improvements to component boundaries, dependency direction,
public APIs, extensibility, and long-term maintainability.

### Code Contributions

Submit authorized implementations, bug fixes, refactoring changes,
or other improvements in accordance with the applicable license
and development standards.

## Licensing and Contribution Rights

All contributions must comply with the license applicable to
the target repository and any relevant contribution agreements.

The Vulcan Framework provides multiple editions:

- **Vulcan Standard**
- **Vulcan Professional**
- **Vulcan Enterprise**

Each edition is governed by its own licensing terms.

Before preparing a contribution, review the `LICENSE` file
of the target repository.

### Authorization

Public access to a repository does not automatically grant
permission to modify, redistribute, or create derivative works
of its contents.

Where the applicable license does not permit the intended
modification, contributors must obtain written authorization
from the relevant rights holders before preparing a patch.

An issue assignment, discussion, or general expression of interest
does not independently grant additional licensing rights.

Bug reports, questions, and suggestions may be submitted without
modifying the framework's source code.

### Contributor Responsibilities

By submitting a contribution, you confirm that:

- You have the necessary rights to submit the contribution.
- You are the original author or have appropriate authorization.
- Your contribution does not knowingly infringe third-party rights.
- Third-party materials are properly identified and attributed.
- Your contribution complies with the applicable licensing terms.
- You have disclosed any relevant licensing restrictions.

Additional contributor agreements may be required before
a contribution can be accepted.

### Commercial and Private Repositories

Access to Professional and Enterprise repositories is subject
to the applicable commercial agreements and access permissions.

Contributors must not disclose confidential source code,
commercial components, credentials, customer information,
or restricted documentation through public repositories,
issues, discussions, or pull requests.

## Development Environment

Vulcan uses the official Rust toolchain and Cargo ecosystem.

### Technology Requirements

| Technology | Requirement |
| --- | --- |
| Programming Language | Rust |
| Rust Edition | 2024 |
| Release Channel | Stable |
| Minimum Supported Rust Version | 1.85.0 |
| Toolchain Management | rustup |
| Package Manager | Cargo |
| Documentation | Rustdoc |
| Formatting | rustfmt |
| Static Analysis | Clippy |
| Dependency Auditing | Cargo Audit |
| Dependency Policy | Cargo Deny |
| Character Encoding | UTF-8 |
| Line Endings | LF |

Individual repositories may define additional requirements.

### Toolchain Installation

Install Rust using the official installation instructions:

https://rustup.rs/

Install or update the stable toolchain:

```sh
rustup toolchain install stable
rustup default stable
```

Install the required components:

```sh
rustup component add rustfmt clippy
```

Install the minimum supported Rust toolchain:

```sh
rustup toolchain install 1.85.0
```

Install additional development tools:

```sh
cargo install cargo-audit --locked
cargo install cargo-deny --locked
```

### Environment Verification

Verify your development environment before submitting changes.

```sh
rustc --version --verbose
cargo --version
rustup show
cargo fmt --version
cargo clippy --version
cargo audit --version
cargo deny --version
```

## Development Standards

All contributions must follow the development standards
established by The Vulcan Framework.

### General Principles

- Follow idiomatic Rust conventions.
- Prefer explicit and predictable behavior.
- Prioritize type safety and memory safety.
- Keep implementations simple and maintainable.
- Avoid unnecessary abstractions.
- Minimize runtime overhead.
- Prefer compile-time validation where practical.
- Avoid unnecessary allocations and cloning.
- Preserve backward compatibility whenever possible.
- Document design decisions and public behavior.

### Naming Conventions

| Element | Convention | Example |
| --- | --- | --- |
| Crates | kebab-case | `vulcan-foundation` |
| Modules | snake_case | `service_provider` |
| Files | snake_case | `service_provider.rs` |
| Functions | snake_case | `resolve_service` |
| Methods | snake_case | `get_instance` |
| Variables | snake_case | `service_name` |
| Structs | PascalCase | `ServiceProvider` |
| Enums | PascalCase | `ResolutionError` |
| Traits | PascalCase | `Resolvable` |
| Constants | SCREAMING_SNAKE_CASE | `MAX_CAPACITY` |
| Statics | SCREAMING_SNAKE_CASE | `DEFAULT_CONFIG` |

Official Vulcan crates use the `vulcan-` prefix.

### Source Organization

Source code must follow responsibility-based organization.

- Define one trait per file.
- Define one primary struct or enum per file.
- Keep inherent implementations alongside their associated types.
- Separate complex trait implementations into dedicated files.
- Define one primary procedural macro per file.
- Organize modules according to their responsibilities.
- Keep unit tests alongside their implementation or in dedicated
  test submodules.
- Place integration tests in the `tests/` directory.

Avoid unnecessary fragmentation and deeply nested module structures.

### Code Formatting

All Rust source code must comply with the repository's formatting
configuration.

```sh
cargo fmt --all
```

Verify formatting before submitting a contribution.

```sh
cargo fmt --all -- --check
```

Respect the repository's `.editorconfig`, Rust formatting
configuration, and Git attributes.

Avoid unrelated formatting changes.

### Error Handling

- Use `Result<T, E>` for recoverable failures.
- Use `Option<T>` to represent expected absence.
- Prefer meaningful, strongly typed errors.
- Preserve relevant error context.
- Document public error conditions.
- Avoid unnecessary uses of `unwrap()` and `expect()`.
- Reserve panics for situations where the documented contract
  or internal invariants justify them.

Public APIs must communicate failure conditions clearly
and consistently.

### Unsafe Code

Safe Rust is the default across the Vulcan ecosystem.

Any introduction of `unsafe` code must be justified by a clear
technical requirement.

Unsafe implementations must:

- Explain why a safe alternative is insufficient.
- Minimize the scope of unsafe operations.
- Document all relevant safety invariants.
- Include appropriate `SAFETY` comments.
- Provide tests covering relevant behavior and boundary conditions.
- Receive appropriate technical review.

Unsafe code introduced solely for performance reasons must be
supported by reproducible measurements.

### State Management

- Avoid global mutable state.
- Do not introduce `static mut` without an explicitly approved
  architectural exception.
- Prefer explicit ownership and dependency passing.
- Use shared state and synchronization only when required.
- Justify the use of `OnceLock`, `LazyLock`, and similar mechanisms.

### Documentation Standards

Documentation is an integral part of the development process.

All public APIs must include appropriate Rustdoc documentation.

Where applicable, documentation should describe:

- Purpose and responsibilities.
- Parameters and return values.
- Usage examples.
- Error conditions.
- Panic conditions.
- Safety requirements.
- Performance characteristics.
- Important implementation constraints.

Use standard Rustdoc sections where applicable:

- `# Examples`
- `# Errors`
- `# Panics`
- `# Safety`

Documentation and code comments must be written in English.

## Architectural Standards

Vulcan follows a modular, layered architecture based on
Ports and Adapters principles.

All contributions must respect the established architectural
boundaries.

### Architectural Layers

| Layer | Name | Responsibility |
| --- | --- | --- |
| L0 | Standard | Fundamental contracts and standard definitions |
| L1 | Foundation | Foundational types, data structures, and utilities |
| L2 | Runtime | Application execution and lifecycle management |
| L3 | Capability | Reusable functionality and independent services |
| L4 | Adapter | External interfaces and platform integrations |
| L5 | Application | Application composition and business logic |

### Dependency Rules

- Dependencies must point toward lower architectural layers.
- Dependencies within the same layer must remain acyclic.
- Lower layers must remain independent of higher layers.
- Circular dependencies are prohibited.
- Components must expose clearly defined public interfaces.
- Infrastructure concerns must remain isolated from reusable logic.
- Dependency inversion should be applied where necessary.
- Static dispatch is preferred where appropriate.
- Traits must represent meaningful contracts.

### Architectural Decisions

Significant architectural changes should be discussed and approved
before implementation.

Examples include:

- Introducing new architectural layers.
- Changing dependency direction.
- Introducing shared runtime requirements.
- Changing fundamental public contracts.
- Introducing new execution models.
- Changing supported platforms.
- Introducing significant external dependencies.

An Architecture Decision Record (ADR) may be required to document
the motivation, alternatives, consequences, and final decision.

## Contributing Code or Documentation

### Before You Begin

1. Review the applicable repository license.
2. Confirm that you have permission to prepare the intended changes.
3. Read the repository's README and development guidelines.
4. Search existing issues and discussions.
5. Discuss significant changes with the relevant maintainers.
6. Review the applicable architectural and coding standards.

### How to Contribute

Once the necessary permissions have been established:

1. Fork the repository or use the authorized development workflow.
2. Create a dedicated branch from the appropriate base branch.
3. Implement a single logical change.
4. Add or update the relevant tests.
5. Update the affected documentation.
6. Run all applicable validation checks.
7. Commit your changes using clear and descriptive messages.
8. Submit a pull request to the appropriate target branch.
9. Address review feedback.
10. Ensure all required continuous integration checks pass.

### Branch Naming

Use short, descriptive branch names that communicate
the purpose of the change.

Recommended prefixes include:

| Prefix | Purpose |
| --- | --- |
| `feature/` | New functionality |
| `fix/` | Bug fixes |
| `refactor/` | Internal restructuring |
| `performance/` | Performance improvements |
| `docs/` | Documentation changes |
| `test/` | Testing improvements |
| `ci/` | Continuous integration changes |
| `chore/` | Maintenance tasks |

Examples:

```text
feature/collection-iterator
fix/container-resolution
refactor/runtime-context
performance/string-allocation
docs/configuration-examples
test/router-constraints
ci/rust-compatibility
```

Repository-specific branch policies take precedence.

### Commit Messages

Commit messages should clearly describe the purpose of each change.

Recommended examples:

```text
Add support for nested configuration keys
Fix incorrect service resolution
Reduce allocations during string conversion
Document collection iterator behavior
Add regression tests for route matching
```

Avoid vague commit messages such as:

```text
Fix
Update
Changes
Work in progress
```

## Pull Request Guidelines

All pull requests must follow these guidelines to maintain consistency,
traceability, and code quality across the Vulcan ecosystem.

### Issue Linking

Every pull request must reference its related issue or issues
when applicable.

Use the following keywords when fully resolving an issue:

```text
Closes #123
Fixes #123
Resolves #123
```

Use the following references for related or partially completed work:

```text
Refs #123
See #123
Part of #123
```

For cross-repository references, use the full repository identifier.

```text
Refs The-Vulcan-Framework/Vulcan-Meta#123
```

Automatic issue closure depends on the target branch and GitHub's
issue-linking behavior.

Issue types describe the context of the work.
Pull request semantics describe the actual changes being introduced.

### Atomic Changes

Each pull request must represent a single logical change.

Avoid combining unrelated changes, including:

- New functionality and unrelated refactoring.
- Bug fixes and unrelated formatting.
- Infrastructure changes and unrelated domain logic.
- Dependency upgrades and unrelated API changes.

When multiple independent concerns exist, submit separate
pull requests.

### Description Requirements

Every pull request must include:

- A clear summary of the changes.
- The motivation behind the changes.
- Relevant issues or discussions.
- Testing and validation performed.
- Documentation changes, where applicable.
- Any compatibility implications.
- Any breaking changes.
- Any new or modified dependencies.

### Code Quality

All contributions must:

- Follow established coding standards.
- Maintain consistent naming conventions.
- Avoid unnecessary complexity.
- Remove obsolete code and temporary debugging artifacts.
- Avoid introducing unjustified warnings.
- Preserve existing behavior unless explicitly changed.
- Respect public API boundaries.
- Maintain readability and testability.

### Breaking Changes

Breaking changes must:

- Be explicitly identified in the pull request.
- Explain the reason for the incompatibility.
- Identify the affected public APIs.
- Include migration instructions.
- Document available alternatives.
- Receive explicit maintainer approval.

Changes to the Minimum Supported Rust Version (MSRV)
must be identified and reviewed separately.

### Documentation Updates

Changes to public behavior must include corresponding
documentation updates.

Relevant documentation may include:

- Repository README.
- Rustdoc API documentation.
- Usage examples.
- Architecture documentation.
- Configuration references.
- Migration guides.
- Changelogs.

### Review Requirements

Pull requests must receive the approvals required by
the target repository's review policies.

Relevant code owners and maintainers are responsible
for reviewing changes within their areas of responsibility.

Additional approvals may be required for:

- Foundational framework components.
- Runtime and execution behavior.
- Security-sensitive implementations.
- Unsafe code.
- Public API changes.
- Dependency policy changes.
- Licensing and governance changes.

All review discussions must remain professional and constructive.

## Testing and Validation

All contributions must include validation appropriate
to the nature of the change.

### Testing Requirements

| Test Type | Purpose |
| --- | --- |
| Unit Tests | Validate individual functions, types, and behaviors |
| Integration Tests | Validate interactions between components |
| Documentation Tests | Validate executable documentation examples |
| Regression Tests | Prevent previously identified defects from returning |
| Compatibility Tests | Validate supported platforms and Rust versions |
| Benchmarks | Measure performance-sensitive changes |

Bug fixes should include regression tests whenever practical.

Tests should cover successful execution, failure conditions,
boundary values, and relevant edge cases.

### Required Validation

Run the applicable checks before submitting a pull request.

#### Formatting

```sh
cargo fmt --all -- --check
```

#### Compilation

```sh
cargo check --workspace --all-targets
```

#### Static Analysis

```sh
cargo clippy --workspace --all-targets -- -D warnings
```

#### Tests

```sh
cargo test --workspace
```

#### Documentation

```sh
cargo doc --workspace --no-deps
```

#### Minimum Supported Rust Version

```sh
cargo +1.85.0 check --workspace --all-targets
cargo +1.85.0 test --workspace
```

#### Dependency Auditing

```sh
cargo audit
```

#### Dependency Policy

```sh
cargo deny check
```

These commands apply to Rust repositories where the corresponding
tools, targets, and configuration are available.

Documentation-only and organizational repositories should run
the validation appropriate to their contents.

### Feature Compatibility

Where supported, verify the relevant feature combinations.

```sh
cargo test --workspace --no-default-features
cargo test --workspace --all-features
```

Repositories with mutually exclusive features must validate
the supported combinations separately.

Components supporting `no_std` must also be validated against
their documented target environments.

### Platform Compatibility

Contributions must preserve compatibility with the platforms
supported by the affected component.

Primary target platforms include:

- Linux
- Windows
- macOS

Primary target architectures include:

- x86-64
- ARM64

Platform-specific behavior must be clearly documented
and appropriately isolated.

### Continuous Integration

All required continuous integration checks must pass
before a pull request is merged.

Contributors should investigate and resolve any failures
introduced by their changes.

Existing checks must not be disabled or weakened solely
to bypass validation failures.

## Dependency Management

Vulcan follows a minimal dependency philosophy.

External dependencies must provide a clear benefit and
be justified by the requirements of the affected component.

Before introducing a new dependency, consider:

- Existing functionality within Vulcan.
- Available functionality in `core`, `alloc`, or `std`.
- Maintenance and release history.
- Security advisories.
- License compatibility.
- Transitive dependencies.
- Compilation time.
- Binary size.
- Runtime performance.
- MSRV compatibility.
- Platform compatibility.
- Feature requirements.

Pull requests introducing dependencies must explain:

- Why the dependency is necessary.
- Which alternatives were considered.
- Which features are required.
- The expected impact on the project.

Avoid enabling unnecessary default features.

## Reporting Bugs

> **Important**
>
> Do not report security vulnerabilities through public issues.
> Follow the [Security Policy](./SECURITY.md) instead.

### Before Submitting a Bug

- Check whether the issue has already been reported.
- Review the relevant documentation.
- Verify the affected component version.
- Check whether the issue persists in the latest applicable release.
- Investigate relevant configuration and environment settings.
- Prepare a minimal reproducible example.
- Remove sensitive information from logs and diagnostic output.

### Bug Report Requirements

A useful bug report should include:

- A descriptive title.
- A clear explanation of the problem.
- The affected repository and component.
- The affected Vulcan version and edition.
- Steps to reproduce the issue.
- Expected behavior.
- Actual behavior.
- Relevant environment information.
- Relevant configuration and enabled features.
- Compiler output, error messages, or stack traces where applicable.

### Bug Report Template

```markdown
## Description

Describe the problem.

## Steps to Reproduce

1.
2.
3.

## Expected Behavior

## Actual Behavior

## Environment

- Operating System:
- Architecture:
- Rust Version:
- Cargo Version:
- Vulcan Component:
- Vulcan Version:
- Vulcan Edition:
- Enabled Features:
- Compilation Profile:

## Minimal Reproducible Example

## Additional Information
```

Submit the report through the issue tracker of the affected
repository, following its applicable issue templates.

## Reporting Incidents

Operational incidents may include:

- Unexpected application termination.
- Runtime instability.
- Service interruptions.
- Data integrity problems.
- Significant performance degradation.
- Unexpected behavior affecting multiple components.

When reporting an incident, include:

- A descriptive title.
- The date and time of the incident, including the time zone.
- The affected components and versions.
- The execution environment.
- The observed impact.
- Expected and actual behavior.
- Relevant diagnostic information.
- Recovery steps or workarounds attempted.

Use the appropriate support channel when the incident involves
private infrastructure, customer information, or commercial software.

Incidents involving suspected security vulnerabilities must be
reported privately in accordance with the Security Policy.

Community conduct incidents must be reported through the
[Code of Conduct](./CODE_OF_CONDUCT.md).

## Suggesting Enhancements or Ideas

We welcome proposals that improve the functionality, usability,
performance, reliability, and maintainability of Vulcan.

### Before Submitting a Proposal

- Review existing documentation.
- Search existing issues and discussions.
- Check whether similar functionality already exists.
- Identify the affected components and architectural layers.
- Consider the impact on backward compatibility.
- Consider alternatives and possible implementation approaches.

### Proposal Guidelines

A useful proposal should explain:

- The problem being addressed.
- The proposed solution.
- Practical use cases.
- Benefits to Vulcan users and developers.
- Potential disadvantages.
- Architectural implications.
- Performance and security considerations.
- Compatibility implications.
- Alternatives considered.

### Enhancement or Idea Template

```markdown
## Title

## Problem Statement

## Proposed Solution

## Use Cases

## Expected Benefits

## Architectural Impact

## Performance Considerations

## Compatibility Considerations

## Alternatives Considered

## Additional Information
```

Significant proposals affecting multiple repositories, public
contracts, or fundamental architectural decisions may require
a Request for Comments (RFC).

Implementation should begin only after the necessary technical
and licensing approvals have been obtained.

## Reporting Security Vulnerabilities

The security of The Vulcan Framework and its users is a priority.

Report suspected security vulnerabilities privately.

**Email:** [danijel.galic@outlook.com](mailto:danijel.galic@outlook.com)

Please include the affected component, version, environment,
potential impact, and sufficient information to investigate
the issue safely.

- Do not publish sensitive vulnerability details in public issues.
- Do not include credentials, access tokens, or customer data.
- Avoid actions that could compromise users or production systems.
- Coordinate public disclosure with the Security Team.

We aim to acknowledge security reports within **48 hours**.

Confirmed vulnerabilities will be assessed and prioritized
according to their severity and impact.

For additional information, refer to the
[Security Policy](./SECURITY.md).

## Review and Acceptance

All contributions are subject to review by the relevant
maintainers and authorized teams.

Review criteria include:

- Technical correctness.
- Architectural compliance.
- Code quality and readability.
- Test coverage.
- Documentation quality.
- Security implications.
- Performance impact.
- Backward compatibility.
- Licensing compatibility.
- Long-term maintenance requirements.

A contribution may be accepted, declined, postponed,
or returned for further revision.

Submitting a contribution does not guarantee its acceptance,
inclusion in a release, or continued maintenance.

Final decisions are made in accordance with the
[Governance Model](./GOVERNANCE.md).

## Thank You

Thank you for supporting **The Vulcan Framework**.

Every contribution, whether it is a bug report, a documentation
improvement, a technical discussion, or an implementation proposal,
helps improve the Vulcan ecosystem.

We appreciate your time, knowledge, and commitment to building
reliable and maintainable software with Rust.