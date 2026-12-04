# Saúl Cabezas Guevara | Portafolio de ciberseguridad

**SOC / Blue Team junior · Detección y triaje · Redes · Windows y Linux**

[English](README.en.md) · [Prácticas 01–19](ROADMAP.md#prácticas-01-a-19) · [GitHub](https://github.com/SacznMvp) · [YouTube · SACZN Cybersecurity](https://www.youtube.com/@SACZNCybersecurity)

Soy estudiante de ciberseguridad. En **SACZN Cybersecurity** documento las pruebas que hago en laboratorio, la evidencia que obtengo y qué queda por validar.

**20 casos con informe** · **1 guía de entorno** · **1 guía de evaluación**

## Casos destacados para SOC

| Caso | Evidencia que puedes revisar | Informe |
|---|---|---|
| [16 · Investigación SOC con Wazuh](16-siem-wazuh/README.md) | La alerta 5402 se contrastó con el registro de Linux y el documento indexado. | [PDF](16-siem-wazuh/informe-practica16.pdf) |
| [19 · Detección con Suricata](19-suricata/README.md) | Alerta IDS vinculada a un flujo TCP y su petición HTTP. | [PDF](19-suricata/informe-deteccion-suricata.pdf) |
| [15 · Detección de solicitudes Kerberos](guias/15-ad-ataque-defensa/README.md) | Evento 4769 analizado en el controlador de dominio. | [PDF](guias/15-ad-ataque-defensa/informe-deteccion-kerberos.pdf) |
| [18 · Análisis forense de memoria](18-forense-memoria/README.md) | Integridad del volcado, identificación de Windows y una de tres pistas resuelta con Volatility. | [PDF](18-forense-memoria/informe-forense-memoria.pdf) |
| [13 · TLS y Wireshark](13-apache-ssl-wireshark/README.md) | Capturas comparables de HTTP y HTTPS para identificar qué deja de verse al usar TLS. | [PDF](13-apache-ssl-wireshark/informe-practica13.pdf) |
| [Persistencia SSH en Linux](casos/ssh-persistencia-linux/README.md) | Una sesión nueva por clave confirmó UID 0. La revocación queda por verificar. | [PDF](casos/ssh-persistencia-linux/informe-persistencia-ssh-linux.pdf) |

## Más informes

| Caso | Evidencia que puedes revisar | Informe |
|---|---|---|
| [14 · Active Directory](14-active-directory/README.md) | Dominio, DNS y sesiones verificados. La validación de GPO sigue pendiente. | [PDF](14-active-directory/informe-practica14.pdf) |
| [17 · Permisos y privilegios en Linux](17-linux-privesc/README.md) | Las evidencias de UID y EUID distinguen la identidad real de los permisos efectivos. | [PDF](17-linux-privesc/informe-escalada-linux.pdf) |
| [09 · MS17-010 en Windows](09-windows-ms17-010/README.md) | Se comprobó la ejecución como SYSTEM en un servidor heredado. | [PDF](09-windows-ms17-010/informe-windows-ms17-010.pdf) |
| [12 · Operación de Apache](12-apache-vhost/README.md) | Despliegue documentado. La restauración en una máquina virtual sigue pendiente. | [PDF](12-apache-vhost/informe-practica12.pdf) |
| [11 · Seguridad web con OWASP Juice Shop](11-owasp-juice-shop/README.md) | Hallazgos de seguridad web documentados con evidencias del laboratorio. | [PDF](11-owasp-juice-shop/informe-practica11.pdf) |
| [06 · Auditoría de contraseñas](06-auditoria-contrasenas/README.md) | Una credencial débil recuperada entre tres cuentas de laboratorio. | [PDF](06-auditoria-contrasenas/informe-auditoria-contrasenas.pdf) |
| [10 · Análisis estático de Android](10-android-reversing/README.md) | Revisión del APK, sus recursos y el código de la actividad de inicio de sesión. | [PDF](10-android-reversing/informe-practica10.pdf) |
| [Persistencia por cuentas en Windows](casos/persistencia-cuentas-windows/README.md) | Se comprobó la pertenencia a Administrators. Quedan por probar el inicio de sesión y la revocación. | [PDF](casos/persistencia-cuentas-windows/informe-cuentas-administrativas-windows.pdf) |
| [Resumen de auditoría de laboratorio](casos/auditoria-laboratorio/README.md) | Prioriza la corrección y verificación de hallazgos en Linux y Windows heredados. | [PDF](casos/auditoria-laboratorio/informe-auditoria-laboratorio.pdf) |

## Guías complementarias con informe

Prácticas más cortas, cada una con su propio informe en PDF, pensadas para reforzar un fundamento que ya aparece en un caso más grande.

| Guía | Qué demuestra | Informe |
|---|---|---|
| [02 · Terminal y permisos de Linux](guias/02-linux-cli-permisos/README.md) | La prueba documenta la identidad efectiva que resulta de un permiso SUID inseguro. | [PDF](guias/02-linux-cli-permisos/informe-practica02.pdf) |
| [03 · Redes y análisis de paquetes](guias/03-redes-wireshark-tcpdump/README.md) | Captura comparable de HTTP en claro frente a tráfico TLS cifrado, más una consulta DNS. | [PDF](guias/03-redes-wireshark-tcpdump/informe-practica03.pdf) |
| [04 · Reconocimiento con Nmap](guias/04-nmap-reconocimiento/README.md) | Detección de versión y scripts por defecto sobre servicios propios, verificada al apagarlos. | [PDF](guias/04-nmap-reconocimiento/informe-practica04.pdf) |
| [05 · Firewall con iptables y ufw](guias/05-firewall-iptables-ufw/README.md) | Un puerto pasa de abierto a filtrado al aplicar una regla, y vuelve a responder al revertirla. | [PDF](guias/05-firewall-iptables-ufw/informe-practica05.pdf) |
| [07 · Criptografía con OpenSSL y GPG](guias/07-criptografia-openssl-gpg/README.md) | Una firma digital pasa de válida a inválida al modificar una sola línea del archivo firmado. | [PDF](guias/07-criptografia-openssl-gpg/informe-practica07.pdf) |

Estas cinco prácticas se documentaron desde la terminal de un contenedor Ubuntu en la nube. Cada informe identifica los extractos disponibles y qué evidencia conviene guardar en una nueva ejecución.

## Herramientas Python

- [Analizador de logs de Apache](tools/apache-log-analyzer/README.md). Resume registros offline con salidas JSON y CSV. Incluye datos de ejemplo y pruebas automatizadas.
- [Copia de configuración y contenido de Apache](tools/apache-backup/README.md). Genera un archivo con inventario y hashes. La restauración en una máquina virtual sigue pendiente.

## Entorno y ruta de aprendizaje

- [01 · VirtualBox y Kali](01-laboratorio-virtual/README.md). Configuración del entorno y prueba de recuperación de una instantánea.
- [08 · Alcance de OpenVAS](08-openvas/README.md). Guía para la evaluación pendiente.
- [Ruta de aprendizaje](ROADMAP.md). Las 19 prácticas numeradas, su estado y las comprobaciones defensivas pendientes.

Todas las pruebas documentadas se realizaron en entornos de laboratorio. Contenido bajo licencia [MIT](LICENSE).
