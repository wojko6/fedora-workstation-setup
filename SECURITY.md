# Security policy

Report suspected vulnerabilities privately to the repository owner.
Do not post credentials, private keys, raw logs, personal data or
exploit details in public issues. Existing project-specific security,
validation and recovery documentation remains authoritative for its scope.

Use least privilege, isolated test fixtures, input validation,
independent verification and a reviewed rollback plan before changes.
A passing documentation or CI check is not proof of runtime security.
Keep unresolved findings and untested cases explicit. Public disclosure,
privilege expansion, merging and deployment require separate review.

## Workstation scope

See [PROJECT-STATUS](PROJECT-STATUS.md) for accepted and untested states
and [disaster recovery](docs/DISASTER-RECOVERY.md) for recovery boundaries.
The Fedora 45/KDE clean-room restore remains HOLD; a local application
deployment is not approval of the repository installer or a wider rollout.
