# Práctica 3 — Fundamentos de Redes y Análisis de Paquetes

**Autor:** Saúl Cabezas Guevara (SacznMvp) · **Nivel:** básico · **Estado:** práctica ejecutada y documentada.

[Ruta de aprendizaje](../../ROADMAP.md) · [Todas las guías](../README.md) · [Portafolio](../../README.md) · [Informe PDF (3 páginas)](informe-practica03.pdf)

Captura de tráfico real con `tcpdump` para entender el establecimiento de una conexión TCP, una consulta DNS y una petición HTTP, comparando una comunicación en texto plano con una cifrada (TLS).

## Entorno y alcance

| Componente | Detalle |
|---|---|
| Sistema | Ubuntu 24.04 LTS (contenedor Linux en la nube) |
| Herramientas | `tcpdump` 4.99.4, `openssl s_server`/`s_client`, servidor HTTP de prueba en Python |

> ⚠️ **Nota de entorno:** igual que la práctica 2, se ejecutó en un contenedor Linux en la nube, sin interfaz gráfica. No hay capturas de Wireshark como en la [práctica 13](../../13-apache-ssl-wireshark/README.md): el análisis se hizo con `tcpdump` en modo texto, que lee el mismo formato `.pcap`. Aquí se publican extractos de `tcpdump`. El ZIP no contiene los PCAP originales.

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

No hay texto legible: ni URL, ni cabeceras, ni contenido. Solo se distinguen el handshake TLS inicial y, después, bloques de `Application Data` opacos — la misma idea que documenta la [práctica 13](../../13-apache-ssl-wireshark/README.md), aquí comprobada con una captura propia.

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

## Límites y próximos pasos

- El tráfico se generó contra servicios propios de laboratorio (HTTP y TLS locales), no contra servidores de producción.
- No se ejecutó sobre la VM de VirtualBox del resto del portafolio, por lo que no hay capturas de Wireshark con interfaz gráfica.
- Próximo paso: repetir la captura en la VM de la práctica 13 y abrir los `.pcap` directamente en Wireshark para contrastar.

---
> ⚠️ Nota: tráfico generado contra servicios propios de laboratorio y una consulta DNS pública de ejemplo, con fines exclusivamente educativos. Las figuras muestran extractos del ejercicio.
