# Ruta de aprendizaje

[Volver al portafolio](README.md)

**19 prácticas numeradas** · 8 con informe · 1 guía de entorno · 10 planificadas. El portafolio incluye además un caso complementario de persistencia SSH.

## Trabajo documentado

| N.º | Práctica | Resultado o alcance |
|---|---|---|
| 01 | [Entorno VirtualBox y Kali](01-laboratorio-virtual/README.md) | Guía de entorno con arranque y restauración de instantánea comprobados. |
| 09 | [MS17-010 en Windows](09-windows-ms17-010/README.md) | Impacto observado. Remediación pendiente de verificar. |
| 10 | [Análisis estático de Android](10-android-reversing/README.md) | Informe y capturas del análisis del APK. |
| 11 | [Seguridad web con OWASP Juice Shop](11-owasp-juice-shop/README.md) | Informe de hallazgos con evidencias de laboratorio. |
| 12 | [Operación de Apache](12-apache-vhost/README.md) | Despliegue documentado. Restauración en VM pendiente. |
| 13 | [TLS y Wireshark](13-apache-ssl-wireshark/README.md) | Evidencias comparables de tráfico HTTP y HTTPS. |
| 14 | [Active Directory](14-active-directory/README.md) | Dominio y sesiones verificados. Validación de GPO pendiente. |
| 16 | [Investigación SOC con Wazuh](16-siem-wazuh/README.md) | Alerta de Linux verificada. Ampliación a Windows pendiente. |
| 17 | [Permisos y privilegios en Linux](17-linux-privesc/README.md) | Evidencias de UID y EUID. Remediación pendiente de verificar. |

El [caso de persistencia SSH](casos/ssh-persistencia-linux/README.md) complementa la práctica 17. Hay evidencia de acceso por clave y queda por verificar la revocación.

## Guías por aplicar a casos existentes

Estas seis guías describen trabajo planificado. Se pueden usar para completar la evidencia del caso relacionado.

| N.º | Guía | Caso relacionado |
|---|---|---|
| 02 | [Terminal y permisos de Linux](guias/02-linux-cli-permisos/README.md) | [17 · Permisos y privilegios](17-linux-privesc/README.md) |
| 03 | [Redes y análisis de paquetes](guias/03-redes-wireshark-tcpdump/README.md) | [13 · TLS y Wireshark](13-apache-ssl-wireshark/README.md) |
| 04 | [Reconocimiento con Nmap](guias/04-nmap-reconocimiento/README.md) | [11 · Seguridad web](11-owasp-juice-shop/README.md) |
| 05 | [Firewall con iptables y UFW](guias/05-firewall-iptables-ufw/README.md) | [12 · Operación de Apache](12-apache-vhost/README.md) |
| 07 | [Criptografía con OpenSSL y GPG](guias/07-criptografia-openssl-gpg/README.md) | [13 · TLS y Wireshark](13-apache-ssl-wireshark/README.md) |
| 15 | [Ataque y defensa de Active Directory](guias/15-ad-ataque-defensa/README.md) | [14 · Active Directory](14-active-directory/README.md) |

## Proyectos planificados

| N.º | Tema | Nivel |
|---|---|---|
| 06 | Auditoría de contraseñas con Hashcat y John the Ripper | Intermedio |
| 08 | Evaluación de vulnerabilidades con OpenVAS | Intermedio-alto |
| 18 | Forense y respuesta a incidentes con Autopsy y Volatility | Avanzado |
| 19 | Detección de intrusiones con Suricata | Intermedio-alto |

## Próximas verificaciones SOC / Blue Team

1. [Wazuh en Windows](16-siem-wazuh/README.md#ampliación-pendiente--autenticación-de-windows). Correlacionar una alerta con el evento original de Windows.
2. [Auditoría y GPO](14-active-directory/GPO-VALIDACION.md). Confirmar en un cliente de prueba la política efectiva y el registro generado.
3. [Persistencia SSH](casos/ssh-persistencia-linux/README.md). Comprobar que la clave del escenario deja de autenticar tras revocarla y que el acceso autorizado sigue funcionando.
4. [Recuperación de Apache](12-apache-vhost/VALIDACION.md). Probar una restauración en una VM y verificar el inventario, la configuración y la respuesta del sitio.

Para cerrar una práctica, documentar el entorno y la fecha, enlazar la evidencia, explicar el resultado observado y registrar cualquier verificación pendiente.
