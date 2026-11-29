# Phishing analysis checklist

Work through this list for every suspicious message. Use an isolated viewer or sandbox; do not open attachments or click links on a general-purpose workstation.

## Headers

- [ ] From, Return-Path and Reply-To — display name versus SMTP mailbox, and whether Reply-To diverges
- [ ] Received chain — first external hop, expected infrastructure versus an unusual relay
- [ ] Message-ID and Date — format and timezone consistent with the claimed sender
- [ ] X-headers — mail gateway, authentication results, and any internal vs external markers

## SPF, DKIM and DMARC

- [ ] **SPF** — `pass`, `fail`, `softfail` or `none` for the MAIL FROM / Return-Path domain, and whether the sending IP is authorised
- [ ] **DKIM** — valid signature, signing domain, and whether the `d=` domain aligns with From
- [ ] **DMARC** — `pass` or `fail`, alignment mode (`r` / `s`), and the published policy (`none` / `quarantine` / `reject`)
- [ ] Identifier alignment — SPF or DKIM aligned with the From domain as DMARC requires
- [ ] Lookalike or newly observed domains — typo-squatting, extra TLDs, or punycode

Record the Authentication-Results (or equivalent) header verbatim in the ticket.

## URLs

- [ ] Extract every URL from the body, headers and any QR or rewritten link
- [ ] Expand redirects without visiting the final site from a personal browser
- [ ] Submit the URL to [URLScan](https://urlscan.io/) and keep the scan result link
- [ ] Note the landing domain, registrar/age if shown, HTTP status, and any credential or download lure

## Attachments

- [ ] Record file name, type, size and hashes (MD5, SHA-1, SHA-256)
- [ ] Inspect the file in a sandbox or isolated host if analysis requires opening it
- [ ] Enrich hashes and related IPs or domains with `scripts/ioc_enrich.py`
- [ ] If the user opened or ran the file, continue with the malware execution playbook (T1204.002)

## PhishTool

- [ ] Load the raw message into [PhishTool](https://www.phishtool.com/)
- [ ] Compare PhishTool header and intel output with the manual SPF/DKIM/DMARC review
- [ ] Capture screenshots or exported findings for the incident report

## Response

- [ ] Classification (true positive / false positive) and severity
- [ ] Containment — quarantine the message, block sender / URL / hash, reset credentials if they may have been entered
- [ ] Recommendations for the user and for mail controls
- [ ] Write the incident report using [templates/incident-report.md](../templates/incident-report.md)
