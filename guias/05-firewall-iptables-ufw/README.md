# Práctica 5 — Firewall con iptables y ufw

**Autor:** Saúl Cabezas Guevara (SacznMvp) · **Nivel:** intermedio · **Estado:** práctica ejecutada y documentada.

[Ruta de aprendizaje](../../ROADMAP.md) · [Todas las guías](../README.md) · [Portafolio](../../README.md) · [Informe PDF (3 páginas)](informe-practica05.pdf)

Prueba de bloqueo y recuperación de un servicio HTTP con `iptables`, verificada con Nmap y `curl`. Se documenta también la configuración de una política de entrada con UFW.

## Entorno y alcance

| Componente | Detalle |
|---|---|
| Sistema | Ubuntu 24.04 LTS (contenedor Linux en la nube) |
| Herramientas | `iptables` 1.8.10, `ufw` 0.36.2, Nmap, curl |
| Objetivo | Servidor HTTP propio en el puerto 8080 |

La sesión se documentó desde la terminal del contenedor.

## Evidencia disponible

Las figuras son extractos de terminal maquetados para el informe. La entrega no incluye un registro íntegro de la sesión.

La entrega registra el puerto abierto, el filtrado tras aplicar la regla DROP de iptables y una respuesta HTTP 200 tras retirarla. De UFW se documentó la configuración. Los registros de bloqueo quedan por recoger.

## Procedimiento y resultados

### 1. Línea base

```
$ nmap -p 22,8080 -T4 127.0.0.1
PORT     STATE  SERVICE
22/tcp   closed ssh
8080/tcp open   http-proxy
```

### 2. Regla con `iptables`: bloquear el puerto 8080

```
$ iptables -A INPUT -p tcp --dport 8080 -j DROP
$ iptables -I INPUT -p tcp --dport 8080 -j LOG --log-prefix "FW-BLOQUEADO: "
$ iptables -L INPUT -n -v
Chain INPUT (policy ACCEPT 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination
    0     0 LOG        6    --  *      *       0.0.0.0/0            0.0.0.0/0    tcp dpt:8080 LOG flags 0 level 4 prefix "FW-BLOQUEADO: "
    0     0 DROP       6    --  *      *       0.0.0.0/0            0.0.0.0/0    tcp dpt:8080
```

### 3. Verificación del bloqueo

```
$ nmap -p 22,8080 -T4 127.0.0.1
PORT     STATE    SERVICE
22/tcp   closed   ssh
8080/tcp filtered http-proxy

$ curl -m 2 -s -o /dev/null -w "HTTP %{http_code}\n" http://127.0.0.1:8080/
HTTP 000
```

![Nmap ve el puerto filtrado; curl no obtiene respuesta](assets/p05-03.png)

El puerto pasa de **`open`** a **`filtered`**. Ese resultado concuerda con la regla DROP configurada en la prueba. `curl` muestra `HTTP 000`, lo que indica que no recibió un código de respuesta HTTP.

### 4. Reversión y confirmación

```
$ iptables -D INPUT -p tcp --dport 8080 -j DROP
$ curl -m 2 -s -o /dev/null -w "HTTP %{http_code}\n" http://127.0.0.1:8080/
HTTP 200
```

Tras retirar la regla DROP, el servidor volvió a responder con HTTP 200. La captura comprueba la recuperación del acceso.

### 5. La misma política con `ufw`

```
$ ufw default deny incoming
Default incoming policy changed to 'deny'
$ ufw default allow outgoing
Default outgoing policy changed to 'allow'
$ ufw allow 22/tcp
Rules updated
$ ufw --force enable
Firewall is active and enabled on system startup
$ ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    Anywhere
```

`ufw` es una interfaz sobre `iptables` pensada para expresar la política en una línea (`default deny incoming`) en vez de reglas individuales por puerto y cadena. El resultado equivalente en `iptables` requeriría varias reglas explícitas en la cadena `INPUT`.

## Lectura defensiva para SOC / Blue Team

| Observación | Implicación |
|---|---|
| `DROP` vs `REJECT` | `DROP` (usado aquí) no informa nada al que escanea; `REJECT` responde con un rechazo explícito. `DROP` es más silencioso pero puede generar reintentos/timeouts en clientes legítimos |
| Regla `LOG` antes del `DROP` | El orden importa en `iptables`: la regla de registro debe evaluarse antes de que el paquete se descarte, si se quiere ver también los paquetes bloqueados |
| Política por defecto "denegar entrada" | Reduce la superficie de ataque a solo los puertos explícitamente permitidos, en vez de depender de recordar cerrar cada servicio nuevo |

## Límites y verificación pendiente

- La prueba usa un único host con reglas locales; no hay una topología de red con un atacante en un segmento distinto.
- Se documentó la configuración de UFW. La entrega no incluye una prueba de conectividad independiente con UFW.
- No se revisó el archivo de log generado por la regla `LOG` (en este contenedor, sin `rsyslog`, no hay `/var/log/kern.log` donde consultarlo).

**Evidencia para una nueva ejecución.** Guardar un TXT fechado con las salidas de Nmap y curl en las tres fases. Para UFW, registrar una prueba de conectividad aparte y los registros de bloqueo si están disponibles.

## Fundamentos aplicados

Complementa la [práctica 12 · Operación de Apache](../../12-apache-vhost/README.md), donde el servidor queda expuesto sin ninguna regla de firewall explícita documentada.

---
> ⚠️ Nota: reglas aplicadas y revertidas en un contenedor de laboratorio aislado y desechable, con fines exclusivamente educativos.
