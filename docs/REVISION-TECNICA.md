# Revisión técnica de la documentación

La revisión iniciada el 24 de noviembre de 2026 se incorporó a los PDF de las prácticas 05, 10, 11, 12 y 13 el 2 de diciembre. Las correcciones aclaran el alcance y la interpretación de las evidencias ya publicadas.

| Práctica | Precisión |
|---|---|
| Firewall | La prueba con iptables documenta el bloqueo y la recuperación. La configuración de UFW sigue pendiente de una prueba de conectividad. |
| Android | Imports, clases legibles y nombre de preferencias no prueban por sí solos exposición de credenciales o escalada. La referencia a EncryptedSharedPreferences está deprecada. |
| Juice Shop | Evaluación de alcance limitado. CORS, cabeceras, rutas públicas y errores 500 requieren demostrar impacto antes de asignar severidad. Sequencer no valida criptográficamente JWT, ni siquiera aislando la firma. |
| Apache | La estrategia de backup es propuesta, no aplicada. El ejemplo revisado escapa el signo `%` que exige crontab. La copia programada y la restauración en VM siguen pendientes de ejecución. |
| TLS | Parte del handshake TLS 1.3 está cifrada. `curl -k` no verifica confianza; SAN y una confianza explícita permiten una prueba mejor. SNI visible describe la captura, no todas las conexiones. |
| AD | Windows 10 muestra administrador; el usuario estándar aparece en el cliente legado. La unión de equipos no prueba el protocolo utilizado ni una GPO efectiva. |

Las configuraciones nuevas están identificadas como transcritas o propuestas. Las imágenes proceden de los PDF ya publicados y su nombre contiene la página de origen (base 1). Los datos sintéticos del analizador están identificados como tales.

## Referencias

- [Android Keystore](https://developer.android.com/privacy-and-security/keystore) y [estado de EncryptedSharedPreferences](https://developer.android.com/reference/androidx/security/crypto/EncryptedSharedPreferences).
- [CORS en OWASP](https://cheatsheetseries.owasp.org/cheatsheets/CORS_Security_Cheat_Sheet.html) y [validación de JWT en RFC 8725](https://www.rfc-editor.org/rfc/rfc8725.html).
- [Sintaxis de crontab](https://man7.org/linux/man-pages/man5/crontab.5.html).
- [Validación de certificados de curl](https://curl.se/docs/sslcerts.html) y [especificación de TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html).

## Pendientes que requieren intervención del autor

- Ejecutar las ampliaciones en las máquinas virtuales y registrar versiones, fecha y resultados.
- Probar restauración, GPO y alertas; publicar evidencia de éxito y fallos, sin completar por anticipado.
- Confirmar datos de contacto profesionales cuando estén actualizados. Se mantienen GitHub y YouTube.
- Traducir los informes individuales si se desea una candidatura completamente bilingüe; la portada inglesa no equivale a informes traducidos.
