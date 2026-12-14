# Security policy

DigIdentity Platform is experimental and has no supported production release or security certification at this time.

## Reporting a vulnerability

Use the repository's [Security tab](https://github.com/Bleiz82/digidentity-platform/security) and private vulnerability reporting if available. If private reporting is unavailable, contact the maintainer privately via the GitHub profile before sharing technical details. Do not open a public issue containing exploit details, credentials, personal information or customer data.

Include the affected commit, a minimal synthetic reproduction, impact, and suggested mitigation if known. Do not test against systems or accounts without authorization.

## Testing expectations

Review tenant isolation and authorization, validate external tool inputs, and keep real service credentials out of fixtures and CI logs. Test with disposable accounts and synthetic data. Report mock, sandbox and live checks separately.

The existence of a policy, automated test or CI badge does not constitute a security audit. Production suitability must be assessed separately for each deployment.
