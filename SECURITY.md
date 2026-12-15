# Security Policy

## Supported versions

| Version | Supported |
|:---|:---|
| 2.0.1 and later 2.x | ✅ |
| 2.0.0 | ⚠️ Affected by [GHSA-v9mj-444v-m3q4](https://github.com/nrhirani/node-qpdf/security/advisories/GHSA-v9mj-444v-m3q4). Upgrade to 2.0.1. |
| 1.x and earlier | ❌ |

Security fixes are released for the latest 2.x version only. Upgrading from 2.0.0 to 2.0.1 needs no code changes.

Versions before 2.0.0 are affected by a shell command injection vulnerability (passwords and file paths were passed to `/bin/sh` unescaped) and expose passwords in the process list. Please upgrade to 2.x; see [CHANGELOG.md](CHANGELOG.md) for migration notes.

## Known vulnerabilities

| Advisory | Severity | Affected | Fixed in |
|:---|:---|:---|:---|
| [GHSA-v9mj-444v-m3q4](https://github.com/nrhirani/node-qpdf/security/advisories/GHSA-v9mj-444v-m3q4): argument injection through file paths starting with `-` | Low | 2.0.0 | 2.0.1 |
| [GHSA-fpr8-4wvx-j9q3](https://github.com/advisories/GHSA-fpr8-4wvx-j9q3) ([CVE-2023-26155](https://nvd.nist.gov/vuln/detail/CVE-2023-26155)): command injection through file paths and passwords | High | 1.0.3 and earlier | 2.0.0 |

## Reporting a vulnerability

**Please do not report security vulnerabilities through public GitHub issues, discussions or pull requests.**

Instead, report them privately:

* Use GitHub's [private vulnerability reporting](https://github.com/nrhirani/node-qpdf/security/advisories/new), or
* Email **nrhirani@gmail.com** with "node-qpdf security" in the subject.

Please include:

* a description of the vulnerability and its impact
* steps or a minimal code sample to reproduce it
* the affected node-qpdf version, qpdf version, Node.js version and operating system
* any suggested fix, if you have one

You will receive an acknowledgement of your report, and we will keep you informed while the issue is investigated and fixed. Please give us a reasonable amount of time to release a fix before disclosing the vulnerability publicly. We are happy to credit you in the release notes unless you prefer to stay anonymous.

## Scope

This policy covers the node-qpdf package itself. Vulnerabilities in qpdf should be reported to the [qpdf project](https://github.com/qpdf/qpdf/security).

## Security design

For context on how node-qpdf handles passwords and processes, see the "Security notes" section of the [README](README.md#security-notes).
