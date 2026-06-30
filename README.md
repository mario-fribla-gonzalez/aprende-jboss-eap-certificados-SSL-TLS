# 🔐 Guía de Creación e Instalación de Certificados SSL/TLS en JBoss EAP

Este documento describe el proceso para generar un keystore de Java (JKS) a partir de un certificado SSL/TLS y su clave privada, y cómo configurarlo en el archivo `standalone.xml` de un servidor **JBoss EAP (WildFly)** para habilitar conexiones HTTPS seguras.

---

## 📋 Prerrequisitos

Antes de comenzar, asegúrese de contar con los siguientes elementos:

| Recurso | Descripción |
| :--- | :--- |
| **OpenSSL** | Herramienta de línea de comandos para criptografía y gestión de certificados. [Descargar OpenSSL](https://www.openssl.org/) |
| **Java Keytool** | Herramienta incluida en el JDK para gestionar keystores. |
| **Archivos del Certificado** | **`wildcard_dominio_cl.pem`**: Certificado del servidor (formato PEM).<br> **`wildcard_dominio_cl.key`**: Clave privada (formato PEM).<br> **`CAroot.cer`**: Certificado raíz de la Autoridad Certificadora (CA). |
| **Servidor JBoss EAP** | Un servidor JBoss EAP (o WildFly) en funcionamiento. |

---

## ⚙️ Comandos y Configuración Paso a Paso

### 1. 📦 Descargar KeyStore Explorer (Opcional)

**KeyStore Explorer** es una herramienta gráfica que permite visualizar y editar keystores. Aunque no es necesaria, es útil para verificar el contenido del keystore y el certificado después de su creación.

*   **Descarga:** Visite el sitio oficial de [KeyStore Explorer](https://keystore-explorer.org/).

---

### 2. 🔄 Convertir Certificado PEM a PKCS12

El certificado y su clave privada (en formato `.pem` y `.key`) se deben empaquetar en un archivo **PKCS12** (`.pkcs12`), que es un formato estándar para almacenar objetos criptográficos. Este archivo servirá como puente para la creación del keystore de Java.

```bash
openssl pkcs12 -export \
    -in wildcard_dominio_cl.pem \
    -inkey wildcard_dominio_cl.key \
    -out wildcard_dominio_cl.pkcs12 \
    -name erpmngqa.dominio.cl \
    -CAfile CAroot.cer \
    -caname root
```

#### 🔍 Explicación de parámetros:

| Parámetro | Descripción |
| :--- | :--- |
| `-export` | Indica que se exportarán el certificado y su clave a un archivo PKCS12. |
| `-in <archivo.pem>` | Especifica el archivo de entrada que contiene el certificado del servidor. |
| `-inkey <archivo.key>` | Especifica el archivo de entrada que contiene la clave privada. |
| `-out <archivo.pkcs12>` | Define el nombre del archivo PKCS12 de salida que se creará. |
| `-name <alias>` | Asigna un **alias** al certificado dentro del archivo PKCS12. Este alias se usará luego en el keystore. |
| `-CAfile <archivo.cer>` | Incluye el certificado raíz de la CA para construir la cadena de confianza. |
| `-caname <nombre>` | Asigna un alias al certificado raíz dentro del archivo PKCS12. |

---

### 3. 🏗️ Crear el Keystore de Java (JKS)

Este paso importa el archivo PKCS12 en un keystore de Java (formato JKS), que es el formato esperado por el servidor JBoss.

```bash
keytool -importkeystore \
    -trustcacerts \
    -deststorepass "Certificadodominio.erpmngsrv" \
    -destkeypass "Certificadodominio.erpmngsrv" \
    -destkeystore wildcard_dominio_cl_v3.keystore \
    -srckeystore wildcard_dominio_cl.pkcs12 \
    -srcstoretype PKCS12 \
    -srcstorepass "Certificadodominio.erpmngsrv" \
    -alias erpmngqa.dominio.cl
```

#### 🔍 Explicación de parámetros:

| Parámetro | Descripción |
| :--- | :--- |
| `-importkeystore` | Comando para importar un keystore desde otro formato. |
| `-trustcacerts` | Incluye los certificados raíz de confianza de la JVM. |
| `-deststorepass` | Contraseña para el **keystore de destino (JKS)**. |
| `-destkeypass` | Contraseña para la **entrada (clave privada)** dentro del keystore. |
| `-destkeystore` | Nombre del archivo **keystore de destino** que se creará (`.keystore`). |
| `-srckeystore` | Archivo **fuente** (el PKCS12 creado en el paso anterior). |
| `-srcstoretype` | Tipo de keystore fuente. En este caso, `PKCS12`. |
| `-srcstorepass` | Contraseña del archivo fuente (PKCS12). |
| `-alias` | **Alias** de la entrada a importar dentro del archivo fuente. Este alias debe ser el mismo que se usó al crear el PKCS12. |

> **⚠️ Advertencia de Seguridad:** Las contraseñas del ejemplo son ilustrativas. **Nunca** almacene contraseñas en texto plano en scripts o archivos de configuración. Utilice mecanismos de gestión de secretos como **Azure Key Vault** o **Hashicorp Vault**.

---

### 4. ⚙️ Configurar JBoss EAP (standalone.xml)

El último paso es configurar el servidor JBoss para que utilice el keystore recién creado. Esto se hace editando el archivo de configuración `standalone.xml` (o `domain.xml` si está en modo dominio).

Localice la sección del **connector HTTPS** y actualice los atributos relevantes. Normalmente se encuentra dentro del subsistema `urn:jboss:domain:web` o `undertow`.

```xml
<connector name="https" protocol="HTTP/1.1" scheme="https" socket-binding="https" enable-lookups="false" secure="true">
    <ssl name="erpmngqa.dominio.cl"
         key-alias="erpmngqa.dominio.cl"
         password="Certificadodominio.erpmngsrv"
         certificate-key-file="D:/erpmngqa.dominio.cl/wildcard_dominio_cl_v3.keystore"
         protocol="TLSv1.2"/>
</connector>
```

#### 🔍 Explicación de atributos:

| Atributo | Descripción |
| :--- | :--- |
| `name` | Identificador del conector SSL. Puede ser el nombre de dominio del sitio. |
| `key-alias` | **Alias** de la clave privada dentro del keystore. Debe coincidir con el alias usado en el paso de creación del keystore. |
| `password` | **Contraseña** del keystore y de la clave privada (en este ejemplo es la misma). |
| `certificate-key-file` | **Ruta absoluta** al archivo keystore (`.keystore`) en el sistema de archivos del servidor. |
| `protocol` | Versión del protocolo TLS a utilizar (ej. `TLSv1.2`, `TLSv1.3`). |

> **Nota:** Después de realizar cambios en `standalone.xml`, **debe reiniciar el servidor JBoss** para que la nueva configuración surta efecto.

---

## ✅ Verificación de la Cadena de Confianza (Post-Configuración)

Para verificar que el certificado se ha instalado correctamente y que la cadena de confianza es válida, puede utilizar el siguiente comando `openssl` desde la máquina donde está el servidor JBoss:

```bash
openssl s_client -connect 127.0.0.1:8443 -servername erpmngqa.dominio.cl -showcerts
```

#### 🔍 Explicación del comando:

| Parámetro | Descripción |
| :--- | :--- |
| `-connect 127.0.0.1:8443` | Conecta al puerto 8443 (puerto HTTPS por defecto en JBoss) del servidor local. |
| `-servername erpmngqa.dominio.cl` | Especifica el nombre del servidor (SNI) para la conexión TLS. |
| `-showcerts` | Muestra todos los certificados de la cadena que el servidor envía. |

**Resultado esperado:** La salida debe mostrar `Verify return code: 0 (ok)` o similar, indicando que la cadena de certificados se ha verificado correctamente.

---

## 📚 Glosario de Términos

| Término | Definición |
| :--- | :--- |
| **PKCS12** | Formato estándar para almacenar objetos criptográficos (certificados, claves privadas). |
| **JKS (Java KeyStore)** | Formato de almacén de claves específico de Java. |
| **Keystore** | Un archivo que contiene certificados y claves privadas. |
| **Alias** | Un nombre único dentro de un keystore para identificar una entrada específica (ej. un certificado). |
| **CA (Certificate Authority)** | Entidad que emite certificados digitales y valida la identidad de su propietario. |
| **SNI (Server Name Indication)** | Extensión TLS que permite al servidor presentar el certificado correcto según el nombre de host solicitado. |

---
Mario Fribla
***Ingeniero Cloud***
