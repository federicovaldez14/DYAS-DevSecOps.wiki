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

Se ven las etiquetas `1.1.0` y `sha-8db8342` (versión desplegada después del revert) y `sha-be70c18` (ejercicio 5). Las entradas `sha256-...` no son imágenes nuevas: son la **firma de cosign** y la **atestación del SBOM** que el pipeline adjunta a cada imagen, guardadas junto al digest que firman.

La imagen nunca se despliega como `latest`. `sha-<commit>` siempre identifica la misma imagen y además se despliega fijada por digest (`...@sha256:...`).

## 2. Runner autohospedado

<img width="1365" height="293" alt="image" src="https://github.com/user-attachments/assets/c424f46f-19e9-41cb-a1b8-44d66b031f85" />
- Máquina: portátil del equipo con Windows + WSL2 (Ubuntu) y Docker Desktop; runner `dyas-LAPTOP-ELK8UDVA` (v2.338.2), con Docker y el usuario del runner en el grupo `docker` (no es administrador).
- Instalado como servicio: sigue funcionando después de cerrar la terminal y de reiniciar.
- Etiqueta `dyas`: `cd.yml` pide `[self-hosted, linux, dyas]`.

## 3. Environment `produccion`

<img width="1200" height="770" alt="image" src="https://github.com/user-attachments/assets/0846164c-e4e4-43f9-9623-bda79d991c05" />

| Tipo | Nombre | Por qué |
|---|---|---|
| Secreto | `POSTGRES_PASSWORD`, `GESTOR_CLAVE`, `CONSULTA_CLAVE` | Generados con `openssl rand -base64 24`, distintos de los del `.env.example`. No se pueden volver a leer y en los logs salen como `***`. |
| Variable | `POSTGRES_DB`, `POSTGRES_USER`, `GESTOR_USUARIO`, `CONSULTA_USUARIO`, `APP_URL` | No son sensibles. |
| Restricción | Solo `main` y tags `v*` | Una rama cualquiera no puede usar los secretos de producción. |

## 4. Ejecución de CD en verde

- Ejecución: https://github.com/federicovaldez14/DYAS-DevSecOps/actions/runs/41505223772 (fusión del PR #1, 2026-11-02). Todos los pasos de **Desplegar y verificar** en verde: verificar la firma, desplegar con Docker Compose, prueba de humo y prueba de carga del SLO; la reversión automática no se ejecutó.

<img width="1402" height="695" alt="image" src="https://github.com/user-attachments/assets/e5e98644-7101-45fb-9bc7-95f1a55e960a" />
Pasos del job **Desplegar y verificar**: verificación de la firma, despliegue **por digest** (la imagen corre como `sha-f720e41@sha256:...`, no por una etiqueta que se pueda mover), ambos contenedores *healthy*, PostgreSQL solo en `127.0.0.1`, y la prueba de humo con la versión esperada `1.0.0+sha.f720e41`:

```text
==> Firma válida: ghcr.io/federicovaldez14/dyas-devsecops@sha256:c664017d1a3b0b034a99c4225ce7487dac6ff0778286b0637f32227195f0547e
==> ghcr.io/federicovaldez14/dyas-devsecops:sha-f720e41@sha256:c664017d1a3b0b034a99c4225ce7487dac6ff0778286b0637f32227195f0547e desplegada y saludable
NAME                  IMAGE                                                                                                                         COMMAND                  SERVICE    CREATED          STATUS                    PORTS
reservas-app-1        ghcr.io/federicovaldez14/dyas-devsecops:sha-f720e41@sha256:c664017d1a3b0b034a99c4225ce7487dac6ff0778286b0637f32227195f0547e   "java -XX:MaxRAMPerc…"   app        23 seconds ago   Up 16 seconds (healthy)   0.0.0.0:8090->8080/tcp, [::]:8090->8080/tcp
reservas-postgres-1   postgres:18.6-alpine                                                                                                          "docker-entrypoint.s…"   postgres   24 seconds ago   Up 22 seconds (healthy)   127.0.0.1:5433->5432/tcp
==> Prueba de humo contra http://localhost:8090
  ok  health UP
  ok  versión 1.0.0+sha.f720e41
  ok  sin credenciales responde 401
  ok  reserva creada (2b4ef6c4-4513-47b1-b7bb-3e7f34d64781)
  ok  reserva consultada
  ok  reserva cancelada
==> Prueba de humo superada
```

## 5. Versión publicada con tag

Se subió `<version>` a `1.1.0` en un Pull Request y, después de fusionarlo, se creó el tag `v1.1.0`.

- PR de la versión: https://github.com/federicovaldez14/DYAS-DevSecOps/pull/2 ([ejecución de CD al fusionar](https://github.com/federicovaldez14/DYAS-DevSecOps/actions/runs/41510821740), en verde)
- Ejecución del tag `v1.1.0`: https://github.com/federicovaldez14/DYAS-DevSecOps/actions/runs/41512385997 (en verde: publicó `1.1.0` y `sha-aaaaf9e` y desplegó)
- La etiqueta `1.1.0` aparece en el paquete (ver la captura de la sección 1).
- Release: https://github.com/federicovaldez14/DYAS-DevSecOps/releases/tag/v1.1.0
