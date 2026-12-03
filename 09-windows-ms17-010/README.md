# Evaluación de MS17-010 en Windows

**Estado:** prueba documentada; remediación y retest pendientes.

[Portafolio](../README.md) · [English](README.en.md) · [Informe PDF · 5 páginas](informe-windows-ms17-010.pdf)

## Entorno y resultado

Dos máquinas virtuales, Kali Linux y Windows Server 2003 SP2, operaron dentro de una red interna de VirtualBox. El laboratorio confirmó ejecución remota con identidad NT AUTHORITY\SYSTEM en Windows Server 2003 SP2 (x86).

## Hallazgo principal

El informe registra un resultado positivo para MS17-010 y una comprobación posterior de identidad como SYSTEM. El intento de iniciar un servicio no produjo una sesión interactiva. Son resultados de pruebas distintas.

## Configuraciones revisadas

El laboratorio muestra una ruta de servicio con espacios y sin comillas, y AlwaysInstallElevated habilitado en el ámbito de equipo. Falta comprobar permisos de escritura, el ámbito de usuario y una elevación desde una cuenta estándar.

## Contención y verificación pendientes

Aislar o retirar el servidor sin soporte. En sistemas con soporte, verificar el parche y la desactivación de SMBv1, restringir el puerto TCP 445 y revisar las configuraciones de servicios e instalación. Registrar qué acceso legítimo se mantiene tras el cambio.

## Evidencia

El PDF incluye los resultados del escaneo, la identidad de ejecución, la arquitectura y dos consultas de configuración. Las figuras indican su procedencia.

![Extracto de la figura 3 del informe de laboratorio. La salida confirma la identidad NT AUTHORITY\SYSTEM.](assets/evidencia.png)

Extracto de la figura 3 del informe de laboratorio. La salida confirma la identidad NT AUTHORITY\SYSTEM.
