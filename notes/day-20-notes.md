# Day 20 Notes: Nmap and port knocking

## Quick reference

`nmap TARGET` performs common TCP discovery; `nmap -p- TARGET` checks all TCP ports; `nmap -sV -p PORT TARGET` probes a service. Use only with permission. Port knocking is not authentication and should not replace firewall policy or strong access controls.

## Review checklist

- What evidence supports the finding?
- What is the root cause or permission boundary involved?
- Which defensive control would prevent or detect the behaviour?
- What must be documented before closing the investigation?

## Safety reminder

Use commands and techniques only in the TryHackMe lab or another explicitly authorised environment. Verify syntax and current platform behaviour before applying them elsewhere.
