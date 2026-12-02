# Práctica 3 — Fundamentos de Redes y Análisis de Paquetes

**Autor:** Saúl Cabezas Guevara (SacznMvp) · **Nivel:** básico · **Estado:** práctica ejecutada y documentada.

[Ruta de aprendizaje](../../ROADMAP.md) · [Todas las guías](../README.md) · [Portafolio](../../README.md) · [Informe PDF (3 páginas)](informe-practica03.pdf)

Análisis de tráfico de laboratorio con `tcpdump` para entender el establecimiento de una conexión TCP, una consulta DNS y una petición HTTP, comparando una comunicación en texto plano con una cifrada (TLS).

## Entorno y alcance

| Componente | Detalle |
|---|---|
| Sistema | Ubuntu 24.04 LTS (contenedor Linux en la nube) |
| Herramientas | `tcpdump` 4.99.4, `openssl s_server`/`s_client`, servidor HTTP de prueba en Python |

La sesión se documentó desde la terminal del contenedor.

## Evidencia disponible

Las figuras son extractos de terminal maquetados para el informe. La entrega no incluye un registro íntegro de la sesión.

Los extractos de tcpdump muestran la conexión TCP, una petición HTTP legible, un bloque TLS opaco y el par consulta-respuesta DNS. La entrega no incluye los PCAP originales. El análisis documentado se hizo con tcpdump en terminal.

## Procedimiento y resultados

### 1. Three-way handshake TCP y HTTP en texto plano

```
$ tcpdump -i lo -w http-texto-plano.pcap -nn 'tcp port 9099'
listening on lo, link-type EN10MB (Ethernet), snapshot length 262144 bytes
12 packets captured
```

```
05:37:56 IP 127.0.0.1.40458 > 127.0.0.1.9099: Flags [S],  seq 2833205333, ...
05:37:56 IP 127.0.0.1.9099  > 127.0.0.1.40458: Flags [S.], seq 1632217827, ack 2833205334, ...
05:37:56 IP 127.0.0.1.40458 > 127.0.0.1.9099: Flags [.],  ack 1, ...
```

Esas tres líneas son el handshake completo: **SYN** (el cliente propone una secuencia), **SYN-ACK** (el servidor responde y confirma) y **ACK** (el cliente confirma). Con `-A` (volcado en ASCII), el contenido de la petición se lee sin ningún esfuerzo:

```
GET / HTTP/1.1
Accept-Encoding: identity
Host: 127.0.0.1:9099
User-Agent: Python-urllib/3.13
Connection: close
```

Nada de esto está oculto: cualquiera con acceso a la red puede leer la URL solicitada, las cabeceras y el cuerpo completo de la respuesta.

### 2. El mismo tráfico, pero cifrado (TLS)

Se montó un servidor TLS de prueba con `openssl s_server` y un certificado autofirmado, y se repitió una petición equivalente con `openssl s_client`:

```
$ tcpdump -i lo -w https-cifrado.pcap -nn 'tcp port 9443'
16 packets captured
```

Al intentar leer el mismo tipo de paquete con `-A`:

```
IP 127.0.0.1.41024 > 127.0.0.1.9443: Flags [P.], ..., length 293
E..Y..@.@............@$.kV.T...8...@.M.....
rx..@lO@.... .......g..)....1.....	. ..z]{cul....H, .
```

![Captura de TLS: contenido completamente ilegible](assets/p03-04.png)

En el extracto TLS se ven los extremos de la conexión y un bloque de datos opaco. El contenido de la aplicación no se puede leer en ese fragmento. La [práctica 13](../../13-apache-ssl-wireshark/README.md) compara la visibilidad con Wireshark.

### 3. Consulta DNS

```
$ tcpdump -i eth0 -w dns.pcap -nn 'udp port 53'
$ getent hosts github.com
140.82.112.3    github.com

IP 192.0.2.2.38305 > 8.8.8.8.53: 10830+ A? github.com. (28)
IP 8.8.8.8.53 > 192.0.2.2.38305: 10830 1/0/0 A 140.82.112.3 (44)
```

Se ve la pregunta (`A? github.com`) y la respuesta (`A 140.82.112.3`). El identificador `10830` aparece en ambas líneas: así el cliente sabe qué respuesta corresponde a qué pregunta. Igual que el HTTP sin TLS, **DNS tradicional viaja sin cifrar**.

## Lectura defensiva para SOC / Blue Team

| Observación | Implicación |
|---|---|
| HTTP y DNS clásicos exponen URL, cabeceras y dominios consultados | Un analista con acceso a una captura de red puede reconstruir qué se solicitó, sin necesidad de acceder al servidor |
| TLS oculta el contenido pero no el handshake | La captura muestra metadatos de conexión. La visibilidad del nombre del servidor depende de la configuración de TLS. |
| `tcpdump` permite una primera lectura en modo texto | Útil para triaje rápido por SSH en un servidor sin entorno gráfico |

## Límites y verificación pendiente

- El tráfico se generó contra servicios propios de laboratorio (HTTP y TLS locales), no contra servidores de producción.

**Evidencia para una nueva ejecución.** Guardar los PCAP de tráfico de prueba y la salida original de tcpdump con interfaz y hora. Abrir los PCAP en Wireshark y anotar qué se ve en cada flujo.

---
> ⚠️ Nota: tráfico generado contra servicios propios de laboratorio y una consulta DNS pública de ejemplo, con fines exclusivamente educativos. Las figuras muestran extractos del ejercicio.
