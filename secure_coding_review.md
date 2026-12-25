# Secure Coding Review
## OWASP Juice Shop

## 1. Project Information

- Application: OWASP Juice Shop
- Version: 20.4.0-SNAPSHOT (verify locally)
- Language: JavaScript / TypeScript
- Environment: Kali Linux / VirtualBox
- Review Type: Static Analysis + Manual Review

## 2. Tools Used

| Tool | Purpose |
|---|---|
| npm audit | Dependency vulnerability analysis |
| Semgrep | OWASP-based source-code analysis |
| ESLint | JavaScript/TypeScript code analysis |
| Manual Review | Validation of detected security issues |

## 3. Automated Scan Summary

### npm audit

- Total reported vulnerabilities: 40
- Critical: 6
- High: 13
- Moderate: 19
- Low: 2

### Semgrep

- Findings: 45
- Rules executed: 180
- Targets scanned: 1218
- Parsed lines: approximately 99.9%

### ESLint

- Result: Update after running npm run lint.
- Report: evidence/eslint_lint.txt

## 4. Vulnerability Findings

### F01 - SQL Injection in Login

- File: routes/login.ts
- Line: 34
- Tool: Semgrep + Manual Review
- Severity: High (provisional)
- Status: Insecure query construction observed

Description:
User-controlled email input is directly interpolated into an SQL query.

Risk:
An attacker may manipulate the SQL statement and potentially
interfere with authentication or retrieve unauthorized data.

Recommendation:
Use parameterized SQL queries with Sequelize replacements.

### F02 - SQL Injection in Product Search

- File: routes/search.ts
- Line: 23
- Tool: Semgrep + Manual Review
- Severity: High (provisional)

Description:
The search criteria is directly inserted into an SQL query.

Risk:
Manipulated input could alter the database query.

Recommendation:
Use parameterized SQL queries.

### F03 - Unsafe JavaScript eval()

- File: routes/userProfile.ts
- Line: 65
- Tool: Semgrep + Manual Review
- Severity: High (conditional)

Description:
The application executes dynamically evaluated JavaScript
using eval() when the relevant challenge condition is enabled.

Risk:
Untrusted input may execute unintended JavaScript.

Recommendation:
Remove eval() and handle usernames as plain text.

### F04 - Hardcoded RSA Private Key

- File: lib/insecurity.ts
- Line: 21
- Tool: Semgrep + Manual Review
- Severity: High (provisional)

Description:
A private RSA signing key is embedded in the source code.

Risk:
Anyone obtaining the source could obtain the key and potentially
forge tokens if the corresponding signing/verification setup is active.

Recommendation:
Use securely stored private keys and rotate exposed keys.

### F05 - Hardcoded HMAC Secret

- File: lib/insecurity.ts
- Line: 42
- Tool: Manual Review
- Severity: High (provisional)

Description:
The HMAC helper uses a secret embedded in source code.

Risk:
Source-code exposure reveals the secret used by this helper.

Recommendation:
Load the secret from protected configuration or a secret manager.

### F06 - Weak MD5 Hashing

- File: lib/insecurity.ts
- Line: 41
- Tool: Manual Review
- Severity: Medium/High (provisional)

Description:
The application uses MD5 as a hashing function.

Risk:
MD5 is unsuitable for password storage because it is too fast
and does not provide the protections of adaptive password hashing.

Recommendation:
Use Argon2id, scrypt, or an appropriately configured bcrypt
implementation if this function is used for password storage.

### F07 - Directory Listing

- File: server.ts
- Lines: 294, 302, 306
- Tool: Semgrep + Manual Review
- Severity: Medium (provisional)

Description:
Directory browsing is enabled for several application directories.

Risk:
Sensitive information may be disclosed if files are accessible
without appropriate authorization.

Recommendation:
Disable browsing of sensitive directories and restrict
file access to explicitly authorized resources.

## 5. Additional Investigation

- Path traversal: pending validation.
- Open redirect: pending allowlist verification.
- Quarantine file access: pending validation.
- Password storage: pending usage verification.

## 6. General Secure Coding Recommendations

1. Validate all user input.
2. Use parameterized SQL queries.
3. Avoid eval() for untrusted input.
4. Securely manage secrets.
5. Use strong password hashing.
6. Prevent unauthorized directory browsing.
7. Validate canonical file paths.
8. Restrict external redirects using a trusted allowlist.

## 7. Scan Limitations

- Semgrep reported timeout errors for some files.
- Two files larger than 1 MB were skipped.
- Some files were ignored by Semgrep configuration.
- The scan covered Git-tracked files.
- Static analysis findings require manual verification.
- Juice Shop contains deliberately vulnerable challenge code.

## 8. Conclusion

The review identified potentially insecure source-code patterns
and third-party dependency vulnerabilities.

Static analysis was performed using Semgrep and npm audit.
Manual code inspection was used to investigate the detected issues.

Remediation recommendations were prepared to demonstrate
secure coding practices.
