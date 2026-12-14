# Mitigation for CVE-2026-151154

1. Pull the patched `hangup_rx.lua` and `hangup_tx.lua` from the FusionPBX master branch, or apply the three November 1, 2026 commits (4236f9b4, 80a89904, c6aa5c89). A version check will still report 5.6.5 because no release carries the fix. The patched script defines `shell_quote()` where the old one defined `quote()`.
2. Until the patched scripts are in place, take inbound fax destinations offline or restrict which networks can reach them.
3. Watch the FusionPBX project for a tagged release that includes the fix, then upgrade.

Full context: https://hol.org/blog/fusionpbx-151154-caller-id-injection
