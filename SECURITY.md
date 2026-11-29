# Security policy

Arianna Lab is in formation. Experimental software is not validated for clinical use.

## Report a vulnerability

Use GitHub private vulnerability reporting if enabled on the affected repository. Otherwise contact an organization owner privately through a verified existing channel. Do not post exploit details, credentials or patient data in public issues.

Provide affected version, minimal synthetic reproduction, impact and suggested mitigation. Do not access other people's data or test production systems without authorization. No response-time guarantee is made during bootstrap.

## Development baseline

- Synthetic data only in public repositories, tests and examples.
- Least privilege, isolated environments and secret rotation.
- Threat modelling, dependency review, authorization tests and auditability.
- Treat prompts, embeddings, logs, caches and derived data as potentially sensitive.
- AI-bound payloads must pass a mandatory minimization and de-identification boundary after retrieval; fail closed on unavailable or failed checks.
- Pseudonymization is not guaranteed anonymity. No direct model access to original records.
- Review outputs before persistence; preserve source provenance and uncertainty.

If exposure is suspected, contain access, preserve appropriate evidence securely, assess impact and seek qualified incident and legal review. Never publish sensitive incident material.

Supported versions, reporting contacts and incident ownership must be defined by each software repository before external deployment.
