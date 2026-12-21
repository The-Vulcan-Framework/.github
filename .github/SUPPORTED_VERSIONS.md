# Supported Versions

This document defines the release lifecycle, version compatibility,
maintenance policies, and support availability across
**The Vulcan Framework** ecosystem.

Support status applies to **security fixes, bug fixes, maintenance
updates, and compatibility improvements**.

Feature development follows the project roadmap, architectural
standards, and applicable licensing model.

This policy is maintained by The Vulcan Framework organization
and applies to all official public and private repositories
unless explicitly stated otherwise.

---

## Release Lifecycle

### Legend

| Type | Description |
| --- | --- |
| :white_large_square: DEV (Development) | An unstable development build intended for internal development and testing. May contain incomplete features, unstable APIs, and breaking changes without notice. Not suitable for production. |
| :black_large_square: ALPHA (Alpha Release) | An early pre-release intended for initial evaluation and architectural validation. Features may be incomplete and subject to significant changes. Not production-ready. |
| :brown_square: BETA (Beta Release) | A pre-release intended for broader testing and feedback. Features are mostly complete but may still change. May contain known issues and instabilities. Not production-ready. |
| :eight_spoked_asterisk: RC (Release Candidate) | A pre-production release intended for final validation. Development focuses on bug fixes, stabilization, and resolving release-blocking issues. |
| :green_square: GA (General Availability) | A stable, production-ready release under active support. Updates include new features, enhancements, bug fixes, and security patches. |
| :blue_square: GM (General Maintenance) | A stable, supported release receiving bug fixes and security updates. No new features are introduced. |
| :yellow_square: ES (End of Sales) | A commercial release that is no longer available for new customers. Existing customers receive critical bug fixes and security updates according to applicable agreements. |
| :orange_square: EM (End of Maintenance) | A limited-support release receiving only critical security fixes. Assistance may include investigation, troubleshooting, and available workarounds. |
| :red_square: EOS (End of Support) | A release that no longer receives standard support. Exceptional critical security fixes may be provided on a best-effort basis. |
| :purple_square: EOL (End of Life) | A fully retired release. No further fixes, maintenance updates, or security patches are provided. Users should upgrade to a supported release. |

### Lifecycle Progression

A typical release progresses through the following stages:

```text
DEV → ALPHA → BETA → RC → GA → GM → ES → EM → EOS → EOL
```

Individual releases may skip stages where appropriate.

The End of Sales (ES) stage applies primarily to commercial
editions and products.

Development builds and pre-release versions do not carry
production support guarantees unless explicitly stated otherwise.

## Support Matrix

| Status | New Features | Bug Fixes | Security Fixes | Production Ready |
| --- | :---: | :---: | :---: | :---: |
| :white_large_square: DEV | Yes | Best effort | Best effort | No |
| :black_large_square: ALPHA | Yes | Best effort | Best effort | No |
| :brown_square: BETA | Limited | Yes | Best effort | No |
| :eight_spoked_asterisk: RC | No | Yes | Yes | No |
| :green_square: GA | Yes | Yes | Yes | Yes |
| :blue_square: GM | No | Yes | Yes | Yes |
| :yellow_square: ES | No | Critical only | Yes | Existing deployments |
| :orange_square: EM | No | No | Critical only | Upgrade recommended |
| :red_square: EOS | No | No | Best effort | No |
| :purple_square: EOL | No | No | No | No |

Support availability is subject to the applicable framework edition,
release status, and commercial agreements.

---

## Semantic Versioning

