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

   ```text
   <pegar del log de "Prueba de carga del SLO": ✗ 'p(95)<500' p(95)=... ms>
   <pegar del log de "Reversión automática": ==> Reversión a ... / ==> Prueba de humo superada>
   ```

   `[CAPTURA: ejecución con "Desplegar y verificar" en rojo y el paso "Reversión automática" en verde]`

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

   ```text
   <pegar del log: ==> Firma válida ... / versión desplegada: {"app":{"version":"1.0.0+sha.f720e41"}} / ==> Prueba de humo superada>
   ```

   `[CAPTURA: ejecución "Reversión manual" en verde]`

La prueba de humo verifica que la versión desplegada sea la esperada, así que en verde confirma que volvió la versión anterior.
