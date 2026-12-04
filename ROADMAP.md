# Ruta de aprendizaje

[Volver al portafolio](README.md)

**19 prácticas numeradas** · 17 con informe · 1 guía de entorno · 1 guía de alcance pendiente de ejecución. El portafolio incluye además tres casos complementarios.

## Prácticas 01 a 19

La tabla reúne las 19 prácticas. En [guias/](guias/README.md) están los informes de fundamentos y el caso de detección de Active Directory.

| N.º | Práctica | Estado | Evidencia o siguiente paso |
|---|---|---|---|
| 01 | [Entorno VirtualBox y Kali](01-laboratorio-virtual/README.md) | Guía de entorno | Guía de entorno con arranque y restauración de instantánea comprobados. |
| 02 | [Terminal y permisos de Linux](guias/02-linux-cli-permisos/README.md) | Con informe | Prueba de identidad efectiva con un permiso SUID inseguro. Complementa [17 · Permisos y privilegios](17-linux-privesc/README.md). |
| 03 | [Redes y análisis de paquetes](guias/03-redes-wireshark-tcpdump/README.md) | Con informe | Extractos de tcpdump con TCP, HTTP en claro, TLS y DNS. Complementa [13 · TLS y Wireshark](13-apache-ssl-wireshark/README.md). |
| 04 | [Reconocimiento con Nmap](guias/04-nmap-reconocimiento/README.md) | Con informe | Detección de versión y verificación tras detener los servicios. Complementa [11 · Seguridad web](11-owasp-juice-shop/README.md). |
| 05 | [Firewall con iptables y UFW](guias/05-firewall-iptables-ufw/README.md) | Con informe | Puerto bloqueado y reabierto, verificado con Nmap y curl. Complementa [12 · Operación de Apache](12-apache-vhost/README.md). |
| 06 | [Auditoría de contraseñas](06-auditoria-contrasenas/README.md) | Con informe | Una recuperación sobre tres cuentas de laboratorio. Remediación pendiente. |
| 07 | [Criptografía con OpenSSL y GPG](guias/07-criptografia-openssl-gpg/README.md) | Con informe | Hashing, cifrado AES y una firma GPG que se invalida al modificar el archivo. Complementa [13 · TLS y Wireshark](13-apache-ssl-wireshark/README.md). |
| 08 | [Evaluación de vulnerabilidades con OpenVAS](08-openvas/README.md) | Guía pendiente | Alcance documentado. Pendientes el escaneo, la validación y el reescaneo. |
| 09 | [MS17-010 en Windows](09-windows-ms17-010/README.md) | Con informe | Impacto observado. Remediación pendiente de verificar. |
| 10 | [Análisis estático de Android](10-android-reversing/README.md) | Con informe | Informe y capturas del análisis del APK. |
| 11 | [Seguridad web con OWASP Juice Shop](11-owasp-juice-shop/README.md) | Con informe | Informe de hallazgos con evidencias de laboratorio. |
| 12 | [Operación de Apache](12-apache-vhost/README.md) | Con informe | Despliegue documentado. Restauración en VM pendiente. |
| 13 | [TLS y Wireshark](13-apache-ssl-wireshark/README.md) | Con informe | Evidencias comparables de tráfico HTTP y HTTPS. |
| 14 | [Active Directory](14-active-directory/README.md) | Con informe | Dominio y sesiones verificados. Validación de GPO pendiente. |
| 15 | [Detección de solicitudes Kerberos](guias/15-ad-ataque-defensa/README.md) | Con informe | Evento 4769 observado en el controlador. Recogida y alerta en Wazuh pendientes. |
| 16 | [Investigación SOC con Wazuh](16-siem-wazuh/README.md) | Con informe | Alerta de Linux verificada. Ampliación a Windows pendiente. |
| 17 | [Permisos y privilegios en Linux](17-linux-privesc/README.md) | Con informe | Evidencias de UID y EUID. Remediación pendiente de verificar. |
| 18 | [Análisis forense de memoria](18-forense-memoria/README.md) | Con informe | Integridad del volcado y análisis con Volatility documentados. Dos pistas y Autopsy siguen pendientes. |
| 19 | [Detección de intrusiones con Suricata](19-suricata/README.md) | Con informe | Alerta SID 2024364 correlacionada con su flujo TCP y petición HTTP. |

## Casos complementarios

- [Persistencia SSH en Linux](casos/ssh-persistencia-linux/README.md). Amplía la práctica 17. La revocación sigue pendiente.
- [Persistencia por cuentas en Windows](casos/persistencia-cuentas-windows/README.md). Amplía la práctica 09 con evidencia de pertenencia a un grupo local.
- [Resumen de auditoría de laboratorio](casos/auditoria-laboratorio/README.md). Consolida hallazgos de Linux y Windows y sus verificaciones pendientes.

## Próximas verificaciones SOC / Blue Team

1. [Wazuh en Windows](16-siem-wazuh/README.md#ampliación-pendiente--autenticación-de-windows). Correlacionar una alerta con el evento original de Windows.
2. [Auditoría y GPO](14-active-directory/GPO-VALIDACION.md). Confirmar en un cliente de prueba la política efectiva y el registro generado.
3. [Persistencia SSH](casos/ssh-persistencia-linux/README.md). Comprobar que la clave del escenario deja de autenticar tras revocarla y que el acceso autorizado sigue funcionando.
4. [Recuperación de Apache](12-apache-vhost/VALIDACION.md). Probar una restauración en una VM y verificar el inventario, la configuración y la respuesta del sitio.

Para cerrar una práctica, documentar el entorno y la fecha, enlazar la evidencia, explicar el resultado observado y registrar cualquier verificación pendiente.
