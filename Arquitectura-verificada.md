# Arquitectura verificada

## Reglas de ArchUnit

_(Daniel: las 4 reglas y su relación con el ADR-001, evidencia en verde y la del ejercicio 3 en rojo y recuperada)_

## Cobertura del dominio

_(Daniel: umbral de 80 % y captura de JaCoCo)_

## SLO con k6

**SLO:** el 95 % de las peticiones responde en menos de 500 ms y menos del 1 % falla. Está escrito como `thresholds` en `perf/slo.js`. La prueba genera 20 iteraciones por segundo durante 30 segundos: 4 de cada 5 consultan reservas y 1 crea y cancela una. Si un umbral no se cumple, k6 termina con el código 99 y falla el job **Desplegar y verificar**.

### En verde contra el entorno desplegado

- Ejecuciones en verde: [PR #1](https://github.com/federicovaldez14/DYAS-DevSecOps/actions/runs/41505223772), [PR #2](https://github.com/federicovaldez14/DYAS-DevSecOps/actions/runs/41510821740), [tag v1.1.0](https://github.com/federicovaldez14/DYAS-DevSecOps/actions/runs/41512385997) y [revert](https://github.com/federicovaldez14/DYAS-DevSecOps/actions/runs/41516279409). En todas, el paso *Prueba de carga del SLO (k6)* pasó contra el sistema desplegado en el runner.
- Paso *Prueba de carga del SLO* en el despliegue del PR #1: **p95 = 21,16 ms** (umbral 500 ms), **0 % de errores** y 100 % de checks:

```text
█ THRESHOLDS

    checks
    ✓ 'rate>0.99' rate=100.00%
    http_req_duration
    ✓ 'p(95)<500' p(95)=21.16ms
    http_req_failed
    ✓ 'rate<0.01' rate=0.00%
```

- Artefactos de la ejecución: `reporte-slo` (resumen de k6) junto con los reportes de los controles de CI y el SBOM de la imagen:

![Artifacts de la ejecución del PR #1](images/artifacts-pr1.png)

### En rojo (ejercicio 5)

Se fusionó ([PR #3](https://github.com/federicovaldez14/DYAS-DevSecOps/pull/3), [ejecución](https://github.com/federicovaldez14/DYAS-DevSecOps/actions/runs/41513452761)) una versión con `Thread.sleep(600)` en `listar`. Las pruebas pasaron porque no miden tiempos, pero en el entorno desplegado:

**p95 = 613,71 ms** (umbral 500 ms); k6 terminó con código 99 y el job falló:

```text
█ THRESHOLDS

    checks
    ✓ 'rate>0.99' rate=100.00%
    http_req_duration
    ✗ 'p(95)<500' p(95)=613.71ms
    http_req_failed
    ✓ 'rate<0.01' rate=0.00%
```

El detalle de la reversión está en [[Reversión|Reversion]].
