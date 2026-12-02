# Práctica 7 — Introducción a la Criptografía con OpenSSL y GPG

**Autor:** Saúl Cabezas Guevara (SacznMvp) · **Nivel:** intermedio · **Estado:** práctica ejecutada y documentada.

[Ruta de aprendizaje](../../ROADMAP.md) · [Todas las guías](../README.md) · [Portafolio](../../README.md) · [Informe PDF (3 páginas)](informe-practica07.pdf)

Hashing para verificar integridad, cifrado simétrico con OpenSSL, y un par de claves GPG usado para cifrado de clave pública y firma digital — comprobando en cada paso qué falla cuando algo no coincide (clave errónea, archivo modificado).

## Entorno y alcance

| Componente | Detalle |
|---|---|
| Sistema | Ubuntu 24.04 LTS (contenedor Linux en la nube) |
| Herramientas | OpenSSL 3.x, GnuPG 2.4.4 |

La sesión se documentó desde la terminal del contenedor.

## Evidencia disponible

Las figuras son extractos de terminal maquetados para el informe. La entrega no incluye un registro íntegro de la sesión.

Las figuras reproducen hashes abreviados y las salidas de GPG antes y después del cambio del archivo firmado. La entrega incluye una prueba de cifrado y descifrado. Los hashes abreviados sirven para ilustrar el cambio. La comparación independiente requiere los valores completos y el archivo original.

## Procedimiento y resultados

### 1. Hashing para verificar integridad

```
$ sha256sum documento.txt
547f23dd...7625a61  documento.txt

$ echo "Informe confidencial - version 1 (modificado)" > documento.txt
$ sha256sum documento.txt
caa34eb2...5693391  documento.txt
```

Cambiar una sola palabra del archivo produce un hash completamente distinto. Esta es la base de la verificación de integridad: comparar el hash publicado contra el hash calculado localmente, sin necesidad de leer el archivo completo.

### 2. Cifrado simétrico con OpenSSL (AES-256)

```
$ openssl enc -aes-256-cbc -pbkdf2 -salt -in documento.txt -out documento.enc -pass pass:ClaveDeLaboratorio123
$ od -An -tx1 documento.enc | head -3
 53 61 6c 74 65 64 5f 5f 66 ac 91 bf d0 f4 85 27
 83 ca 1e 31 cd 5d 2b 7b af 01 fc b5 25 4d 55 79
 40 0d 73 88 d9 d8 eb 8b ad e5 6d 01 e4 ca 15 d9

$ openssl enc -d -aes-256-cbc -pbkdf2 -in documento.enc -pass pass:ClaveDeLaboratorio123
Informe confidencial - version 1

$ openssl enc -d -aes-256-cbc -pbkdf2 -in documento.enc -pass pass:ClaveIncorrecta
bad decrypt
```

El archivo cifrado es binario ilegible (los primeros 8 bytes, `Salted__`, son el encabezado estándar de OpenSSL seguido del salt). Con la clave correcta se recupera el texto exacto; con una clave incorrecta, OpenSSL devolvió `bad decrypt` en el intento documentado.

### 3. Par de claves GPG

```
$ gpg --quick-generate-key "SACZN Lab <lab@saczn.local>" rsa2048 encrypt,sign 1y
$ gpg --list-keys
pub   rsa2048 2026-12-02 [SCE] [expires: 2027-12-02]
      E9001AA5ADC47F93ABABFDF1CCF11CE16C7069D2
uid           [ultimate] SACZN Lab <lab@saczn.local>
```

A diferencia del cifrado simétrico (una sola clave compartida), GPG genera un par: una clave pública para cifrar y verificar, y una privada para descifrar y firmar. La huella (`E9001AA5...`) identifica la clave de forma única.

### 4. Cifrado con clave pública y firma digital

```
$ gpg --encrypt --armor -r lab@saczn.local -o documento.txt.asc documento.txt
$ gpg --decrypt documento.txt.asc
gpg: encrypted with rsa2048 key, ID CCF11CE16C7069D2, created 2026-12-02
      "SACZN Lab <lab@saczn.local>"
Informe confidencial - version 1

$ gpg --detach-sign --armor -o documento.txt.sig documento.txt
$ gpg --verify documento.txt.sig documento.txt
gpg: Signature made Wed Dec  2 05:42:10 2026 UTC
gpg:                using RSA key E9001AA5ADC47F93ABABFDF1CCF11CE16C7069D2
gpg: Good signature from "SACZN Lab <lab@saczn.local>" [ultimate]

$ echo "linea añadida sin autorizacion" >> documento.txt
$ gpg --verify documento.txt.sig documento.txt
gpg: BAD signature from "SACZN Lab <lab@saczn.local>" [ultimate]
```

![La verificación detecta la modificación del archivo firmado](assets/p07-04.png)

**Resultado clave:** la firma pasa de `Good signature` a `BAD signature` en cuanto se agrega una sola línea al archivo original, sin tocar la firma en sí. Esto es lo que hace útil una firma digital para detectar manipulación: no protege la confidencialidad (eso lo hace el cifrado), protege la integridad y el origen.

## Lectura defensiva para SOC / Blue Team

| Concepto | Por qué importa en un SOC |
|---|---|
| Hash de integridad | Permite detectar si un binario, log o configuración fue alterado sin autorización (comparar contra un hash de referencia conocido) |
| Cifrado simétrico vs asimétrico | El simétrico es más rápido pero exige compartir la clave de forma segura; el asimétrico resuelve ese problema a costa de más cómputo — TLS (práctica 13) usa ambos: asimétrico para el handshake, simétrico para los datos |
| Firma digital | Una alerta de "archivo de configuración modificado" se puede verificar objetivamente si el archivo original estaba firmado |

## Límites y verificación pendiente

- La clave GPG se generó sin frase de contraseña (`--passphrase ""`) para automatizar la demostración; en un uso real, la clave privada debe protegerse con una frase fuerte.
- No se practicó la gestión de confianza entre claves (web of trust) ni la revocación de claves.

**Evidencia para una nueva ejecución.** Guardar las salidas originales con los hashes completos, el archivo de muestra y su firma. Registrar la verificación antes y después del cambio con una clave pública de prueba.

## Fundamentos aplicados

La [práctica 13](../../13-apache-ssl-wireshark/README.md) ya generó un par de claves con OpenSSL para un certificado TLS. Esta práctica cubre los conceptos de cifrado e integridad que hay detrás, de forma aislada con archivos.

---
> ⚠️ Nota: claves y archivos de laboratorio, generados y usados únicamente en este ejercicio, con fines exclusivamente educativos. La clave privada se eliminó al finalizar.
