# Análisis forense de memoria

[Portafolio](../README.md) · [English](README.en.md) · [Informe PDF · 5 páginas](informe-forense-memoria.pdf)

Con Volatility 3 se identificó Windows 7 SP1 x64 y se examinó el árbol de procesos. El análisis resolvió una de las tres pistas.

El PDF añade extractos de la versión, el listado de archivos, la identificación de formato y las filas del árbol de procesos. Las dos pistas restantes y Autopsy siguen pendientes.

## Preparación e integridad del volcado

### 1. Entorno de análisis

Las tres entregas documentan la preparación de Volatility, la verificación del archivo y el análisis posterior. La salida de ayuda registra Volatility 3 Framework 2.28.2. El informe usa la versión que aparece en las figuras de ejecución.

### 2. Identificación e integridad de la evidencia

El ejercicio usa el archivo 7z del reto MemLabs Lab 1 y el volcado RAW extraído. Los dos MD5 documentados coinciden con los valores de referencia de MemLabs. Los SHA-256 de la figura son los valores registrados en la entrega y sirven para comparar copias de esos archivos.

![Extracto de la tabla de huellas del archivo comprimido y del volcado RAW.](assets/huellas-archivos.png)

Extracto de la tabla de huellas del archivo comprimido y del volcado RAW.

El comando file reconoce el contenedor como 7-Zip y devuelve data para el volcado extraído. La identificación de Windows se obtiene del análisis posterior con Volatility.

Fuentes de referencia: MemLabs Lab 1, de P. Abhiram Kumar, y documentación de Volatility Foundation. Las referencias clicables están en el README.

## Hallazgos y alcance

### 3. Identificación del sistema y procesos

![Extracto de windows.info con arquitectura de 64 bits y compilación 7601.17514.](assets/perfil-windows.png)

Extracto de windows.info con arquitectura de 64 bits y compilación 7601.17514.

La salida identifica Windows 7 SP1 x64. El árbol de procesos documentado incluye cmd.exe, mspaint.exe y WinRAR.exe. Su presencia orientó la búsqueda de artefactos y no establece por sí sola que cada proceso fuera malicioso.

| Pista | Proceso (PID) | Resultado documentado |
|---|---|---|
| Consola | cmd.exe (1984) | Se recuperó una cadena codificada en la memoria y se confirmó la primera pista. |
| Paint | mspaint.exe (2424) | Se obtuvo la memoria del proceso. Queda pendiente reconstruir y verificar la imagen. |
| Archivo comprimido | WinRAR.exe (1512) | Se identificó una referencia al archivo. Queda pendiente recuperarlo y validar la tercera pista. |

### 4. Conservación de evidencia

En una nueva ejecución, conservar un registro fechado, las salidas completas de los plugins y las huellas de la copia de trabajo. Autopsy y las dos pistas restantes quedan pendientes.

## Referencias y casos relacionados

[MemLabs Lab 1 · descripción y MD5 de referencia](https://raw.githubusercontent.com/stuxnet999/MemLabs/master/Lab%201/README.md) · [Volatility Foundation](https://github.com/volatilityfoundation/volatility3)
