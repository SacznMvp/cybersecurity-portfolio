# Investigación de persistencia SSH en Linux

**Estado:** prueba documentada; remediación y retest pendientes.

[Portafolio](../../README.md) · [English](README.en.md) · [Informe PDF · 4 páginas](informe-persistencia-ssh-linux.pdf) · [Práctica 17](../../17-linux-privesc/README.md)

## Entorno y resultado

Kali Linux y Metasploitable 2 operaron dentro de una red interna de VirtualBox. Una nueva conexión SSH con autenticación por clave devolvió UID 0 en Metasploitable 2.

## Evidencia y alcance

La demostración confirmó una sesión SSH nueva con la clave del escenario. El informe no aporta pruebas tras reiniciar o cambiar la contraseña. Cron y los servicios de arranque se describen como mecanismos adicionales.

## Triaje propuesto

Preservar los registros de autenticación y los metadatos del archivo de claves autorizadas. Correlacionar hora, cuenta, origen y huella cuando el registro la incluya. Comparar la huella con el inventario autorizado y revisar cambios aprobados.

## Contención y verificación pendientes

Validar primero una vía administrativa legítima. Retirar la clave del escenario y comprobar que deja de autenticar. Evaluar el bloqueo de inicio de sesión SSH directo de root y verificar que el acceso administrativo autorizado se conserva.

## Evidencia

El PDF incluye extractos de la sesión de partida y la conexión SSH independiente.

![Extracto de la figura 3, página 5. La salida de la sesión muestra UID 0 y el nombre de la VM.](assets/evidencia.png)

Extracto de la figura 3, página 5. La salida de la sesión muestra UID 0 y el nombre de la VM.