The Vulcan Framework follows
[Semantic Versioning (SemVer)](https://semver.org/)
and the compatibility conventions of the Rust ecosystem.

### Version Format

```text
MAJOR.MINOR.PATCH
```

Example:

```text
1.4.2
```

| Component | Description |
| --- | --- |
| MAJOR | Backward-incompatible public API changes |
| MINOR | Backward-compatible features and enhancements |
| PATCH | Backward-compatible bug fixes and security corrections |

### Pre-release Versions

Pre-release versions use identifiers representing their
development stage.

```text
0.1.0-dev.1
0.1.0-alpha.1
0.1.0-beta.1
1.0.0-rc.1
1.0.0
```

Pre-release identifiers may also be used for subsequent
minor and major releases.

### Semantic Versioning Mapping

| Lifecycle | Meaning | Pre-1.0 Example | Post-1.0 Example |
| --- | --- | --- | --- |
| DEV | Active development | `0.1.0-dev.1` | `1.1.0-dev.1` |
| ALPHA | Early evaluation | `0.1.0-alpha.1` | `1.1.0-alpha.1` |
| BETA | Broader testing | `0.9.0-beta.1` | `1.1.0-beta.1` |
| RC | Release candidate | `1.0.0-rc.1` | `1.1.0-rc.1` |
| GA | Stable active release | N/A | `1.4.x` |
| GM | Maintenance release line | N/A | `1.4.x` |
| ES | End of commercial availability | N/A | `1.4.x` |
| EM | Critical security maintenance | N/A | `1.4.x` |
| EOS | End of standard support | N/A | `1.4.x` |
| EOL | Retired release line | N/A | `1.4.x` |

Version numbers identify software releases.

Lifecycle statuses describe the current maintenance and support
commitments associated with those releases.

A release line may transition between support stages without
changing its version number.

### Initial Development

Versions below `1.0.0` are considered initial development releases.

During this period:

- Public APIs may evolve.
- Architectural decisions may change.
- Features may be introduced, modified, or removed.
- Breaking changes must be appropriately documented.
- Production stability is not guaranteed.

Compatibility follows Cargo's versioning conventions.

| Version Change | Compatibility |
| --- | --- |
| `0.0.1` → `0.0.2` | Potentially breaking |
| `0.1.0` → `0.1.1` | Compatible |
| `0.1.0` → `0.2.0` | Potentially breaking |
| `0.9.0` → `1.0.0` | Potentially breaking |
| `1.0.0` → `1.0.1` | Compatible |
| `1.0.0` → `1.1.0` | Compatible |
| `1.0.0` → `2.0.0` | Potentially breaking |

For additional information, see the
[Cargo Semantic Versioning Guidelines](https://doc.rust-lang.org/cargo/reference/semver.html).

---

## Vulcan Core – Support Policy

### <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> Core Standard

| Version Line | Release Date | Rust Edition | MSRV | Active Support Until | Security Support Until |
| --- | --- | --- | --- | --- | --- |
| :white_large_square: < v1.0 | N/A | 2024 | 1.85.0 | No formal support | No formal support |

**Details**

- Available under the Vulcan Framework License.
- Available for personal and commercial application development
  under the applicable licensing terms.
- Community-based support.
- No guaranteed response or resolution time.
- Maintenance updates are provided according to the release lifecycle.
- Security vulnerabilities may be addressed at the discretion
  of the responsible Maintainers during initial development.
- Community feedback and authorized contributions are welcome.

**Recommended for**

- Learning and experimentation.
- Personal projects.
- Prototyping.
- Application development.
- Commercial applications without contractual support requirements.

Production usage is recommended only for supported stable releases.

### <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> Core Professional

| Version Line | Release Date | Rust Edition | MSRV | Active Support Until | Security Support Until |
| --- | --- | --- | --- | --- | --- |
| :white_large_square: < v1.0 | N/A | 2024 | 1.85.0 | No formal support | No formal support |

**Details**

- Available under the Vulcan Professional License.
- Extended licensing rights.
- Access to applicable premium components.
- Priority support.
- Security patches.
- Bug fixes.
- Maintenance releases.
- Compatibility improvements.

Support is provided according to the applicable Professional
license and support agreement.

Guaranteed response times and extended maintenance periods
require an explicit agreement.

**Recommended for**

- Professional software development.
- Commercial applications.
- Production systems.
- Business-critical workloads.
- Development teams requiring priority support.

Production usage is recommended only for supported stable releases.

### <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> Core Enterprise

| Version Line | Release Date | Rust Edition | MSRV | Active Support Until | Security Support Until |
| --- | --- | --- | --- | --- | --- |
| :white_large_square: < v1.0 | N/A | 2024 | 1.85.0 | No formal support | No formal support |

**Details**

- Available under the Vulcan Enterprise License.
- Organization-wide licensing according to the applicable agreement.
- Extended maintenance and support options.
- Priority security handling.
- Long-Term Support (LTS) for designated releases.
- Service Level Agreements (SLA).
- Backported security and critical bug fixes.
- Dedicated support channels where contractually agreed.
- Custom compatibility and maintenance arrangements.

Support commitments, response times, and maintenance periods
are defined by the applicable Enterprise agreement.

**Recommended for**

- Enterprise applications.
- Mission-critical systems.
- Regulated environments.
- Large-scale deployments.
- Long-term production environments.
- Organizations requiring contractual support commitments.

Production usage is recommended only for supported stable releases
or releases explicitly covered by an Enterprise agreement.

---

## Framework Edition Support Comparison

| Support Feature | Standard | Professional | Enterprise |
| --- | :---: | :---: | :---: |
| Documentation | Yes | Yes | Yes |
| Community Support | Yes | Yes | Yes |
| Bug Reports | Yes | Yes | Yes |
| Security Reports | Yes | Yes | Yes |
| Maintenance Updates | Lifecycle | Lifecycle | Contractual |
| Security Updates | Lifecycle | Lifecycle | Contractual |
| Priority Support | No | Yes | Yes |
| Guaranteed Response Times | No | No | Contractual |
| Long-Term Support | No | No | Contractual |
| Extended Maintenance | No | No | Contractual |
| Backported Fixes | Discretionary | Discretionary | Contractual |
| Dedicated Support | No | No | Contractual |
| Custom Support Agreements | No | Optional | Yes |

This table describes the general support model for each edition.

Actual support commitments depend on the release status
and applicable licensing and support agreements.

---

## Component Support Policy

The Vulcan Framework consists of independently versioned crates
and components organized into architectural layers.

Individual components may have different version numbers,
release schedules, and maintenance periods.

Support eligibility depends on the component's lifecycle status,
supported dependency versions, and compatibility requirements.

| Layer | Component Type | Support Rule |
| --- | --- | --- |
| L0 | Standard | Maintained according to its published release lifecycle |
| L1 | Foundation | Maintained according to its release lifecycle and supported dependencies |
| L2 | Runtime | Requires compatible and supported foundational components |
| L3 | Capability | Requires compatible and supported dependencies |
| L4 | Adapter | Requires compatible runtime, dependencies, and target environment |
| L5 | Application | Requires a supported combination of framework components |

### Component Compatibility

Each official Rust crate must declare its compatibility
requirements through the appropriate Cargo manifest.

Compatibility requirements may include:

- Supported dependency versions.
- Minimum Supported Rust Version (MSRV).
- Rust edition.
- Supported Cargo features.
- Operating system requirements.
- Target architecture requirements.
- External runtime requirements.

A component may receive an independent maintenance release
without requiring a corresponding release of the entire framework.

Major upgrades to foundational components may require coordinated
updates across dependent crates.

---

## Rust Toolchain Support

The Vulcan Framework follows a controlled Rust toolchain
compatibility policy.

### Current Technology Baseline

| Requirement | Version |
| --- | --- |
| Rust Edition | 2024 |
| Rust Channel | Stable |
| Minimum Supported Rust Version | 1.85.0 |
| Latest Stable Rust | Supported target |
| Rust Beta | Evaluation only |
| Rust Nightly | Experimental and tooling-specific |

### Minimum Supported Rust Version

The Minimum Supported Rust Version defines the oldest Rust
toolchain targeted by a particular crate release.

Each applicable crate declares its MSRV in `Cargo.toml`.

```toml
[package]
edition = "2024"
rust-version = "1.85.0"
```

Changes to the MSRV require:

- Technical justification.
- Compatibility assessment.
- Appropriate governance approval.
- Continuous integration validation.
- Documentation updates.
- Release notes.

MSRV increases must not be introduced silently through
dependency updates or implementation changes.

Older supported release lines retain their documented MSRV
unless an explicitly approved compatibility change is announced.

---

## Platform Support

Platform support is determined by the requirements of individual
framework components.

### Platform Support Tiers

| Tier | Platform | Architecture |
| --- | --- | --- |
| Primary | Linux | x86-64, ARM64 |
| Primary | Windows | x86-64, ARM64 |
| Primary | macOS | x86-64, ARM64 |
| Secondary | FreeBSD | x86-64 |
| Secondary | Applicable operating systems | x86-32, ARM32 |
| Component-specific | WebAssembly | WASM |
| Component-specific | Android | ARM64 |
| Component-specific | iOS | ARM64 |
| Component-specific | RISC-V | RISC-V |
| Component-specific | Embedded systems | Target-dependent |

### Primary Platforms

Primary platforms are the main development, testing,
and compatibility targets.

Applicable stable releases are expected to receive regular
validation and maintenance on these platforms.

### Secondary Platforms

Secondary platforms receive best-effort compatibility support.

Testing frequency and maintenance availability may vary
depending on available infrastructure and component requirements.

### Component-Specific Platforms

Component-specific platforms are supported only where explicitly
documented by the relevant repository.

Individual components may provide additional support for
`no_std`, `alloc`, embedded environments, or specialized targets.

---

## Long-Term Support (LTS)

Long-Term Support provides extended maintenance for designated
framework releases.

LTS is an additional support designation and may apply
to selected stable release lines.

LTS availability is primarily associated with Vulcan Enterprise
and applicable commercial agreements.

### LTS Support May Include

- Extended security maintenance.
- Critical bug fixes.
- Backported fixes.
- Extended compatibility commitments.
- Controlled dependency updates.
- Dedicated maintenance branches.
- Migration assistance.
- Extended platform support.

### LTS Release Requirements

Each designated LTS release must define:

- Supported version line.
- Initial release date.
- Active maintenance period.
- Security maintenance period.
- Minimum Supported Rust Version.
- Supported platforms.
- End-of-support date.
- End-of-life date.

### Current LTS Releases

| Version Line | Release Date | MSRV | Maintenance Until | Security Support Until |
| --- | --- | --- | --- | --- |
| No designated LTS releases | N/A | N/A | N/A | N/A |

LTS support does not automatically apply to every Enterprise
release or framework component.

---

## Security Fixes

Security vulnerabilities are handled according to the
[Security Policy](./SECURITY.md).

Security fixes are prioritized according to:

- Vulnerability severity.
- Affected release lines.
- Exposure and potential impact.
- Availability of mitigations.
- Component support status.
- Applicable support agreements.

### Security Update Eligibility

| Lifecycle | Security Update Policy |
| --- | --- |
| DEV | Best effort |
| ALPHA | Best effort |
| BETA | Best effort |
| RC | Release-blocking security issues receive priority |
| GA | Security fixes |
| GM | Security fixes |
| ES | Security fixes for eligible customers |
| EM | Critical security fixes only |
| EOS | Exceptional best-effort fixes only |
| EOL | No security fixes |

Security fixes may be released independently of the regular
release schedule.

Users should upgrade to the latest applicable security patch
within their supported release line.

---

## Deprecation Policy

Functionality may be deprecated when it becomes obsolete,
unsafe, incompatible with architectural requirements,
or superseded by a more suitable implementation.

Deprecated functionality should include:

- The reason for deprecation.
- The recommended replacement.
- Migration instructions.
- The version in which deprecation was introduced.
- The expected removal version, where known.

Rust APIs should use the standard `#[deprecated]` attribute
where applicable.

Example:

```rust
#[deprecated(
    since = "1.4.0",
    note = "Use the replacement method instead."
)]
```

Removal of deprecated public APIs must follow the applicable
semantic versioning and compatibility policies.

Deprecation of individual functionality does not automatically
change the support status of the entire release.

---

## End of Support and End of Life

### End of Support (EOS)

Once a release reaches End of Support:

- Regular maintenance ends.
- Standard technical support ends.
- Compatibility with new dependencies is no longer guaranteed.
- Exceptional critical security fixes may be considered.
- Migration to a supported release is strongly recommended.

### End of Life (EOL)

Once a release reaches End of Life:

- No new features are introduced.
- No bug fixes are provided.
- No security patches are provided.
- No compatibility updates are provided.
- No official technical support is available under this policy.

End-of-life releases may remain available for historical,
reproducibility, or reference purposes.

Users should migrate to a supported release as soon as possible.

---

## Support Limitations

Unless explicitly covered by a separate agreement,
The Vulcan Framework does not guarantee support for:

- Unofficial forks.
- Unauthorized or modified distributions.
- Customer-specific modifications.
- Unsupported Rust toolchains.
- Unsupported operating systems.
- Unsupported target architectures.
- Unsupported dependency combinations.
- Experimental or undocumented Cargo features.
- Third-party components outside the organization's control.
- Releases that have reached End of Life.

Support requests involving modified components may require
reproduction using an official, unmodified release.

These limitations do not override applicable contractual
support obligations.

---

## Policy Updates

This policy may be updated to reflect changes in:

- Framework development.
- Release schedules.
- Technology requirements.
- Platform compatibility.
- Security requirements.
- Maintenance capabilities.
- Commercial support models.

Significant changes to established support commitments
should be communicated in advance whenever practical.

Existing contractual obligations remain subject to
their applicable agreements.

## Related Policies

- [Security Policy](./SECURITY.md)
- [Support Guidelines](./SUPPORT.md)
- [Governance Model](./GOVERNANCE.md)
- [Contributing Guidelines](./CONTRIBUTING.md)
- [Code of Conduct](./CODE_OF_CONDUCT.md)

## Contact

For questions regarding version support, maintenance periods,
compatibility requirements, or commercial licensing,
please contact The Vulcan Framework.

**Email:** [danijel.galic@outlook.com](mailto:danijel.galic@outlook.com)