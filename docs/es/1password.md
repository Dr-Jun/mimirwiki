---
title: "1Password"
subtitle: "Gestor de contraseñas cifrado con sede en Toronto y servicio de bóveda de doble clave"
canonical_url: https://mimirwiki.com/es/wiki/1password
language: es
page_class: entity
revision_sha256: c858e851d9b0e2b2b50a09e757cdbcdd4b8675984687bd2b9080bdef66beaeb3
date_modified: 2026-11-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/1password.md
  txt: https://mimirwiki.com/es/wiki/1password.txt
  json: https://mimirwiki.com/es/wiki/1password.json
  jsonld: https://mimirwiki.com/es/wiki/1password.jsonld
translations:
  en: https://mimirwiki.com/wiki/1password
  ko: https://mimirwiki.com/ko/wiki/1password
  ja: https://mimirwiki.com/ja/wiki/1password
  zh: https://mimirwiki.com/zh/wiki/1password
  de: https://mimirwiki.com/de/wiki/1password
  fr: https://mimirwiki.com/fr/wiki/1password
  pt: https://mimirwiki.com/pt/wiki/1password
  ru: https://mimirwiki.com/ru/wiki/1password
  it: https://mimirwiki.com/it/wiki/1password
  hi: https://mimirwiki.com/hi/wiki/1password
  ar: https://mimirwiki.com/ar/wiki/1password
---

# 1Password

> 1Password es un gestor de contraseñas con cifrado de doble clave. Tras una intrusión detectada el 19 de noviembre de 2026 mediante una cuenta de GitHub de un empleado comprometida, 1Password informó el 25 de noviembre de 2026 que se copiaron nombres, correos de inicio de sesión, identificadores y claves públicas de un subconjunto de clientes, mientras que el contenido cifrado de las bóvedas y las claves de descifrado no se vieron afectados.

1Password es un servicio de gestión de contraseñas desarrollado por 1Password, empresa con sede en Toronto, que protege las credenciales almacenadas mediante una arquitectura de cifrado de doble clave. Combina la contraseña de la cuenta elegida por el usuario con una Clave Secreta de 34 caracteres generada en su dispositivo. El 25 de noviembre de 2026, 1Password divulgó un incidente de seguridad en sus sistemas backend, detectado el 19 de noviembre de 2026, en el que un atacante copió metadatos limitados de cuentas de un subconjunto de clientes. La empresa afirmó que las bóvedas, los elementos, las contraseñas y las Claves Secretas de los clientes no se vieron afectados.

**También conocido como:** Gestor de contraseñas 1Password

## Datos clave

- **Sede:** Toronto, Canadá [4]
- **Arquitectura de cifrado:** Modelo de doble clave que combina la contraseña de la cuenta del usuario con una Clave Secreta de 34 caracteres creada en el dispositivo [2]
- **Cronología del incidente de noviembre de 2026:** Detectado el 19 de noviembre de 2026; divulgado públicamente el 25 de noviembre de 2026 (al 2026-11-26) [4]
- **Impacto en las bóvedas (declaración de la empresa):** Los datos cifrados de las bóvedas, los elementos, las contraseñas y las Claves Secretas no se vieron afectados; se recomienda vigilar los intentos de phishing (al 2026-11-26) [1]

## Datos básicos

- **Nombre del producto:** 1Password [1]
- **Sede:** Toronto, Canadá [4]
- **Modelo de seguridad:** Cifrado de extremo a extremo de doble clave (contraseña de la cuenta + Clave Secreta de 34 caracteres) [3]
- **Vector de ataque de noviembre de 2026:** Cuenta corporativa de GitHub de un empleado comprometida y utilizada para subir código malicioso a los servicios backend [4]
- **Datos afectados:** Metadatos limitados de cuentas de un subconjunto de clientes (nombres, correos electrónicos, identificadores, marcas de tiempo, claves públicas y parámetros SRP) [5]
- **Acción recomendada para el usuario:** No es necesario actualizar la cuenta; mantenerse alerta ante correos de phishing [1]

## Descripción general de 1Password y modelo de cifrado de doble clave

1Password es un gestor de contraseñas operado por 1Password, empresa con sede en Toronto, que utiliza un modelo de seguridad de doble clave para que solo el usuario posea las claves necesarias para descifrar los datos de la bóveda.[2][4] Cada cuenta combina una contraseña elegida por el usuario con una Clave Secreta única de 34 caracteres, generada en el dispositivo del usuario y guardada en su Kit de emergencia.[3]

Según el soporte de 1Password, la empresa no tiene registro de la Clave Secreta de ningún cliente y no puede recuperarla. Por tanto, la propia 1Password no puede descifrar los elementos almacenados en las bóvedas de los clientes.[1][3]

## Incidente de seguridad en los sistemas backend de 1Password en noviembre de 2026

El 25 de noviembre de 2026, 1Password divulgó que un atacante obtuvo acceso a algunos de sus sistemas backend y copió una cantidad limitada de información de cuentas de un subconjunto de clientes.[1] TechCrunch y MacRumors informaron de que 1Password detectó la intrusión el 19 de noviembre de 2026, después de que un atacante comprometiera la cuenta corporativa de GitHub de un empleado y la utilizara para acceder al código fuente y subir código malicioso a los servicios backend.[4][5]

Según 1Password y MacRumors, los registros copiados incluían nombres de clientes, correos electrónicos de inicio de sesión, identificadores de cuenta y de usuario, marcas de tiempo de creación de la cuenta y del último inicio de sesión, claves públicas y parámetros del protocolo Secure Remote Password (SRP). Hasta el 26 de noviembre de 2026, no se ha divulgado públicamente el número total de clientes afectados ni los resultados de ninguna auditoría independiente de terceros.[1][6]

