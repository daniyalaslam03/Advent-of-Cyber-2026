# Day 17 Notes: File forensics

## Quick reference

Use `file` to identify formats, `xxd` to inspect bytes, `exiftool` for metadata, `strings` for printable content, and `binwalk` to locate embedded data. Preserve originals, hash evidence, work on copies, and corroborate metadata.

## Review checklist

- What evidence supports the finding?
- What is the root cause or permission boundary involved?
- Which defensive control would prevent or detect the behaviour?
- What must be documented before closing the investigation?

## Safety reminder

Use commands and techniques only in the TryHackMe lab or another explicitly authorised environment. Verify syntax and current platform behaviour before applying them elsewhere.
