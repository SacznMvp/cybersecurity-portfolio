# Persistencia por cuentas en Windows

[Portafolio](../../README.md) · [English](README.en.md) · [Informe PDF · 4 páginas](informe-cuentas-administrativas-windows.pdf)

La entrega muestra una cuenta de prueba activa que figura en el grupo local Administrators de Windows Server 2003.

El PDF reúne dos consultas de la entrega. Una muestra la identidad de partida y la otra, la pertenencia al grupo y el valor del último inicio de sesión.

## Hallazgo y límites de la evidencia

### 1. Entorno y objetivo

El laboratorio utilizó Windows Server 2003 y Kali Linux en una red interna de VirtualBox. El objetivo defensivo del caso es reconocer un cambio de cuentas locales que podría mantener acceso administrativo después de un compromiso.

### 2. Resultado observado

La entrega muestra una cuenta de prueba que figura como activa y pertenece a Administrators y Users. El extracto de la consulta muestra Last logon: Never. La pertenencia al grupo acredita el cambio de configuración. Quedan por demostrar el inicio de sesión independiente y el comportamiento tras reiniciar.

![Extracto de la consulta de cuenta con el último inicio de sesión y la pertenencia a grupos.](assets/membresia-local.png)

Extracto de la consulta de cuenta con el último inicio de sesión y la pertenencia a grupos.

### 3. Superficies que conviene revisar

| Superficie | Señal defensiva |
|---|---|
| Cuentas locales | Altas de cuentas, activación o cambios en grupos con privilegios. |
| Servicios y tareas | Definiciones nuevas o modificadas y diferencias con la configuración aprobada. |
| Inicio de sesión | Cambios de autoarranque revisados contra el inventario y la actividad autorizada. |

## Triaje y comprobación posterior

### 4. Correlación

Preservar el inventario de cuentas y su pertenencia a grupos, el registro de seguridad disponible y el historial de cambios. Correlacionar equipo, hora, cuenta que hizo el cambio y autorización. Un cambio previsto por soporte puede explicar una señal similar.

### 5. Contención y retest pendientes

Aislar el servidor heredado y confirmar una vía administrativa legítima. Retirar la pertenencia no autorizada conforme al procedimiento de respuesta. Comprobar que ya no figura en el inventario y que el acceso legítimo sigue disponible.

Validar después qué eventos registra realmente el sistema y si el control detecta la actividad. La versión de Windows y la directiva de auditoría determinan qué evidencia se puede recuperar.

## Referencias y casos relacionados

[Caso relacionado · MS17-010 en Windows](../../09-windows-ms17-010/README.md) · [Caso relacionado · Persistencia SSH](../ssh-persistencia-linux/README.md)
