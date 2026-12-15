# bWAPP OS Command Injection — VAPT

> Validate the weakness. Explain the impact. Fix the root cause.

A vulnerability assessment of the deliberately insecure bWAPP/Bee-box web application in a local virtual lab.

## Environment and tools

Kali Linux · Bee-box/bWAPP · VMware network · Nmap · Nikto · OWASP ZAP · Web browser

## Methodology

Reconnaissance → vulnerability scanning → controlled validation → reporting and remediation.

## Findings

- OS command injection was identified and validated in the training application.
- The assessment also documented outdated components, missing security headers, directory indexing and exposed management functionality.

## Impact

Unsafe handling of user input can allow unintended system command execution under the application's operating-system permissions.

## Remediation

Avoid invoking operating-system shells with untrusted input, prefer safe APIs, enforce allowlisted input validation, apply least privilege and update unsupported components.

## Scope

Intentionally vulnerable educational application. No third-party exploitation. This README summarizes the assessment report by Aashray Lath.
