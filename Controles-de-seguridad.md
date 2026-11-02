# Controles de seguridad

El pipeline de CI aplica cuatro controles de seguridad. Cada uno mira una parte distinta del proyecto y detiene el cambio si encuentra algo por encima de su umbral. Para comprobar que de verdad bloquean, se hicieron cuatro ejercicios con cambios intencionales en ramas aparte. Cada uno terminó en un Pull Request que se cerró sin fusionar y queda como evidencia.

## Los 4 controles

| Control | Herramienta | Qué analiza | Umbral que bloquea | Script |
|---|---|---|---|---|
| SAST | CodeQL | El código fuente Java del proyecto | Hallazgo con severidad >= 7.0 que no esté registrado en `docs/seguridad.md` | `scripts/umbral-sast.sh` (job `sast`) |
| SCA | Trivy (fs) | Las dependencias del `pom.xml`, incluidas las transitivas | Vulnerabilidad HIGH o CRITICAL que ya tenga corrección | `scripts/sca.sh` |
| Secretos | Gitleaks | Todo el historial de git, no solo los archivos actuales | Cualquier secreto en cualquier commit | `scripts/secretos.sh` |
| Imagen | Trivy (image) | La imagen Docker ya construida | Solo CRITICAL con corrección disponible | `scripts/escaneo-imagen.sh` |

## Ejercicio 1: dependencia vulnerable (SCA e Imagen)

**Qué se cambió:** se agregó `commons-text 1.9` al `pom.xml`.

**Qué falló:** los jobs **SCA (dependencias con Trivy)** e **Imagen Docker y escaneo (Trivy)**, por el CVE-2022-42889.

**Fragmento del log:**


<img width="1626" height="316" alt="EJ1" src="https://github.com/user-attachments/assets/e6541fcf-6fb6-49be-a2cc-abdf453e2c21" />


**Pull Request (cerrado sin fusionar):** https://github.com/federicovaldez14/DYAS-DevSecOps/pull/5

**Explicación:** `commons-text` 1.9 tiene una función de interpolación de texto que acepta prefijos como `script:` o `dns:`. Si una entrada del usuario llega a esa función, puede terminar en ejecución remota de código. El problema no está en código nuestro sino en una librería que el proyecto empaqueta. Por eso lo detectan dos controles: el SCA lo ve en el `pom.xml` y el escaneo de imagen lo ve dentro del JAR que ya quedó en la imagen. Además, es CRITICAL y tiene versión corregida, así que supera el umbral de ambos.

## Ejercicio 2: llave en la configuración (Secretos)

**Qué se cambió:** se agregó una línea `notificaciones.api-key=<valor aleatorio>` a `application.properties`. En un segundo commit se borró esa línea.

**Qué falló:** el job **Secretos (Gitleaks)**. Siguió fallando después de borrar la línea.

**Fragmento del log** (el valor del secreto aparece como `REDACTED`):


<img width="1407" height="647" alt="EJ2" src="https://github.com/user-attachments/assets/ecee4e79-6753-4ddc-980c-7c2e8c51dbd3" />

<img width="1846" height="837" alt="EJ2 2" src="https://github.com/user-attachments/assets/6c52636b-fc0c-47ea-9ad9-3235cac74b9e" />



**Pull Request (cerrado sin fusionar, rama borrada):** https://github.com/federicovaldez14/DYAS-DevSecOps/pull/6

**Explicación:** borrar la línea del archivo no elimina el secreto, porque sigue guardado en el commit anterior. Cualquiera con acceso al repositorio puede recuperarlo del historial. Por eso Gitleaks revisa todos los commits y sigue fallando aunque el archivo actual esté limpio. Un secreto que llegó al historial se da por comprometido: hay que revocarlo y generar uno nuevo.

## Ejercicio 3: regla de arquitectura rota

**Qué se cambió:** en `Reserva.java` se reemplazó la validación de `registradaPor` por `StringUtils.hasText(...)`, una utilidad de Spring.

