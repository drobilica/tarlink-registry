# Security policy

Use GitHub private vulnerability reporting or a private security advisory.
Include the affected manifest, impact, reproduction steps and any proposed
mitigation. Keep suspected vulnerabilities out of public issues.

Report substituted artifacts or digests, unofficial sources, verification
or parser discrepancies, unsafe executable paths, architecture mismatches
and attempts to introduce command execution.

TarLink verifies each download against the registry digest before extraction.
A matching digest establishes that the bytes match the registry entry. It
cannot authenticate the publisher or protect against changes to the registry
itself. Each release can list multiple platforms, each with its own artifact
and digest. TarLink requires an exact platform match.
