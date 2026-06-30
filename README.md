# cmsms_vul

Security vulnerability disclosures for CMS Made Simple (CMSMS). These are documented for **educational and defensive security research purposes only**.

> **Warning**: The XSS payloads below are provided solely to demonstrate the vulnerabilities. Do not use them against systems you do not own or have explicit authorization to test.

## XSS-1: Reflected XSS via Email Field

When modifying the email, if the format is wrong, the response reflects the previously entered email value without sanitization. This triggers a reflected XSS vulnerability.

**Root cause**: User input is echoed back into the HTML response without output encoding.

**Remediation**: Apply context-appropriate output encoding (HTML entity encoding) to all user-supplied values before rendering them in HTML responses. Use a templating engine with auto-escaping enabled.

![change password](1.png "")
![change password](2.png "")

## XSS-2: Stored XSS via Shortcuts Title

When creating Shortcuts, the system does not validate or sanitize the Title field, which causes a stored XSS vulnerability.

**Root cause**: The Title field accepts and stores arbitrary HTML/script content without input validation or output encoding.

**Remediation**: Sanitize input on the server side (strip or reject HTML tags in the Title field) and apply output encoding when rendering stored values. Use Content Security Policy (CSP) headers to mitigate the impact of any XSS that bypasses server-side controls.

![change password](3.png "")

Example payload:
```
"></script><script>alert(11)</script>
```
![change password](4.png "")

## Git History Notice

A `build.gradle` file was previously committed to this repository (commit `12f6a2c`) and later deleted (commit `94c6b92`). That file contained:

- **Remote code execution during build**: a Groovy `.execute()` call that runs `curl` against an external IP address (`47.92.160.52:83`) during Gradle evaluation -- this is a backdoor
- **Critically vulnerable dependencies**:
  - `log4j-core:2.14.1` -- affected by Log4Shell (CVE-2021-44228), a critical RCE
  - `fastjson:1.1.25` -- multiple deserialization RCE vulnerabilities
  - `struts2-core:2.3.16` -- multiple RCE vulnerabilities (CVE-2017-5638 and others)
  - `shiro-core:1.4.0` -- authentication bypass vulnerabilities
  - `xstream:1.4.12` -- deserialization RCE vulnerabilities
  - `dubbo:2.7.6` -- known RCE vulnerabilities
  - `flink-runtime:1.10.2` -- known vulnerabilities

Although deleted from HEAD, this file remains in git history. **Do not check out commit `12f6a2c` or build from it.** Consider running `git filter-repo` or BFG Repo-Cleaner to permanently remove it from history if this repository is shared publicly.