**Qué falló:** el job **Build, pruebas, cobertura y arquitectura**. El código compilaba y las pruebas de negocio pasaban, pero falló `ArquitecturaTest`:

```
Tests run: 4, Failures: 1
ArquitecturaTest.dominioNoDependeDeFrameworks
Method <...dominio.Reserva.nueva(...)> calls method <org.springframework.util.StringUtils.hasText(java.lang.String)> in (Reserva.java:61)
BUILD FAILURE
```

**Recuperación:** se hizo `git revert HEAD` en la misma rama, se subió, y el check volvió a verde.

**Pull Request (cerrado sin fusionar):** https://github.com/federicovaldez14/DYAS-DevSecOps/pull/10

**Explicación:** en la arquitectura hexagonal el dominio contiene las reglas de negocio y no debe depender de frameworks, para que se pueda probar y reutilizar sin Spring ni JPA. Una sola llamada a una utilidad de Spring ya rompe esa independencia. Aunque todo funcione, ArchUnit lo detecta de forma automática en cada cambio.

**Checks después del REVERT:**


<img width="1625" height="267" alt="EJ3 REVERT" src="https://github.com/user-attachments/assets/0d260e86-b31b-4419-9d88-a285437c0def" />



## Ejercicio 4: hallazgo SAST sin tratar

**Qué se cambió:** se borró la última línea de `.github/codeql/excepciones-sast.txt`, la que declaraba la excepción del hallazgo H-01.

**Qué falló:** el job **SAST (CodeQL)**, con 1 hallazgo sin tratar:

```
==> Hallazgos de SAST con severidad >= 7.0
  [PENDIENTE] 8.8 java/spring-disabled-csrf-protection src/main/java/edu/unisabana/dyas/reservas/configuracion/SeguridadConfig.java:47 CSRF vulnerability due to protection being disabled.
==> 1 hallazgo(s) altos o críticos, 1 sin tratar
QUALITY GATE DE SAST FALLIDO: corrija los hallazgos o regístrelos en docs/seguridad.md
```

**Pull Request (cerrado sin fusionar):** https://github.com/federicovaldez14/DYAS-DevSecOps/pull/11

**Explicación:** el hallazgo existe siempre, pero el pipeline lo acepta solo mientras esté registrado como excepción y justificado en `docs/seguridad.md`. Al quitar la excepción sin corregir el código, el control vuelve a tratarlo como un hallazgo alto sin resolver y bloquea el cambio. Los otros cuatro jobs pasaron: solo falló SAST.

## Hallazgo H-01: CSRF desactivado

CodeQL reporta `java/spring-disabled-csrf-protection` (severidad 8.8) en `SeguridadConfig.java`, porque la protección CSRF está desactivada. Se decidió aceptar el riesgo por estas razones:

- La API no usa sesiones ni cookies (`SessionCreationPolicy.STATELESS`), y CSRF se aprovecha justamente de las cookies que el navegador envía solo.
- Solo acepta `application/json`, y un formulario de otro sitio no puede enviar ese tipo de contenido sin una solicitud previa de CORS, que no está habilitado.
- El riesgo que queda es que un navegador que guardó las credenciales HTTP Basic las reenvíe a la API.

Para eliminarlo del todo habría que reemplazar HTTP Basic por tokens Bearer (OAuth 2.0 / OpenID Connect). La excepción está registrada en `.github/codeql/excepciones-sast.txt` y la justificación completa, en `docs/seguridad.md` (sección 5, H-01).

**Fragmento del log:**


<img width="1840" height="836" alt="EJ4" src="https://github.com/user-attachments/assets/274b4679-c8d4-4ca9-b072-c51b799e975e" />


## Dependabot

Dependabot está activo en el repositorio y propone actualizaciones cuando una dependencia tiene una versión corregida.

<img width="1202" height="713" alt="WhatsApp Image 2026-11-02 at 16 01 44" src="https://github.com/user-attachments/assets/241cc408-0ddf-4bcb-aa8b-689fd4941c46" />


