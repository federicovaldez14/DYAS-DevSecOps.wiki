# Arquitectura verificada

## Reglas de ArchUnit

La arquitectura hexagonal del servicio (ADR-001) se verifica con pruebas de ArchUnit (`ArquitecturaTest`) que corren en cada build. Si alguien rompe una frontera, el pipeline se detiene aunque el código compile y las pruebas de negocio pasen.

| Regla | Prueba | Qué exige | Decisión del ADR-001 de la que sale |
|---|---|---|---|
| 1 | `dominioNoDependeDeCapasExternas` | El dominio no depende de `aplicacion`, `adaptadores` ni `configuracion` | El dominio es el centro del hexágono y solo puede depender de Java estándar |
| 2 | `dominioNoDependeDeFrameworks` | El dominio no usa Spring, JPA, Hibernate, Bean Validation ni Jackson | Las reglas de negocio deben poder probarse sin base de datos ni servidor web |
| 3 | `aplicacionSoloDependeDelDominioYDeSusPuertos` | La capa de aplicación solo usa el dominio, sus puertos y Java estándar | Los casos de uso hablan con el exterior únicamente a través de puertos (`GestionarReservas` y `RepositorioReservas`) |
| 4 | `adaptadoresAisladosEntreSi` | Los adaptadores dependen hacia adentro y no se conocen entre sí (`onionArchitecture`) | Se puede cambiar la entrada (REST) o el almacenamiento (PostgreSQL) sin tocar la otra |

El paquete `configuracion` es una excepción a propósito: es la raíz de composición, donde se conectan los casos de uso con los adaptadores, por eso puede conocer todas las capas.

### Evidencia en verde (Paso 2)

```
mvn -B test -Dtest=ArquitecturaTest -Dsurefire.failIfNoSpecifiedTests=false
```

<img width="1186" height="287" alt="3" src="https://github.com/user-attachments/assets/9d989318-1303-4bce-bae7-25328eae0a63" />


### Ejercicio 3: regla rota y recuperación

En el PR #10 se reemplazó la validación de `registradaPor` en `Reserva.java` por `StringUtils.hasText(...)` de Spring. El código compilaba y las pruebas de negocio pasaban, pero se rompió la regla 2:

```
Tests run: 4, Failures: 1
ArquitecturaTest.dominioNoDependeDeFrameworks
Method <...dominio.Reserva.nueva(...)> calls method <org.springframework.util.StringUtils.hasText(java.lang.String)> in (Reserva.java:61)
BUILD FAILURE
```

**Rojo en el PR:**

<img width="716" height="507" alt="5" src="https://github.com/user-attachments/assets/8efd8fbb-a917-4c5d-a478-cbc05e280ba4" />


**Recuperación** (`git revert HEAD` en la misma rama y el check volvió a verde):

<img width="1840" height="836" alt="EJ4" src="https://github.com/user-attachments/assets/5e4d6360-9fce-494a-8c19-04966266e0ea" />


Pull Request (cerrado sin fusionar): https://github.com/federicovaldez14/DYAS-DevSecOps/pull/10

Lo que muestra el ejercicio: una sola llamada a una utilidad de Spring dentro del dominio ya rompe su independencia, y ArchUnit lo detecta solo, sin que nadie tenga que revisarlo a ojo.

## Cobertura del dominio

El `pom.xml` fija el umbral en la propiedad `jacoco.cobertura.dominio` con valor `0.80`. Si la cobertura del paquete `dominio` baja de 80 %, `mvn verify` falla y el job **Build, pruebas, cobertura y arquitectura** queda en rojo. Se mide solo el dominio porque ahí viven las reglas de negocio. El pipeline también escribe la cobertura de líneas del dominio en el resumen de cada ejecución y publica el reporte completo en el artefacto `reportes-pruebas`.

Cobertura obtenida: ESCRIBE AQUÍ el porcentaje de la fila `dominio` en JaCoCo

<img width="1110" height="265" alt="1" src="https://github.com/user-attachments/assets/dbf4b33d-9ba8-4e40-a69e-ea04b928d653" />

<img width="1112" height="276" alt="2" src="https://github.com/user-attachments/assets/4fdcf062-b66c-46c6-9699-c51c1506cdaa" />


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