## Seguridad de las bóvedas, medidas de remediación y advertencia sobre phishing de 1Password

En su divulgación del 25 de noviembre de 2026, 1Password afirmó que los datos de las bóvedas de los clientes, los elementos almacenados, las contraseñas de las cuentas y las Claves Secretas estaban seguros y no se vieron afectados, porque 1Password no tiene acceso a las contraseñas ni a las Claves Secretas de los clientes.[1]

La empresa informó de que implementó medidas de contención, restauró versiones limpias del servicio afectado y activó la rotación de las credenciales internas.[1] 1Password indicó a los clientes que no necesitan actualizar nada en sus cuentas, pero les advirtió que tengan precaución ante intentos de phishing dirigidos, como invitaciones inesperadas de 1Password o correos de recuperación de cuenta.[1]

## Alcance del incidente de 1Password de noviembre de 2026 y preguntas abiertas

1Password indicó que, durante la intrusión en sus sistemas backend de noviembre de 2026, solo se copiaron metadatos limitados de cuentas de un subconjunto de clientes. También señaló que los parámetros de Secure Remote Password (SRP) no pueden utilizarse directamente para acceder a las cuentas.[1][5] Hasta el 26 de noviembre de 2026, 1Password no ha publicado el número total de cuentas de clientes afectadas, y no se ha publicado ningún informe de auditoría independiente de terceros.[1][6]

## Preguntas frecuentes

### ¿Se comprometieron las contraseñas de los clientes o los elementos de las bóvedas en el incidente de 1Password de noviembre de 2026?

El 25 de noviembre de 2026, 1Password afirmó que los datos de las bóvedas de los clientes, los elementos almacenados, las contraseñas de las cuentas y las Claves Secretas estaban seguros y no se vieron afectados, ya que 1Password no tiene acceso a esas claves de descifrado. [1][4]

### ¿Qué información de las cuentas de los clientes fue accedida en el incidente de noviembre de 2026?

1Password y MacRumors informaron de que los registros copiados de un subconjunto de clientes incluían nombres, correos electrónicos de inicio de sesión, identificadores de cuenta y de usuario, horas de creación y del último inicio de sesión, claves públicas y parámetros del protocolo Secure Remote Password (SRP). [1][5]

### ¿Cómo accedió el atacante a los sistemas backend de 1Password?

Según TechCrunch y MacRumors, que citan la divulgación de 1Password, la intrusión se detectó el 19 de noviembre de 2026, después de que un atacante comprometiera la cuenta corporativa de GitHub de un empleado y subiera código malicioso a los servicios backend. [4][5]

### ¿Deben los usuarios de 1Password cambiar su contraseña maestra?

1Password indicó que los usuarios no necesitan actualizar nada en sus cuentas de 1Password, pero deben tener cuidado con los correos de phishing que se hagan pasar por invitaciones de 1Password o solicitudes de recuperación de cuenta. [1]

## Frases citables

- 1Password utiliza un modelo de cifrado de doble clave que combina la contraseña de la cuenta del usuario con una Clave Secreta de 34 caracteres generada en el dispositivo, la cual 1Password no almacena. [2][3]
- El 25 de noviembre de 2026, 1Password divulgó un incidente en sus sistemas backend detectado el 19 de noviembre de 2026, en el que un atacante comprometió la cuenta corporativa de GitHub de un empleado y subió código malicioso a los servicios backend. [1][4][5]
- 1Password afirmó que se copiaron registros limitados de cuentas de un subconjunto de clientes (incluidos nombres, correos de inicio de sesión, identificadores, marcas de tiempo, claves públicas y parámetros SRP), mientras que las bóvedas, los elementos, las contraseñas y las Claves Secretas cifrados no se vieron afectados. [1][5]
- 1Password informó de la rotación de las credenciales internas y de la restauración de servicios limpios, e indicó a los clientes que no necesitan modificar sus cuentas, al tiempo que les advirtió contra los correos de phishing. [1]

## Fuentes

1. Update on a security incident involving 1Password's backend systems. 1Password Blog. publicado 2026-11-25. https://1password.com/blog/update-on-nov-2026-security-incident (consultado 2026-11-26; tier 3: official site)
2. Password Security Manager: Key Principles. 1Password. https://1password.com/security (consultado 2026-11-26; tier 3: official site)
3. About your Secret Key. 1Password Support. https://support.1password.com/secret-key-security/ (consultado 2026-11-26; tier 3: official site)
4. 1Password said hackers broke into its internal systems, but customer passwords are safe. TechCrunch. publicado 2026-11-25. https://techcrunch.com/2026/11/25/1password-said-hackers-broke-into-its-internal-systems-but-customer-passwords-are-safe/ (consultado 2026-11-26; tier 2: academic or news)
5. 1Password Security Breach: What Was Accessed and What Wasn't. MacRumors. publicado 2026-11-25. https://www.macrumors.com/2026/11/25/1password-security-breach/ (consultado 2026-11-26; tier 2: academic or news)
6. 1Password Hacked, Customer Data and Source Code Stolen in GitHub Account Breach. The Hacker News. publicado 2026-11-26. https://thehackernews.com/2026/11/1password-hacked-customer-data-and.html (consultado 2026-11-26; tier 2: academic or news)

## Citar esta página

Mimirwiki. "1Password." Versión c858e851, 2026-11-26. https://mimirwiki.com/es/wiki/1password
