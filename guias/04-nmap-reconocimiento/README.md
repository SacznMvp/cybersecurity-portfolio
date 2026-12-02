# Práctica 4 — Reconocimiento de Red con Nmap

**Autor:** Saúl Cabezas Guevara (SacznMvp) · **Nivel:** intermedio · **Estado:** práctica ejecutada y documentada.

[Ruta de aprendizaje](../../ROADMAP.md) · [Todas las guías](../README.md) · [Portafolio](../../README.md) · [Informe PDF (3 páginas)](informe-practica04.pdf)

Descubrimiento de host, puertos y servicios con Nmap sobre servicios propios de laboratorio, incluida detección de versión, scripts por defecto y la respuesta del sistema al dejar de ofrecer un servicio.

## Entorno y alcance

| Componente | Detalle |
|---|---|
| Sistema | Ubuntu 24.04 LTS (contenedor Linux en la nube) |
| Herramientas | Nmap 7.94SVN |
| Objetivos | `127.0.0.1`: un servidor HTTP de prueba (puerto 8080) y un servicio que imita el banner de OpenSSH (puerto 2222), ambos propios y desechables |

La sesión se documentó desde la terminal del contenedor.

## Evidencia disponible

Las figuras son extractos de terminal maquetados para el informe. La entrega no incluye un registro íntegro de la sesión.

Las figuras muestran dos puertos abiertos y su estado tras detener los servicios. El banner SSH en el puerto 2222 se simuló en el laboratorio. La detección del banner ilustra qué información recibió Nmap. No demuestra que OpenSSH esté instalado.

## Procedimiento y resultados

### 1. Descubrimiento y escaneo de puertos

```
$ nmap -sn 127.0.0.1
Host is up.

$ nmap -p 22,80,443,2222,8080 -sT -sV -T4 127.0.0.1
PORT     STATE  SERVICE VERSION
22/tcp   closed ssh
80/tcp   closed http
443/tcp  closed https
2222/tcp open   ssh     OpenSSH 9.6p1 Ubuntu 3ubuntu13 (Ubuntu Linux; protocol 2.0)
8080/tcp open   http    SimpleHTTPServer 0.6 (Python 3.13.18)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

Con `-sV`, Nmap estima el servicio y la versión a partir de las respuestas que recibe. En este ejercicio, el nombre y la versión de OpenSSH provienen de un banner simulado.

### 2. Scripts por defecto (`-sC`)

```
$ nmap -p 2222,8080 -sC -T4 127.0.0.1
PORT     STATE SERVICE
2222/tcp open  EtherNetIP-1
8080/tcp open  http-proxy
|_http-title: Directory listing for /
```

Sin el banner explícito de la conexión anterior, el conjunto de scripts por defecto clasifica el puerto 2222 de forma genérica, pero sí identifica correctamente el título de la página servida en el 8080 (`http-title`). Esto ilustra un punto importante: **el resultado de un escaneo depende de qué información esté disponible en ese momento**, no es un dato fijo del objetivo.

### 3. Verificación tras detener los servicios

```
PORT     STATE  SERVICE
2222/tcp closed EtherNetIP-1
8080/tcp closed http-proxy
```

![Los mismos puertos, ahora cerrados tras detener los servicios](assets/p04-04.png)

Al repetir el escaneo después de detener ambos servicios de prueba, los puertos pasan de `open` a `closed`: confirma que Nmap refleja el estado real del objetivo en el momento del escaneo, no un resultado en caché.

## Lectura defensiva para SOC / Blue Team

| Observación | Implicación |
|---|---|
| `-sV` estima versiones a partir de respuestas | Verificar las versiones contra el inventario. El banner del ejercicio es simulado. |
| Los scripts de prueba generan tráfico hacia el servicio | Generan tráfico detectable; un IDS/IPS debería alertar sobre escaneos con múltiples scripts en poco tiempo |
| El estado de puertos cambia con el tiempo | Un inventario de activos debe actualizarse periódicamente, no asumir un escaneo único como válido indefinidamente |

## Límites y verificación pendiente

- Los "objetivos" son procesos propios en el mismo contenedor, no equipos distintos en una red real; no hay salto de red ni enrutamiento real que observar.
- El banner de SSH en el puerto 2222 es simulado (un socket que solo envía el texto del banner), no un servidor OpenSSH real.

**Evidencia para una nueva ejecución.** Guardar las salidas completas del escaneo antes y después, con fecha y lista de servicios de prueba. Contrastar los resultados con el inventario del equipo.

## Fundamentos aplicados

Nmap ya se usó dentro de la [práctica 11](../../11-owasp-juice-shop/README.md) como parte del reconocimiento contra OWASP Juice Shop. Esta práctica profundiza en las banderas (`-sV` y `-sC`) de forma aislada.

---
> ⚠️ Nota: escaneo realizado contra servicios propios y desechables en un entorno de laboratorio aislado, con fines exclusivamente educativos.
