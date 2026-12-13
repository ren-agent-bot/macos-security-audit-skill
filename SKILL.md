---
name: macos-security-audit-skill
description: Audit macOS login items, background services, extensions, scheduled jobs, privacy permissions, and security settings, then revoke or remove specifically authorized items. Use for macOS security and privacy reviews or cleanup of obsolete grants and startup entries.
---

# macOS security audit and cleanup

Identify the target Mac, macOS version, and account. A remote shell and a graphical session may inspect different hosts or users. Keep audit requests read-only, and use the interface and permission mechanisms available to the current agent.
For login items, services, extensions or scheduled jobs, use
[startup items](references/startup-items.md). For privacy grants or
system protections, use [permissions](references/permissions.md).

- For each item of interest, attribute the owner using its executable, package or bundle ID, and signing evidence when available. Distinguish installed, allowed, registered, scheduled, and actually running. A shell or interpreter name by itself identifies neither the script nor the workflow that granted its permissions. Inspect only necessary keys and avoid exposing environment variables, tokens, service arguments containing secrets, or private logs.

For explicitly authorized changes, follow the change and verification
section in [permissions](references/permissions.md). Confirm the target
before removal or revocation. Report verified findings and coverage gaps.
