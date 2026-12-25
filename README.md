# Task 3 — Secure Coding Review

## Overview

This project performs a source-code security review of
OWASP Juice Shop using static analysis and manual inspection.

## Objective

Identify security weaknesses in application code,
analyze dependency vulnerabilities, and recommend remediation.

## Target Application

- OWASP Juice Shop
- Node.js / Express / Angular
- Official Repository:
  https://github.com/juice-shop/juice-shop

## Tools Used

| Tool | Purpose |
|---|---|
| npm audit | Dependency analysis |
| Semgrep | Static security analysis |
| ESLint | Code quality and lint checks |
| Manual Review | Source-code investigation |

## Scan Results

| Tool | Result |
|---|---|
| npm audit | 40 reported vulnerabilities |
| Semgrep | 45 code findings |
| ESLint | See evidence/eslint_lint.txt |
| Manual Review | See detailed report |

## Project Structure

- evidence/ : Raw scan reports
- screenshots/ : Visual evidence
- README.md : Project documentation
- secure_coding_review.md : Detailed vulnerability report

## Security Practices Reviewed

- Input validation
- SQL parameterization
- Secure authentication
- Password hashing
- Secrets management
- Output encoding
- Path validation
- Access control

## Disclaimer

This review is conducted in a local Kali Linux lab
using the deliberately vulnerable OWASP Juice Shop application.

The findings are intended for educational purposes.

## Detailed Report

See secure_coding_review.md.
