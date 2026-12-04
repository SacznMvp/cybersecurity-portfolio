# 15 · Detección de solicitudes Kerberos en Active Directory

**Estado:** Evento del controlador documentado. Recogida y alerta en Wazuh pendientes.

[Portafolio](../../README.md) · [Ruta](../../ROADMAP.md) · [English](README.en.md) · [PDF · 4 páginas](informe-deteccion-kerberos.pdf)

El laboratorio registró un 4769 durante una solicitud controlada de ticket de servicio. La captura muestra el servicio, el principal indicado en TargetUserName, el origen y el cifrado 0x17. Los eventos próximos aportan contexto para el triaje.

## Evidencia

![Campos seleccionados del 4769, incluido el tipo de cifrado y el origen](assets/evidencia.png)

## Verificación posterior

Correlacionar el evento con la actividad esperada del servicio y verificar los campos recibidos en el SIEM. Un 4769 con RC4 requiere contexto para valorar si apunta a Kerberoasting.

## Referencias

[Evento 4769 en Microsoft Learn](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4769) · [Entorno Active Directory](../../14-active-directory/README.md) · [Wazuh](../../16-siem-wazuh/README.md)
