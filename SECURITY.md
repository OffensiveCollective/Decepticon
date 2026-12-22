# Security Policy

## Supported Versions

This repository is Offensive Collective's fork of BitterSecurity/Decepticon. Check the [fork's releases](https://github.com/OffensiveCollective/Decepticon/releases) for published versions. A draft, prerelease, or change on `main` is not a final release. This policy does not promise support for an unpublished version.

For releases of the original project, consult [BitterSecurity's upstream security policy](https://github.com/BitterSecurity/Decepticon/blob/main/SECURITY.md) and its release record.

## Reporting a Vulnerability

**Do not open a public GitHub issue for security vulnerabilities.**

For security concerns affecting the Offensive Collective fork:

1. **GitHub private vulnerability reporting:** Use the [fork's private reporting form](https://github.com/OffensiveCollective/Decepticon/security/advisories/new) when enabled.
2. **Email fallback:** If the form is unavailable, contact **offensivecollective@protonmail.com** with the subject `Private security report request`, the affected version or commit, and a short non-sensitive description. Request a suitable private channel before sharing sensitive details or attachments.

Do not include live credentials, third-party personal information, private customer data, or sensitive report material in public channels. If the issue concerns the upstream project rather than our fork, follow [BitterSecurity's security reporting guidance](https://github.com/BitterSecurity/Decepticon/blob/main/SECURITY.md). Offensive Collective cannot receive or authorize reports on behalf of the upstream maintainers.

## Response and Coordinated Disclosure

Maintainers will triage reports according to available capacity and work with reporters privately to agree on an appropriate disclosure timeline. No fixed response time, bounty, or release date is promised for the fork. Give maintainers a reasonable opportunity to investigate and remediate before disclosure.

Reporter credit is optional. Please specify an agreed public name or alias, or request anonymity. Do not disclose private information in acknowledgements.

## Scope

**In scope:**

- The Decepticon codebase in this repository (agent logic, orchestration,
  sandboxing, credential handling, insecure default configurations).
- The autonomous Decepticon agent itself, including its behavior and
  guardrails.
- Docker container security issues (privilege escalation, network isolation
  bypass).
- Dependency vulnerabilities that directly affect Decepticon.

**Out of scope:**

- Target systems that Decepticon is designed to test against — that is its
  intended purpose, not a vulnerability.
- General security best practices or hardening suggestions (open a regular
  issue instead).
- Vulnerabilities in third-party services not bundled with Decepticon.

## Authorization and responsible research

This policy applies to the Offensive Collective fork and is not blanket authorization for testing any system, service, infrastructure, or target. Only perform research on systems you own or for which you have explicit permission. Follow the agreed scope and applicable rules; do not access or modify third-party data, disrupt services, or publish confidential information. Ask the relevant owner first if authorization is unclear.

BitterSecurity's safe-harbor statements apply according to its own upstream policy and authority; they are not statements made on behalf of Offensive Collective. This fork's reporting policy does not create legal immunity or extend permission to third-party systems.

## Responsible Use

Decepticon is an offensive security tool designed for **authorized** red team
engagements only. Users are responsible for ensuring they have proper
authorization before using Decepticon against any target. See the
[LICENSE](LICENSE) for terms of use.
