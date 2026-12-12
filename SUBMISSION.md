# Structured skill submission

Use the issue form or the marketplace draft generator. Both produce the following headings in order. Only Additional agents can span multiple lines. Use the full lowercase commit SHA. The marketplace independently verifies the public GitHub repository, stable numeric identity, commit, tree, license, and SKILL.md. The reviewed SKILL.md supplies the listing name and description.

| Heading | Value |
| --- | --- |
| Public source repository | Public `https://github.com/owner/repository` with one or more SKILL.md files. Paste the URL as displayed by GitHub. |
| Proposed version | Version beginning with a digit and containing up to 64 letters, digits, periods, plus signs or hyphens |
| Full commit SHA | 40 lowercase hexadecimal characters |
| License | SPDX identifier also declared in SKILL.md |
| Category | Development, Security, DevOps or Productivity |
| Compatible agents | Optional selection of Claude Code, Codex, GitHub Copilot, Gemini CLI and Kiro |
| Additional agents | Optional custom names separated by commas or new lines, up to 1,000 characters |
| Required permissions | One line describing file, network and tool access, or None |
| Distribution rights | Checked confirmation from the form |

Public issue activity never dispatches a scan or publishes a listing. The maintainer handles private review and evidence separately.
