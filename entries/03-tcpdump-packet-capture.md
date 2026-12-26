# Entry #3 — Capturing First Packets with tcpdump

- **Date:** July 25, 2024
- **Tool:** tcpdump (CLI packet analyzer)
- **5 W's:** N/A (tool-familiarization lab)

## Workflow & Flags Practiced
- Captured traffic from the command line and narrowed output with BPF filters.
- Example commands to verify against your lab: `tcpdump -i <iface> -n -c 50`, `tcpdump -r capture.pcap host <ip>`, `tcpdump -w out.pcap port 53`.

## Takeaways & Next Steps
- Double-check interface names, `-n` (numeric IPs), and quoting before running captures.
- Pair CLI captures with `-w` output files so you can pivot to deeper inspection without re-capturing.
