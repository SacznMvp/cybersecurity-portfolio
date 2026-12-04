# 19 · Detección de intrusiones con Suricata

**Estado:** Alerta correlacionada con el tráfico de prueba.

[Portafolio](../README.md) · [Ruta](../ROADMAP.md) · [English](README.en.md) · [PDF · 4 páginas](informe-deteccion-suricata.pdf)

El IDS registró 158 entradas de alerta durante la prueba. La firma 2024364 apareció 58 veces. El caso presenta un evento EVE y lo vincula al mismo flujo TCP y a la petición HTTP de la captura.

## Evidencia

![Registro EVE de Suricata con hora, flujo TCP y firma 2024364](assets/evidencia.png)

## Verificación posterior

En otra ejecución, conservar el PCAP y el registro EVE original para repetir la correlación. El informe identifica el tráfico DHCP de fondo y los límites de la detección.

## Referencias

[Formato EVE en la documentación de Suricata](https://docs.suricata.io/en/latest/output/eve/eve-json-output.html)
