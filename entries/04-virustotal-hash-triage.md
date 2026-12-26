# Entry #4 — Suspicious File Hash Investigation

- **Date:** July 27, 2024
- **Lifecycle Phase:** Detection & Analysis (SOC alert triage)
- **Tool:** VirusTotal

## 5 W's
- **Who:** Unknown threat actor
- **What:** Malicious email attachment flagged by IDS
- **Where:** Employee workstation (financial services scenario)
- **When:** 1:20 p.m. alert (lab scenario)
- **Why:** Attachment downloaded and executed following phishing delivery

## Indicator
- **SHA-256:** `54e6ea47eb04634d3e87fd7787e2136ccfbcc80ade34f246a12cf93bab527f6b`

## Triage & Containment Playbook
1. **Isolate & preserve:** Quarantine the host, collect volatile artifacts, and preserve email headers.
2. **Hunt:** Search mail logs, EDR, and proxies for the SHA-256 hash, sender, and callback domains.
3. **Eradicate & block:** Block hash/domain/sender at gateways; reset exposed credentials and re-image if execution is confirmed.
4. **Educate:** Run targeted phishing simulations covering macro/archive attachments.
