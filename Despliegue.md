# Despliegue continuo

## Vista de despliegue

```text
 GitHub (nube)                                   Máquina del equipo (runner "dyas")
┌──────────────────────────────┐   conexión     ┌───────────────────────────────────────────┐
│ Actions: CI → Publicar       │ ◄── saliente ──│ GitHub Actions Runner (servicio, sin root)│
│ GHCR: dyas-devsecops         │                │   docker compose                          │
│   :1.1.0  :sha-<commit>      │ ── imagen ───► │   ├─ app       :8090  (uid 10001)         │
│   + firma cosign + SBOM      │   por digest   │   └─ postgres  127.0.0.1:5433 (volumen)   │
└──────────────────────────────┘                └───────────────────────────────────────────┘
```

El runner abre la conexión hacia GitHub, así que no hay que abrir ningún puerto de entrada en la máquina. PostgreSQL solo escucha en `127.0.0.1` y los datos viven en un volumen aparte de la imagen. Por eso cambiar de versión no los borra.

## 1. Imagen en GHCR

<img width="1472" height="887" alt="image" src="https://github.com/user-attachments/assets/c3281ee1-704f-4027-ae67-7356a6aca4e2" />

La imagen nunca se despliega como `latest`. `sha-<commit>` siempre identifica la misma imagen y además se despliega fijada por digest (`...@sha256:...`).

## 2. Runner autohospedado

`[CAPTURA: Settings → Actions → Runners con "dyas-<máquina>" en estado Idle y las etiquetas self-hosted, Linux, X64, dyas]`

- Máquina: portátil del equipo con Windows + WSL2 (Ubuntu) y Docker Desktop; runner `dyas-LAPTOP-ELK8UDVA` (v2.338.2), con Docker y el usuario del runner en el grupo `docker` (no es administrador).
- Instalado como servicio: sigue funcionando después de cerrar la terminal y de reiniciar.
- Etiqueta `dyas`: `cd.yml` pide `[self-hosted, linux, dyas]`.

## 3. Environment `produccion`

`[CAPTURA: Settings → Environments → produccion (deployment branches main y v*, nombres de los 3 secretos sin valores, 5 variables)]`

| Tipo | Nombre | Por qué |
|---|---|---|
| Secreto | `POSTGRES_PASSWORD`, `GESTOR_CLAVE`, `CONSULTA_CLAVE` | Generados con `openssl rand -base64 24`, distintos de los del `.env.example`. No se pueden volver a leer y en los logs salen como `***`. |
| Variable | `POSTGRES_DB`, `POSTGRES_USER`, `GESTOR_USUARIO`, `CONSULTA_USUARIO`, `APP_URL` | No son sensibles. |
| Restricción | Solo `main` y tags `v*` | Una rama cualquiera no puede usar los secretos de producción. |

## 4. Ejecución de CD en verde

- Ejecución: https://github.com/federicovaldez14/DYAS-DevSecOps/actions/runs/41505223772 (fusión del PR #1, 2026-11-02). Todos los pasos de **Desplegar y verificar** en verde: verificar la firma, desplegar con Docker Compose, prueba de humo y prueba de carga del SLO; la reversión automática no se ejecutó.

`[CAPTURA: grafo de la ejecución con CI, Publicar y Desplegar y verificar en verde]`

Pasos del job **Desplegar y verificar**:

```text
<pegar del log: "==> Firma válida", la referencia ...@sha256:..., "desplegada y saludable" y "==> Prueba de humo superada">
```

Versión desplegada, consultada desde otro equipo de la red:

```text
$ curl -s http://<ip>:8090/actuator/info
<pegar: {"app":{"version":"1.0.0+sha.xxxxxxx"}}>
```

## 5. Versión publicada con tag

Se subió `<version>` a `1.1.0` en un Pull Request y, después de fusionarlo, se creó el tag `v1.1.0`.

- PR de la versión: https://github.com/federicovaldez14/DYAS-DevSecOps/pull/2 ([ejecución de CD al fusionar](https://github.com/federicovaldez14/DYAS-DevSecOps/actions/runs/41510821740), en verde)
- Ejecución del tag `v1.1.0`: https://github.com/federicovaldez14/DYAS-DevSecOps/actions/runs/41512385997 (en verde: publicó `1.1.0` y `sha-aaaaf9e` y desplegó)
- `[CAPTURA: paquete con la etiqueta 1.1.0]`
- Release: https://github.com/federicovaldez14/DYAS-DevSecOps/releases/tag/v1.1.0
