# Entry #2 — Analyzing a Packet Capture File (Wireshark)

- **Date:** July 25, 2024
- **Tool:** Wireshark (GUI protocol analyzer)
- **5 W's:** N/A (tool-familiarization lab)

## Workflow & Filters Practiced
- Inspected packet headers, TCP/UDP streams, and protocol hierarchies.
- Example display filters to document from your session: `http`, `dns`, `ip.addr == <target>`, `tcp.flags.reset == 1`.

## Takeaways & Next Steps
- Start with conversation statistics and protocol breakdowns before reading individual payloads.
- Save a short triage checklist: verify DNS anomalies, unexpected external IPs, and cleartext credentials.
