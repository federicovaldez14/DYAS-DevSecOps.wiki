# El pipeline

# El pipeline

## Qué dispara la integración continua (`ci.yml`)

El workflow `ci.yml` se ejecuta en cuatro situaciones:

- **Push a cualquier rama distinta de `main`**: cada cambio que sube un integrante se revisa de inmediato.
- **Pull Request hacia `main`**: es el chequeo que decide si el cambio se puede fusionar.
- **Ejecución manual** (*Run workflow* en la pestaña Actions).
- **Llamada desde otro workflow** (`workflow_call`): así lo usa `cd.yml`.

En `main` no corre por push directo: lo ejecuta `cd.yml` como primera etapa. De esa forma la publicación y el despliegue solo empiezan cuando el CI terminó en verde, y se evita correr los mismos controles dos veces. Por defecto, los jobs solo tienen permiso de lectura sobre el código (mínimo privilegio); solo el job de SAST recibe permiso extra para subir sus resultados a la pestaña Security.

## Los 5 jobs de `ci.yml`

| Job | Qué hace | Script o comando | Reporte que deja |
|---|---|---|---|
| Build, pruebas, cobertura y arquitectura | Compila, corre las reglas de ArchUnit, las pruebas unitarias y de integración (con PostgreSQL en Testcontainers) y revisa la cobertura del dominio | `mvn compile`, `mvn test -Dtest=ArquitecturaTest` y `mvn verify` | `reportes-pruebas` (surefire, failsafe y JaCoCo) |
| SAST (CodeQL) | Analiza el código Java sin compilarlo y aplica el umbral a los hallazgos | `scripts/umbral-sast.sh` | `reporte-sast` |
| SCA (dependencias con Trivy) | Revisa las dependencias del `pom.xml`, incluidas las transitivas | `scripts/sca.sh` | `reporte-sca` |
| Secretos (Gitleaks) | Busca secretos en todos los commits | `scripts/secretos.sh` | `reporte-secretos` |
| Imagen Docker y escaneo (Trivy) | Construye la imagen, la escanea y genera su SBOM | `scripts/escaneo-imagen.sh` y `scripts/sbom.sh` | `reporte-imagen` (escaneo y SBOM) |

Dos detalles de cómo están conectados:

- El job de **imagen** espera a que termine el de **build y pruebas** (`needs`): no tiene sentido construir y escanear una imagen de un código que ni siquiera compila o pasa las pruebas.
- Los otros cuatro jobs corren en paralelo y de forma independiente, así que una sola ejecución puede mostrar varios problemas a la vez.
- Los reportes se publican aunque el job falle (`if: always()`), para poder revisar qué pasó.

## Umbrales: qué detiene el pipeline

| Etapa | Qué detiene el pipeline | Por qué ese umbral |
|---|---|---|
| Build y pruebas | Falla de compilación, de una prueba, de una regla de ArchUnit, o cobertura del dominio por debajo de 80 % | El dominio concentra las reglas de negocio, así que es lo que más debe estar probado |
| SAST | Un hallazgo con severidad >= 7.0 que no esté registrado en `docs/seguridad.md` | Los hallazgos altos o críticos se corrigen o se aceptan por escrito, con justificación |
| SCA | Vulnerabilidad HIGH o CRITICAL **que ya tenga corrección** | Si existe una versión corregida, actualizar es posible y no hay excusa para no hacerlo |
| Secretos | Cualquier secreto, en cualquier commit del historial | Un secreto filtrado se da por comprometido aunque se borre después |
| Imagen | Solo vulnerabilidades CRITICAL **con corrección** | La imagen base trae paquetes del sistema operativo con vulnerabilidades MEDIUM y LOW que aún no tienen corrección publicada, y no hay nada que hacer. Un umbral más estricto dejaría el pipeline en rojo por cosas que el equipo no puede arreglar |
| SBOM | No detiene nada | Solo deja registro de qué componentes tiene la imagen |


## CD (cd.yml)

`cd.yml` se dispara en tres casos: un push a `main` (cuando se fusiona un Pull Request), un tag `vX.Y.Z` y *Run workflow* (reversión manual). Tiene cuatro jobs y cada uno depende del anterior:

| Job | Dónde corre | Qué hace | Permisos |
|---|---|---|---|
| **CI** | GitHub (`ubuntu-latest`) | Llama a `ci.yml` completo con `workflow_call`. Así, en `main` los cinco controles corren una sola vez y no dos. | `contents: read` (y lo que pide CodeQL) |
| **Publicar la imagen en GHCR** | GitHub | Construye la imagen, la escanea, genera el SBOM (CycloneDX) y la publica con dos etiquetas: la versión del `pom.xml` y `sha-<commit>`. Después firma el **digest** con cosign sin llaves y le adjunta el SBOM como atestación firmada. | Es el **único** job con `packages: write` e `id-token: write` |
| **Desplegar y verificar** | Runner autohospedado (`self-hosted, linux, dyas`) en el environment `produccion` | Corre `verificar-firma.sh`, despliega **por digest** con `deploy.sh`, ejecuta `smoke-test.sh` con la versión esperada y `slo.sh` (k6). Si algo falla, hace la **reversión automática** con `rollback.sh`. Sube el artefacto `reporte-slo`. | `contents: read`, `packages: read` |
| **Reversión manual** | Runner autohospedado | Solo con *Run workflow*: valida el tag, verifica su firma, lo despliega y corre la prueba de humo. | `contents: read`, `packages: read` |

Los jobs del runner solo corren si la variable del repositorio `DESPLIEGUE` vale `activo`, y nunca corren en Pull Requests. Así nadie puede ejecutar código en nuestra máquina abriendo un PR.

**Umbrales del despliegue:**

| Etapa | Detiene el pipeline cuando... |
|---|---|
| Firma de la imagen | La imagen no la firmó `cd.yml` de este repositorio desde `main` o desde un tag `v*`. |
| Despliegue | El contenedor no queda *healthy*. |
| Prueba de humo | `/actuator/health` no responde UP, la versión no es la esperada, sin credenciales no responde 401 o falla el flujo crear → consultar → cancelar. |
| SLO | p95 ≥ 500 ms, errores ≥ 1 % o checks ≤ 99 %. |
