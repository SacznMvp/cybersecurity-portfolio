# 06 · Auditoría de contraseñas

**Estado:** Ejecutada en laboratorio. Remediación y nueva verificación pendientes.

[Portafolio](../README.md) · [Ruta](../ROADMAP.md) · [English](README.en.md) · [PDF · 3 páginas](informe-auditoria-contrasenas.pdf)

La entrega documenta una auditoría offline de tres cuentas de laboratorio en Metasploitable 2. Se recuperó una credencial débil, que coincidía con el identificador de su cuenta. Las otras dos quedaron sin recuperar en esa ejecución.

## Evidencia

![Salida de la prueba con tres valores cargados, una recuperación y dos sin recuperar](assets/evidencia.png)

## Verificación posterior

Rotar la credencial de la cuenta de servicio, revisar sus permisos y comprobar que el servicio legítimo funciona. El resultado documentado corresponde a John the Ripper.
