# El pipeline

## CI (ci.yml)

_(Daniel: disparadores, los 5 jobs, scripts, artefactos y la tabla de umbrales)_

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
