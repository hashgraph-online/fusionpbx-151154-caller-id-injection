# Detection for CVE-2026-151154

- Review FreeSWITCH logs around past inbound fax calls for caller ID names containing shell punctuation such as semicolons, pipes, backticks or dollar signs.
- Check what the FreeSWITCH service account has run since inbound fax destinations were exposed.
- The flaw needs no login, so there is no failed-login trail. The caller ID name in the call record is the trace.
- Confirm whether `hangup_rx.lua` and `hangup_tx.lua` on your system match the patched master versions.

Full context: https://hol.org/blog/fusionpbx-151154-caller-id-injection
