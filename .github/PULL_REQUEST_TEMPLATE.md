# <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="25" alt="" /> Vulcan Pull Request

## 📌 Choose PR Type

Before proceeding, select the appropriate PR template
that best represents the purpose of your changes.

- 🐛 **Bug Fix** → Bug fixes and defect resolution → [Bugs.md](?template=Bugs.md)
- 💢 **Feature / Enhancement** → New functionality and improvements → [Features_Enhancements.md](?template=Features_Enhancements.md)
- 🛠️ **Maintenance / Chore** → Cleanup, dependency updates, and refactoring → [Maintenance_Chores.md](?template=Maintenance_Chores.md)
- 💥 **Research / Experiment** → Prototypes, investigations, and experimental implementations → [Research_Experimental.md](?template=Research_Experimental.md)
- ❓ **Support / Incident** → Operational incidents and support-related changes → [Support_Incidents.md](?template=Support_Incidents.md)
- 📑 **Documentation** → Documentation, examples, Rustdoc, and development guidance → [Documentation_Guidance.md](?template=Documentation_Guidance.md)
- ⚡ **Optimization / Performance** → Performance, memory usage, and resource efficiency improvements → [Optimization_Performance.md](?template=Optimization_Performance.md)
- 🏛️ **Governance / Compliance** → Organizational policies, licensing, and development standards → [Governance_Compliance.md](?template=Governance_Compliance.md)
- 🪛 **Generic / Task** → General work outside the other categories → [Generic_Tasks.md](?template=Generic_Tasks.md)
- 🔖 **Release** → Release preparation, versioning, and changelog updates → [Release.md](?template=Release.md)
- 🔐 **Security / Vulnerability** → Authorized security fixes and security improvements → [Security_Vulnerability.md](?template=Security_Vulnerability.md)
- 🧱 **System Design / Architecture** → Architectural changes, component boundaries, and system design → [System_Design_Architecture.md](?template=System_Design_Architecture.md)

## 📌 How to Use PR Templates

The Vulcan Framework uses **specialized pull request templates**
to ensure consistency, traceability, and quality across all repositories.

### Option 1 — Template Selection

1. Select the appropriate pull request template from the list above.
2. Complete all applicable sections.
3. Remove unnecessary instructions and placeholder content.
4. Verify that all required information has been provided.
5. Submit the pull request for review.

### Option 2 — Manual Selection

When creating a pull request, specify the template directly
using the following GitHub URL pattern:

```text
https://github.com/The-Vulcan-Framework/<repository>/compare/<base>...<head>?quick_pull=1&template=<template-name>.md
```

Example:

```text
https://github.com/The-Vulcan-Framework/Vulcan-Template/compare/master...develop?quick_pull=1&template=Maintenance_Chores.md
```

### Option 3 — Manual Copy

If the template is not automatically loaded:

1. Open the [Pull Request Templates](https://github.com/The-Vulcan-Framework/.github/tree/master/.github/PULL_REQUEST_TEMPLATE) directory.
2. Select the appropriate template.
3. Copy its raw Markdown content.
4. Paste it into the pull request description.
5. Complete all applicable sections.

## 📌 General Requirements

Before submitting a pull request, ensure that:

- The appropriate pull request template has been selected.
- The changes represent a single logical responsibility.
- Related issues, discussions, RFCs, or ADRs are referenced where applicable.
- The changes comply with established development standards.
- Architectural boundaries and dependency rules are respected.
- Relevant tests and validation checks have been completed.
- Documentation has been updated where necessary.
- Breaking changes are explicitly identified.
- Compatibility implications have been documented.
- No sensitive or confidential information is included.
- Applicable licensing and contribution requirements are satisfied.

## 📌 Related Guidelines

Please review the following documents before submitting your changes:

- [Contributing Guidelines](https://github.com/The-Vulcan-Framework/.github/blob/master/.github/CONTRIBUTING.md)
- [Code of Conduct](https://github.com/The-Vulcan-Framework/.github/blob/master/.github/CODE_OF_CONDUCT.md)
- [Governance Model](https://github.com/The-Vulcan-Framework/.github/blob/master/.github/GOVERNANCE.md)
- [Security Policy](https://github.com/The-Vulcan-Framework/.github/blob/master/.github/SECURITY.md)
- [Supported Versions](https://github.com/The-Vulcan-Framework/.github/blob/master/.github/SUPPORTED_VERSIONS.md)

> [!IMPORTANT]
> Do not submit undisclosed security vulnerabilities through public
> pull requests. Follow the Security Policy and coordinate with
> the Security Team before submitting security-sensitive changes.

---

Thank you for contributing to **The Vulcan Framework**.