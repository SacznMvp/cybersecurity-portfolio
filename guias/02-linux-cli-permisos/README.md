# Práctica 2 — Línea de Comandos de Linux y Permisos

**Autor:** Saúl Cabezas Guevara (SacznMvp) · **Nivel:** básico · **Estado:** práctica ejecutada y documentada.

[Ruta de aprendizaje](../../ROADMAP.md) · [Todas las guías](../README.md) · [Portafolio](../../README.md) · [Informe PDF (3 páginas)](informe-practica02.pdf)

Esta práctica cubre el modelo de permisos de Unix (propietario/grupo/otros, `umask`) y lo usa para encontrar y demostrar una de las rutas más comunes de escalada de privilegios en Linux: un binario SUID fuera de lugar.

## Entorno y alcance

| Componente | Detalle |
|---|---|
| Sistema | Ubuntu 24.04 LTS (contenedor Linux en la nube) |
| Herramientas | Bash, `useradd`/`groupadd`, `chmod`, `chown`, `umask`, `find`, `su` |

> ⚠️ **Nota de entorno:** esta práctica se ejecutó en un contenedor Linux en la nube, no en una VM de VirtualBox. El contenido es equivalente (misma distribución, mismas herramientas), pero no hay capturas de pantalla de escritorio. Por la misma razón, este contenedor no tiene `/var/log/auth.log` ni `rsyslog` corriendo: es una imagen mínima para ejecutar comandos, no un sistema completo con journald/syslog (ver sección 4).

## Procedimiento y resultados

### 1. Usuarios y grupos

```
$ groupadd equipo-seguridad && useradd -m -s /bin/bash -G equipo-seguridad analista1 && useradd -m -s /bin/bash practicante
$ id analista1
uid=30033(analista1) gid=30033(analista1) groups=30033(analista1),30002(equipo-seguridad)
$ usermod -aG sudo analista1 && groups analista1
analista1 : analista1 sudo equipo-seguridad
```

`analista1` queda en el grupo `sudo`, que por la regla `%sudo ALL=(ALL:ALL) ALL` de `/etc/sudoers` le da permiso para ejecutar cualquier comando como root. `practicante` se deja sin privilegios para la demostración de la sección 3.

### 2. Permisos simbólicos, octales y `umask`

```
$ chmod u+x,g-w,o-r scripts/backup.sh && ls -l scripts/backup.sh
-rwxr----- 1 root root 0 dic  2 05:37 scripts/backup.sh

$ chmod 600 logs/acceso.log && ls -l logs/acceso.log
-rw------- 1 root root 0 dic  2 05:37 logs/acceso.log

$ chown analista1:equipo-seguridad docs/informe.txt && ls -l docs/informe.txt
-rw-r--r-- 1 analista1 equipo-seguridad 0 dic  2 05:37 docs/informe.txt

$ umask
0022
$ touch a.txt && ls -l a.txt
-rw-r--r-- 1 root root 0 dic  2 05:37 a.txt

$ umask 027 && touch b.txt && ls -l b.txt
-rw-r----- 1 root root 0 dic  2 05:37 b.txt
```

Con `umask 022` un archivo nuevo queda en `644` (legible por todos). Con `027`, más restrictivo, queda en `640`: el grupo no puede escribir y el resto del mundo no tiene ningún permiso. `backup.sh` queda ejecutable solo por el propietario y legible por el grupo; `acceso.log` queda accesible solo por root, como corresponde a un archivo de auditoría.

### 3. Binarios SUID y escalada de privilegios

```
$ find / -xdev -perm -4000 -type f 2>/dev/null
/usr/lib/polkit-1/polkit-agent-helper-1
/usr/lib/dbus-1.0/dbus-daemon-launch-helper
/usr/bin/sudo
/usr/bin/chfn
/usr/bin/chsh
/usr/bin/gpasswd
/usr/bin/mount
/usr/bin/newgrp
/usr/bin/passwd
/usr/bin/su
/usr/bin/umount
```

Estos binarios son SUID por diseño (`passwd` necesita escribir en `/etc/shadow`, que solo root puede modificar). El riesgo aparece cuando un binario SUID **no estándar** permite ejecutar código o abrir una shell:

![practicante ejecuta el binario SUID y whoami devuelve root](assets/p02-04.png)

**Hallazgo clave:** la comprobación de identidad de la cuenta de prueba devolvió `root` debido al permiso SUID inseguro preparado para el laboratorio. La entrega indica que el binario de prueba se retiró al terminar.

### 4. Logs de autenticación

```
$ ls -la /var/log/auth.log
ls: cannot access '/var/log/auth.log': No such file or directory
```

Este contenedor no genera `/var/log/auth.log` porque no corre `rsyslog`/`journald`. En una VM, conviene consultar el journal o el archivo de autenticación que corresponda a su configuración y confirmar que registra los intentos fallidos.

## Lectura defensiva para SOC / Blue Team

| Hallazgo | Medida |
|---|---|
| Un binario SUID fuera de lugar da root inmediato | Auditar periódicamente `find / -perm -4000` y eliminar/corregir cualquier SUID que no sea del sistema |
| `sudo` sin restricciones para todo el grupo `%sudo` | En producción, limitar por usuario y por comando en `/etc/sudoers.d/` |
| `umask` por defecto (`022`) deja archivos legibles por todos | Usar `umask 027` o más estricto en servidores con datos sensibles |

## Límites y próximos pasos

- La demostración usa una copia de `bash`, no un binario vulnerable real encontrado en el sistema: el objetivo es ilustrar el mecanismo, no reportar un hallazgo del contenedor.
- No se ejecutó sobre la VM de VirtualBox del resto del portafolio, por lo que no hay captura de escritorio equivalente a las prácticas 10–17.
- Próximo paso: repetir la búsqueda de SUID y la revisión de `/var/log/auth.log` en una VM Ubuntu/Kali real, con capturas de pantalla.

## Fundamentos aplicados

Esta guía es la base de permisos que usa la [práctica 17 · Permisos y privilegios en Linux](../../17-linux-privesc/README.md), donde la distinción entre UID real y UID efectivo (vista aquí con el binario SUID) se aplica sobre una máquina deliberadamente vulnerable.

---
> ⚠️ Nota: práctica realizada en un contenedor de laboratorio aislado con usuarios y datos ficticios, con fines exclusivamente educativos.
