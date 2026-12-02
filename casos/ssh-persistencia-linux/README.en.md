# Investigating SSH persistence on Linux

**Author:** Saúl Cabezas Guevara (SacznMvp) · **Status:** lab documented; remediation and retest pending.

[Portfolio](../../README.en.md) · [Español](README.md) · [PDF report in Spanish · 4 pages](informe-persistencia-ssh-linux.pdf)

## Observed outcome

In the isolated Metasploitable 2 lab, a fresh SSH session authenticated with the test key and returned UID 0. Reboot, password-change survival and removal of the test key remain unverified in the source evidence. Cron and startup services were discussed as other mechanisms.

## Defensive validation to perform

Preserve authentication logs and key-file metadata. Correlate the timestamp, account, source and available fingerprint with the approved key inventory. Revoke the lab key, verify it can no longer authenticate and confirm that legitimate administrative access remains available.

## Evidence

![Cropped lab output confirming the observed session identity](assets/evidencia.png)
