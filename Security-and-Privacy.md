# Security and privacy

- **Pairing** is deliberate and verified by both people; **transfers** are encrypted and need the receiver's
  acceptance. Neither makes the other device trustworthy.
- **Permissions** an extension declares are requests, not grants. You grant them per device and can revoke them.
- **Relay tokens** live in the system's secure storage, not in settings or command lines.
- **Local control** (the `peersus` command) is for your own user account; it is not a network API.
- No independent security audit has been completed. Do not use a development build as the only copy of important data.

## Reporting

Report a vulnerability privately: [Security → Report a vulnerability](https://github.com/axxa-dev/Peersus/security/advisories/new).
Use synthetic data. Never attach pairing invitations, device identities, relay tokens, private file names, file
contents or unredacted logs, in a report or in a public issue.

Full policy: [SECURITY.md](https://github.com/axxa-dev/Peersus/blob/main/SECURITY.md).
