# Structured skill submission

Use the issue form or the marketplace draft generator. Both produce the following headings in order, with exactly one value line below each heading. Use the full lowercase commit SHA. The marketplace verifies the public GitHub repository, stable numeric identity, commit, tree, license, and SKILL.md independently.

| Heading | Value |
| --- | --- |
| Public source repository | Canonical `https://github.com/owner/repository` with lowercase owner and repository |
| Proposed version | Version beginning with a digit and containing up to 64 letters, digits, periods, plus signs or hyphens |
| Full commit SHA | 40 lowercase hexadecimal characters |
| License | SPDX identifier also declared in SKILL.md |
| Category | Development, Security, DevOps or Productivity |
| Compatible agents | One or more of Claude Code, Codex, GitHub Copilot and Gemini CLI, separated by commas |
| Compatibility evidence | One public HTTPS link to a README section, CI run, or public test notes covering each selected agent at the pinned commit |
| Required permissions | One line describing file, network and tool access, or None |
| Distribution rights | Checked confirmation from the form |

Public issue activity never dispatches a scan or publishes a listing. The maintainer handles private review and evidence separately.
