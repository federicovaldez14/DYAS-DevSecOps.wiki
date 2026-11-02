# Cadena de suministro y desempeño (opcional)

## Firma de las imágenes y SBOM

Cada imagen que publica el job **Publicar la imagen en GHCR** se firma con cosign **sin llaves**: el certificado lo emite Sigstore a partir de la identidad OIDC del workflow `cd.yml` de este repositorio. Además se adjunta el SBOM (CycloneDX) como atestación firmada. Antes de desplegar, `scripts/verificar-firma.sh` comprueba esa identidad y devuelve la referencia fijada por digest (`imagen:sha-...@sha256:...`), que es la que se despliega.

Evidencia en el pipeline: el paso **Verificar la firma de la imagen** pasó en todos los despliegues ([PR #1](https://github.com/federicovaldez14/DYAS-DevSecOps/actions/runs/41505223772), [PR #2](https://github.com/federicovaldez14/DYAS-DevSecOps/actions/runs/41510821740), [tag v1.1.0](https://github.com/federicovaldez14/DYAS-DevSecOps/actions/runs/41512385997), [ejercicio 5](https://github.com/federicovaldez14/DYAS-DevSecOps/actions/runs/41513452761), [revert](https://github.com/federicovaldez14/DYAS-DevSecOps/actions/runs/41516279409)) y en la [reversión manual](https://github.com/federicovaldez14/DYAS-DevSecOps/actions/runs/41515220380).

Salida del paso **Verificar la firma de la imagen** en el primer despliegue ([ejecución del PR #1](https://github.com/federicovaldez14/DYAS-DevSecOps/actions/runs/41505223772)): la firma es válida y el script devuelve la referencia por **digest**, que es exactamente la que se despliega en el paso siguiente.

```text
==> Firma válida: ghcr.io/federicovaldez14/dyas-devsecops@sha256:c664017d1a3b0b034a99c4225ce7487dac6ff0778286b0637f32227195f0547e
==> ghcr.io/federicovaldez14/dyas-devsecops:sha-f720e41@sha256:c664017d1a3b0b034a99c4225ce7487dac6ff0778286b0637f32227195f0547e desplegada y saludable
```

El mismo script se puede correr a mano (Paso 11.5) en cualquier máquina con Docker:

```sh
GITHUB_REPOSITORY=federicovaldez14/DYAS-DevSecOps scripts/verificar-firma.sh ghcr.io/federicovaldez14/dyas-devsecops:sha-aaaaf9e
```

Con `GITHUB_REPOSITORY` apuntando a otro repositorio, la misma imagen da `FIRMA NO VÁLIDA`: la firma no solo dice que la imagen está firmada, sino **quién** la firmó.

**Lección del ejercicio 5:** en el primer intento de esa ejecución falló el paso de firma por un error transitorio de Sigstore y no se publicó ni desplegó nada; se reejecutó y pasó. La firma sin llaves elimina el riesgo de que se filtre una llave privada, a cambio de depender de un servicio externo (Fulcio y Rekor) en cada publicación.

## Métricas DORA

[Ejecución de *Métricas DORA*](https://github.com/federicovaldez14/DYAS-DevSecOps/actions/runs/41517317895) del 2026-11-02, calculada sobre el historial de `cd.yml` (job contado: *Desplegar y verificar*).

Despliegues revisados: 4 (exitosos: 3, fallidos: 1).

| Métrica | Valor | Interpretación |
|---|---|---|
| Frecuencia de despliegue | 3 despliegues exitosos por semana | Todo el historial es de un solo día de trabajo; en la escala de DORA es una frecuencia alta, pero con tan pocas muestras solo muestra que el pipeline despliega cada fusión sin pasos manuales. |
| Tiempo de espera de los cambios (mediana) | 8 min | Del commit a producción: lo que tarda el pipeline completo (CI, publicación y firma, despliegue, humo y SLO). No incluye el tiempo de revisión del PR. |
| Tasa de fallos de los cambios | 25 % | 1 de 4 despliegues falló: el del ejercicio 5, que incumplió el SLO. Es un fallo provocado a propósito; sin él la tasa sería 0 %. |
| Tiempo de restauración (mediana) | 13 min | Desde el despliegue fallido hasta el siguiente despliegue exitoso (el del `git revert`, PR #4). El servicio en realidad nunca quedó con la versión mala: la reversión automática volvió a 1.1.0 en el mismo job; esta métrica mide hasta que `main` volvió a desplegarse en verde. |

**Para discutir:** si se subiera el umbral de cobertura y el pipeline tardara más, empeoraría el *tiempo de espera de los cambios*. Que la prueba de carga detecte en el pipeline un problema que antes llegaba a producción sube la *tasa de fallos* que mide el pipeline, pero baja el impacto real para los usuarios y el *tiempo de restauración*, porque la reversión es automática.
