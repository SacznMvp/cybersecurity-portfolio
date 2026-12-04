# Saúl Cabezas Guevara | Cybersecurity portfolio

**Junior SOC / Blue Team · Detection and triage · Networking · Windows and Linux**

[Español](README.md) · [Labs 01–19 (Spanish)](ROADMAP.md#prácticas-01-a-19) · [GitHub](https://github.com/SacznMvp) · [YouTube · SACZN Cybersecurity](https://www.youtube.com/@SACZNCybersecurity)

I am a cybersecurity student. At **SACZN Cybersecurity**, I document the tests I run in my lab, the evidence I collect, and the checks still to be done.

**20 case reports** · **1 lab setup guide** · **1 assessment guide**

## Featured SOC cases

| Case | Evidence to review | Report |
|---|---|---|
| [16 · Wazuh investigation](16-siem-wazuh/README.md) | Alert 5402 was matched to the Linux source log and the indexed event. | [PDF](16-siem-wazuh/informe-practica16.pdf) |
| [19 · Intrusion detection with Suricata](19-suricata/README.en.md) | IDS alert matched to a TCP flow and its HTTP request. | [PDF](19-suricata/informe-deteccion-suricata.pdf) |
| [15 · Detecting Kerberos ticket requests](guias/15-ad-ataque-defensa/README.en.md) | Event 4769 reviewed on the domain controller. | [PDF](guias/15-ad-ataque-defensa/informe-deteccion-kerberos.pdf) |
| [18 · Windows memory forensics](18-forense-memoria/README.en.md) | Image integrity, Windows identification and one of three artifacts recovered with Volatility. | [PDF](18-forense-memoria/informe-forense-memoria.pdf) |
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
| [06 · Password auditing](06-auditoria-contrasenas/README.en.md) | One weak password recovered from three lab accounts. | [PDF](06-auditoria-contrasenas/informe-auditoria-contrasenas.pdf) |
| [10 · Android static analysis](10-android-reversing/README.md) | Review of the APK, its resources and the login activity code. | [PDF](10-android-reversing/informe-practica10.pdf) |
| [Investigating administrative accounts on Windows](casos/persistencia-cuentas-windows/README.en.md) | Local Administrators membership observed. Independent logon and revocation testing are pending. | [PDF](casos/persistencia-cuentas-windows/informe-cuentas-administrativas-windows.pdf) |
| [Lab security assessment summary](casos/auditoria-laboratorio/README.en.md) | Remediation and verification priorities for findings on legacy Linux and Windows lab hosts. | [PDF](casos/auditoria-laboratorio/informe-auditoria-laboratorio.pdf) |

PDF reports are in Spanish.

## Supporting guides with a report

Shorter labs, each with its own PDF report, meant to reinforce a fundamental that already appears in a larger case.

| Guide | What it shows | Report |
|---|---|---|
| [02 · Linux terminal and permissions](guias/02-linux-cli-permisos/README.md) | The test documents the effective identity observed with an unsafe SUID permission. | [PDF](guias/02-linux-cli-permisos/informe-practica02.pdf) |
| [03 · Networking and packet analysis](guias/03-redes-wireshark-tcpdump/README.md) | Side-by-side capture of plaintext HTTP versus encrypted TLS traffic, plus a DNS query. | [PDF](guias/03-redes-wireshark-tcpdump/informe-practica03.pdf) |
| [04 · Nmap reconnaissance](guias/04-nmap-reconocimiento/README.md) | Version detection and default scripts against own services, verified after stopping them. | [PDF](guias/04-nmap-reconocimiento/informe-practica04.pdf) |
| [05 · Firewall with iptables and ufw](guias/05-firewall-iptables-ufw/README.md) | A port goes from open to filtered after a rule is applied, and answers again once it's removed. | [PDF](guias/05-firewall-iptables-ufw/informe-practica05.pdf) |
| [07 · Cryptography with OpenSSL and GPG](guias/07-criptografia-openssl-gpg/README.md) | A digital signature goes from valid to invalid after a single line is changed in the signed file. | [PDF](guias/07-criptografia-openssl-gpg/informe-practica07.pdf) |

These five labs were documented from the terminal of a cloud-hosted Ubuntu container. Each report identifies the available excerpts and the evidence to collect on a rerun.

## Python tools

- [Apache log analyzer](tools/apache-log-analyzer/README.md). Summarizes logs offline and exports JSON or CSV. Includes sample data and automated tests.
- [Apache configuration and content backup](tools/apache-backup/README.md). Creates an archive with an inventory and file hashes. VM recovery validation is pending.

## Lab setup and learning roadmap

- [01 · VirtualBox and Kali](01-laboratorio-virtual/README.md). Lab setup and snapshot recovery test.
- [08 · OpenVAS assessment scope](08-openvas/README.en.md). Guide for the planned assessment.
- [Learning roadmap (Spanish)](ROADMAP.md). Status of all 19 numbered labs and the defensive checks still to be done.

All documented tests took place in lab environments. Content is licensed under [MIT](LICENSE).
