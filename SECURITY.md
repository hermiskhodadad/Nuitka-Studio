# Security Policy

## Supported Versions

Only the latest official release published on GitHub Releases receives security updates and bug fixes.

| Release | Supported |
| :--- | :---: |
| Latest Release | :white_check_mark: |
| Older Releases | :x: |

## Verifying Official Downloads

**Nuitka Studio** is distributed strictly as compiled Windows binaries. Always ensure you download installers **exclusively** from the official repository:

- `https://github.com/hermiskhodadad/Nuitka-Studio/releases`

Do **not** run repackaged installers or executables from third-party mirrors or unofficial links.

## Antivirus False Positives

Compiled native Python executables (especially single-file executables or UPX-compressed builds) can occasionally trigger heuristic false-positive warnings in certain antivirus engines. If you experience a warning on an official release downloaded directly from this repository, please verify it matches the official release asset and feel free to open a bug report with your antivirus name and detection signature.

## Source File Safety

All optional protection and hardening transforms in **Nuitka Studio** operate strictly on an isolated temporary staging copy during compilation. Your original `.py` source files are never modified.

## Reporting a Vulnerability

If you discover a security vulnerability in **Nuitka Studio** or its official installer:

1. **Do NOT disclose it publicly** in an issue, pull request, or discussion.
2. Please use GitHub's **Private Vulnerability Reporting** feature under the **Security** tab of this repository (`Security → Advisories → Report a vulnerability`).
3. Include as much detail as possible:
   - Affected release version and Windows version
   - Steps to reproduce the issue
   - Impact assessment and any supporting screenshots or logs (please redact any personal paths, passwords, or API keys)

You will receive an acknowledgment as soon as possible, and validated issues will be addressed in an upcoming release.
