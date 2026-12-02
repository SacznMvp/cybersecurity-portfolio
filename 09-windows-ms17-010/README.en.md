# MS17-010 assessment on legacy Windows

**Author:** Saúl Cabezas Guevara (SacznMvp) · **Status:** lab documented; remediation and retest pending.

[Portfolio](../README.en.md) · [Español](README.md) · [PDF report in Spanish · 4 pages](informe-windows-ms17-010.pdf)

## Observed outcome

The isolated lab on Windows Server 2003 SP2 (x86) confirmed remote execution as SYSTEM. A separate service launch did not produce an interactive session. An unquoted service path and the machine-level AlwaysInstallElevated setting were observed. Escalation from a standard account through those settings remains unverified.

## Defensive validation to perform

Isolate or retire unsupported hosts. On supported systems, verify patch status, SMBv1 removal and port 445 restrictions. Review service permissions and installer policy, and record a post-change validation.

## Evidence

![Cropped lab output confirming the observed session identity](assets/evidencia.png)
