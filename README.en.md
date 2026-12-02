# Saúl Cabezas Guevara | Cybersecurity portfolio

**Junior SOC / Blue Team · Detection and triage · Networking · Windows and Linux**

[Español](README.md) · [Labs 01–19 (Spanish)](ROADMAP.md#prácticas-01-a-19) · [GitHub](https://github.com/SacznMvp) · [YouTube · SACZN Cybersecurity](https://www.youtube.com/@SACZNCybersecurity)

I am a cybersecurity student. At **SACZN Cybersecurity**, I document the tests I run in my lab, the evidence I collect, and the checks still to be done.

**9 case reports** · **1 lab setup guide**

## Featured SOC cases

| Case | Evidence to review | Report |
|---|---|---|
| [16 · Wazuh investigation](16-siem-wazuh/README.md) | Alert 5402 was matched to the Linux source log and the indexed event. | [PDF](16-siem-wazuh/informe-practica16.pdf) |
| [13 · TLS and Wireshark](13-apache-ssl-wireshark/README.md) | Comparable HTTP and HTTPS captures show what traffic remains visible with TLS. | [PDF](13-apache-ssl-wireshark/informe-practica13.pdf) |
| [SSH persistence on Linux](casos/ssh-persistencia-linux/README.en.md) | A fresh key-based session confirmed UID 0. Revocation verification is pending. | [PDF](casos/ssh-persistencia-linux/informe-persistencia-ssh-linux.pdf) |

## More reports

| Case | Evidence to review | Report |
|---|---|---|
| [14 · Active Directory](14-active-directory/README.md) | Domain, DNS and logons verified. GPO validation is pending. | [PDF](14-active-directory/informe-practica14.pdf) |
| [17 · Linux permissions and privileges](17-linux-privesc/README.md) | UID and EUID evidence distinguishes real identity from effective privileges. | [PDF](17-linux-privesc/informe-escalada-linux.pdf) |
| [09 · MS17-010 on Windows](09-windows-ms17-010/README.en.md) | Execution as SYSTEM was verified on a legacy server. | [PDF](09-windows-ms17-010/informe-windows-ms17-010.pdf) |
| [12 · Apache operations](12-apache-vhost/README.md) | The deployment is documented. Recovery in a VM is pending. | [PDF](12-apache-vhost/informe-practica12.pdf) |
| [11 · OWASP Juice Shop web security](11-owasp-juice-shop/README.md) | Web security findings documented with lab evidence. | [PDF](11-owasp-juice-shop/informe-practica11.pdf) |
| [10 · Android static analysis](10-android-reversing/README.md) | Review of the APK, its resources and the login activity code. | [PDF](10-android-reversing/informe-practica10.pdf) |

PDF reports are in Spanish.

## Python tools

- [Apache log analyzer](tools/apache-log-analyzer/README.md). Summarizes logs offline and exports JSON or CSV. Includes sample data and automated tests.
- [Apache configuration and content backup](tools/apache-backup/README.md). Creates an archive with an inventory and file hashes. VM recovery validation is pending.

## Lab setup and learning roadmap

- [01 · VirtualBox and Kali](01-laboratorio-virtual/README.md). Lab setup and snapshot recovery test.
- [Learning roadmap (Spanish)](ROADMAP.md). Status of all 19 numbered labs and the defensive checks still to be done.

All documented tests took place in lab environments. Content is licensed under [MIT](LICENSE).
