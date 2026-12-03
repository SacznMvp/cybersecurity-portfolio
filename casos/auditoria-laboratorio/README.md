# Resumen de auditoría de laboratorio

[Portafolio](../../README.md) · [English](README.en.md) · [Informe PDF · 5 páginas](informe-auditoria-laboratorio.pdf)

La auditoría reúne hallazgos ya documentados y propone un orden de remediación y verificación para dos máquinas de laboratorio.

El PDF reúne el inventario de nueve hallazgos y dos extractos de los resultados de identidad de Linux y Windows. La prueba de remediación sigue pendiente.

## Alcance y resultados consolidados

### 1. Entorno y propósito

El informe de auditoría consolida varias entregas realizadas sobre Metasploitable 2 y Windows Server 2003 (x86), en redes de laboratorio. La entrega agrupa nueve hallazgos según su escala de gravedad. Esta edición reúne los efectos observados y una matriz de remediación. Los resultados corresponden a los casos enlazados, no a una auditoría adicional.

### 2. Qué respalda cada caso

| Área | Evidencia o alcance |
|---|---|
| Permisos en Linux | El informe muestra UID real o efectivo de root según el escenario. El retest sigue pendiente. |
| Acceso SSH | Una sesión nueva por clave devolvió UID 0. No hay una prueba documentada tras reiniciar o revocar la clave. |
| Windows y SMBv1 | Se comprobó ejecución con identidad SYSTEM. Las configuraciones locales adicionales requieren validación aparte. |
| Cuentas en Windows | La consulta muestra una cuenta de prueba en Administrators. El inicio de sesión independiente no se comprobó. |

Los sistemas se eligieron para el laboratorio por sus configuraciones heredadas y deliberadamente débiles. La prioridad descrita se refiere a ese entorno.

## Remediación y criterios de cierre

### 3. Orden de trabajo propuesto

| Acción | Criterio de verificación |
|---|---|
| Aislar o retirar los servidores heredados | Confirmar desde el segmento de administración qué equipos y servicios siguen alcanzables y contrastarlo con el inventario. |
| Limitar servicios expuestos y revisar SMB | Validar cambios de configuración y comprobar que continúa el acceso legítimo previsto. |
| Revisar permisos, claves y cuentas | Comparar con el inventario aprobado y confirmar que se retiraron los accesos del ejercicio sin interrumpir la administración. |
| Comprobar la telemetría | Guardar un resultado de referencia, ejecutar una prueba controlada y vincular el registro original con la alerta, si se genera. |

### 4. Estado final

La entrega basta para documentar los hallazgos del laboratorio. Las correcciones y sus pruebas de cierre quedan pendientes. Antes de cerrar un hallazgo, registrar fecha, responsable, evidencia antes y después y resultado del retest.

## Referencias y casos relacionados

[Permisos y privilegios en Linux](../../17-linux-privesc/README.md) · [Persistencia SSH](../ssh-persistencia-linux/README.md) · [MS17-010 en Windows](../../09-windows-ms17-010/README.md) · [Cuentas administrativas](../persistencia-cuentas-windows/README.md)
