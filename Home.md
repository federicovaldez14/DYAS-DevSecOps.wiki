# Taller de DevSecOps y Despliegue Continuo

## Integrantes

| Nombre | Correo institucional | Responsabilidad en el taller |
|---|---|---|
| Federico Valdez Muñoz | federicovamu@unisabana.edu.co | Configuración de GitHub (ruleset, Dependabot, environment y secretos), runner autohospedado, despliegue continuo, reversión y métricas DORA |
| Daniel Sanabria | danielsansol@unisabana.edu.co | Verificación local, controles de seguridad (ejercicios 1 a 4), reglas de arquitectura |

## Propósito

El objetivo del taller es construir un pipeline de entrega continua y segura para un servicio de reservas de salas de estudio (Java 21, Spring Boot, PostgreSQL y arquitectura hexagonal). Un cambio solo llega a producción si cumple todas estas condiciones:

1. compila y pasa las pruebas unitarias y de integración,
2. respeta las reglas de la arquitectura hexagonal (ArchUnit),
3. no introduce vulnerabilidades ni secretos (CodeQL, Trivy y Gitleaks),
4. lo construyó y firmó el propio pipeline (cosign),
5. una vez desplegado, pasa la prueba de humo y cumple el SLO (k6).

Si la versión nueva falla después de desplegarse, el pipeline vuelve solo a la versión anterior.

## Enlaces

- Repositorio: https://github.com/federicovaldez14/DYAS-DevSecOps
- Ejecuciones del pipeline: https://github.com/federicovaldez14/DYAS-DevSecOps/actions
- Imagen publicada: https://github.com/federicovaldez14/DYAS-DevSecOps/pkgs/container/dyas-devsecops

## Páginas

- [[El pipeline|El-pipeline]]
- [[Arquitectura verificada|Arquitectura-verificada]]
- [[Controles de seguridad|Controles-de-seguridad]]
- [[Despliegue]]
- [[Reversión|Reversion]]
- [[Cadena de suministro y desempeño|Cadena-de-suministro]]
- [[Reflexión final|Reflexion]]
