# Reversión

Revertir es volver a desplegar la imagen anterior. Las imágenes son inmutables (`sha-<commit>`) y los datos de PostgreSQL viven en un volumen aparte, así que basta con desplegar el tag anterior y no se pierde ninguna reserva. `deploy.sh` guarda en `~/.reservas-despliegue/actual` y `anterior` qué imagen estaba desplegada; `rollback.sh` usa ese registro.

Versiones publicadas usadas en esta página:

| Tag de la imagen | Versión | Origen |
|---|---|---|
| `sha-f720e41` | 1.0.0 | Fusión del PR #1 (integrantes) |
| `sha-aaaaf9e` / `1.1.0` | 1.1.0 | Fusión del PR #2 y tag `v1.1.0` |
| `sha-be70c18` | 1.1.0 + consulta lenta | Fusión del PR #3 (ejercicio 5) |

## 1. Reversión automática (ejercicio 5)

1. [PR #3](https://github.com/federicovaldez14/DYAS-DevSecOps/pull/3) agrega `Thread.sleep(600)` en `ReservaController.listar`. Los 5 checks pasaron porque ninguna prueba mide tiempos: el problema solo se ve con carga, contra el entorno desplegado.
2. Al fusionarlo, la [ejecución de CD](https://github.com/federicovaldez14/DYAS-DevSecOps/actions/runs/41513452761) llegó al job **Desplegar y verificar** en el runner:

   | Paso | Resultado |
   |---|---|
   | Verificar la firma de la imagen | ✅ |
   | Desplegar con Docker Compose | ✅ |
   | Prueba de humo | ✅ (la funcionalidad está bien) |
   | **Prueba de carga del SLO (k6)** | ❌ código de salida **99**: umbral incumplido |
   | Publicar reporte de la prueba de carga | ✅ (artefacto `reporte-slo`) |
   | **Reversión automática** | ✅ volvió a `sha-aaaaf9e` (1.1.0) |

   Paso **Prueba de carga del SLO (k6)**: p95 = **613,71 ms**, por encima del umbral de 500 ms (k6 terminó con código 99). Los errores y los checks siguieron bien: el servicio funcionaba, pero lento.

   ```text
   █ THRESHOLDS

       checks
       ✓ 'rate>0.99' rate=100.00%
       http_req_duration
       ✗ 'p(95)<500' p(95)=613.71ms
       http_req_failed
       ✓ 'rate<0.01' rate=0.00%
   ```

   Salida del paso **Reversión automática**: volvió a la imagen anterior **por digest**, y la prueba de humo confirmó la versión `1.1.0+sha.aaaaf9e`. Solo se recreó el contenedor de la aplicación: PostgreSQL siguió corriendo (*Up 56 minutes*), así que no se perdieron datos.

   ```text
   Run scripts/rollback.sh
   ==> Reversión a ghcr.io/federicovaldez14/dyas-devsecops:sha-aaaaf9e@sha256:ef2906ebedeba04afc71809d40e86a1acb25c4c2afde9b4464717b07cd206159
   ==> Desplegando ghcr.io/federicovaldez14/dyas-devsecops:sha-aaaaf9e@sha256:ef2906ebedeba04afc71809d40e86a1acb25c4c2afde9b4464717b07cd206159
    Image ghcr.io/federicovaldez14/dyas-devsecops:sha-aaaaf9e@sha256:ef2906ebedeba04afc71809d40e86a1acb25c4c2afde9b4464717b07cd206159 Pulled
    Container reservas-postgres-1 Running
    Container reservas-app-1 Recreate
    Container reservas-app-1 Recreated
    Container reservas-postgres-1 Healthy
    Container reservas-app-1 Started
    Container reservas-app-1 Healthy
   ==> ghcr.io/federicovaldez14/dyas-devsecops:sha-aaaaf9e@sha256:ef2906ebedeba04afc71809d40e86a1acb25c4c2afde9b4464717b07cd206159 desplegada y saludable
   NAME                  IMAGE                                                       ... STATUS                    PORTS
   reservas-app-1        ghcr.io/federicovaldez14/dyas-devsecops:sha-aaaaf9e@sha256:ef29... Up 16 seconds (healthy)   0.0.0.0:8090->8080/tcp
   reservas-postgres-1   postgres:18.6-alpine                                        ... Up 56 minutes (healthy)   127.0.0.1:5433->5432/tcp
   ==> Prueba de humo contra http://localhost:8090
     ok  health UP
     ok  versión desplegada: {"app":{"version":"1.1.0+sha.aaaaf9e"}}
     ok  sin credenciales responde 401
     ok  reserva creada (8301bc69-486a-4505-a901-3b4eee9cfb9e)
     ok  reserva consultada
     ok  reserva cancelada
   ==> Prueba de humo superada
   ```

   ![Ejecución del ejercicio 5: Desplegar y verificar en rojo](images/ej5-grafo.png)

3. El cambio se sacó de `main` con `git revert` en el [PR #4](https://github.com/federicovaldez14/DYAS-DevSecOps/pull/4).

> En el primer intento de esta ejecución falló el paso de firma (cosign/Sigstore) por un error transitorio del servicio externo; se reejecutaron solo los jobs fallidos (*Re-run failed jobs*) y pasó. Es un recordatorio de que la firma sin llaves depende de la disponibilidad de Sigstore.

Esta ejecución fallida es la que cuentan las métricas DORA como fallo (tasa de fallos y tiempo de restauración).

## 2. Reversión manual (Run workflow)

1. Se eligió la versión 1.0.0, tag `sha-f720e41`.
2. *Actions → CD → Run workflow* con `tag = sha-f720e41`: [ejecución](https://github.com/federicovaldez14/DYAS-DevSecOps/actions/runs/41515220380).
3. El job **Reversión manual**:

   | Paso | Resultado |
   |---|---|
   | Validar el tag | ✅ |
   | Verificar la firma de la imagen | ✅ |
   | Volver a desplegar la versión indicada y ejecutar la prueba de humo | ✅ |

   Salida del último paso: desplegó la imagen de la versión 1.0.0 **por el digest que verificó la firma** (`sha-f720e41@sha256:c664...`, el mismo del primer despliegue) y la prueba de humo confirmó `1.0.0+sha.f720e41`. PostgreSQL no se reinició (*Up 58 minutes*).

   ```text
   Run scripts/rollback.sh "ghcr.io/federicovaldez14/dyas-devsecops:sha-f720e41@sha256:c664017d1a3b0b034a99c4225ce7487dac6ff0778286b0637f32227195f0547e"
   ==> Reversión a ghcr.io/federicovaldez14/dyas-devsecops:sha-f720e41@sha256:c664017d1a3b0b034a99c4225ce7487dac6ff0778286b0637f32227195f0547e
   ==> Desplegando ghcr.io/federicovaldez14/dyas-devsecops:sha-f720e41@sha256:c664017d1a3b0b034a99c4225ce7487dac6ff0778286b0637f32227195f0547e
    Image ghcr.io/federicovaldez14/dyas-devsecops:sha-f720e41@sha256:c664017d1a3b0b034a99c4225ce7487dac6ff0778286b0637f32227195f0547e Pulled
    Container reservas-postgres-1 Running
    Container reservas-app-1 Recreate
    Container reservas-app-1 Recreated
    Container reservas-postgres-1 Healthy
    Container reservas-app-1 Started
    Container reservas-app-1 Healthy
   ==> ghcr.io/federicovaldez14/dyas-devsecops:sha-f720e41@sha256:c664017d1a3b0b034a99c4225ce7487dac6ff0778286b0637f32227195f0547e desplegada y saludable
   NAME                  IMAGE                                                       ... STATUS                    PORTS
   reservas-app-1        ghcr.io/federicovaldez14/dyas-devsecops:sha-f720e41@sha256:c664... Up 16 seconds (healthy)   0.0.0.0:8090->8080/tcp
   reservas-postgres-1   postgres:18.6-alpine                                        ... Up 58 minutes (healthy)   127.0.0.1:5433->5432/tcp
   ==> Prueba de humo contra http://localhost:8090
     ok  health UP
     ok  versión desplegada: {"app":{"version":"1.0.0+sha.f720e41"}}
     ok  sin credenciales responde 401
     ok  reserva creada (3668fbed-d84c-4066-902e-9b4ff74de3ab)
     ok  reserva consultada
     ok  reserva cancelada
   ==> Prueba de humo superada
   ```

   ![Reversión manual en verde (workflow_dispatch)](images/reversion-manual.png)

   Disparada con `workflow_dispatch`: solo corrió **Reversión manual**. CI, publicación y despliegue no se ejecutaron, porque revertir no reconstruye nada: vuelve a desplegar una imagen que ya existe y está firmada.

La prueba de humo verifica que la versión desplegada sea la esperada, así que en verde confirma que volvió la versión anterior.
