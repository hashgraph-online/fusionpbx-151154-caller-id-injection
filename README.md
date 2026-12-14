# CVE-2026-151154: FusionPBX fax hook trusts the caller ID name

Defensive companion to the HOL writeup: https://hol.org/blog/fusionpbx-151154-caller-id-injection

## Summary
FusionPBX through 5.6.5 builds a shell command in `hangup_rx.lua` (the inbound fax hangup hook) using the caller ID name presented on the call. The helper functions meant to protect that value only quote it when it contains whitespace or a quote character, so a name without those characters reaches the shell unprotected. VulnCheck published the record on December 14, 2026 and scored it 9.8 (CVSS).

## Affected
- Product: FusionPBX
- Versions: 5.6.5 and every earlier release
- Exposure: systems with an inbound fax destination that outside callers can dial

## Fix and mitigation
No tagged release carries the fix yet. The fix is on the FusionPBX master branch (commits 4236f9b4, 80a89904, c6aa5c89, dated November 1, 2026), which replaces the old helpers with a shell_quote() function that always quotes values. See [MITIGATION.md](MITIGATION.md).

## Detection
See [DETECTION.md](DETECTION.md).

## HOL Guard
HOL Guard is free and open source. It watches the agent and tool steps on a machine and can block a risky step before it runs, such as an agent being asked to run a shell command built from untrusted input. Download it at https://hol.org/guard/install and run `hol-guard doctor` to confirm the daemon is running.

## Sources
- HOL writeup: https://hol.org/blog/fusionpbx-151154-caller-id-injection
- GitHub advisory: https://github.com/advisories/GHSA-gc7j-46j3-fpg8
- CVE record: https://www.cve.org/CVERecord?id=CVE-2026-151154

This repository contains no exploit code.
