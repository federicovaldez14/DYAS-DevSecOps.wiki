# Reflexión final

## 1. Diferencia entre un hallazgo de SAST, uno de SCA y uno del escaneo de la imagen

_(Daniel)_

## 2. ¿Por qué Gitleaks revisa todo el historial y no solo los archivos actuales?

_(Daniel)_

## 3. ¿Por qué el umbral de la imagen es menos estricto que el de las dependencias? ¿Lo endurecerían en su proyecto?

_(Daniel)_


## 4. ¿Qué riesgo introduce el runner autohospedado y cómo lo mitigaron?

El runner ejecuta en nuestra máquina lo que diga el workflow, con acceso a Docker. Docker equivale casi a tener privilegios de administrador sobre el host. Si alguien pudiera abrir un Pull Request que cambie un job a `runs-on: self-hosted`, podría ejecutar comandos en nuestra máquina, leer los secretos de producción o instalar algo persistente. Es la amenaza A7 de `docs/seguridad.md`.

Lo mitigamos así:
- los jobs del runner solo corren en `main`, en tags `v*` y con *Run workflow*, nunca en Pull Requests;
- `main` está protegida por el ruleset: nadie hace push directo, todo pasa por PR con aprobación y los 5 checks en verde;
- como el repositorio es público, los workflows de PRs de contribuidores externos necesitan aprobación;
- el environment `produccion` solo entrega sus secretos a `main` y a los tags `v*`;
- el runner usa un usuario sin privilegios de administrador y la aplicación corre como `uid 10001`, sin capacidades;
- la conexión es saliente: no se abrió ningún puerto de entrada.

Riesgo que queda: un integrante con permiso de escritura que apruebe un PR malicioso. Por eso la revisión del PR también es un control.

**En Orderflow Analytics** el riesgo sería mayor. El repositorio es público y hoy su `ci.yml` corre en `push` y `pull_request` sin distinguir ramas. Si se le agregara un runner autohospedado en el computador del restaurante (donde corren el POS de escritorio, la API y la base H2 con inventario e historial de pedidos), un job mal configurado en un PR podría leer o alterar esos datos. Aplicaríamos lo mismo que en el taller: runner solo para `main` y tags, nunca en PRs; `main` protegida con revisión; secretos en un environment limitado a `main`; y el runner en una máquina o usuario aparte del POS, para que un job no tenga acceso directo al archivo de la base de datos.

## 5. ¿Qué tendrían que cambiar para pasar de despliegue continuo a entrega continua?

Hoy cada cambio que llega a `main` y pasa el pipeline se despliega solo (despliegue continuo). Para pasar a entrega continua, la imagen debe quedar publicada, firmada y lista, pero una persona decide cuándo desplegarla. Bastaría con agregar **Required reviewers** al environment `produccion`: el job **Desplegar y verificar** queda en espera hasta que un integrante lo apruebe. No hay que cambiar el código ni los scripts. Otra opción es desplegar solo con tags `v*` y no con cada push a `main`.

**En Orderflow Analytics** elegiríamos **entrega continua**. El sistema lo usan meseros y cocina durante el servicio: desplegar en plena hora de almuerzo reinicia la API y el POS web que usan las tablets, y una comanda en curso podría fallar. Lo razonable es que cada cambio quede publicado y verificado, y que el administrador apruebe el despliegue (Required reviewers en el environment) fuera del horario de servicio. Para un entorno de pruebas separado sí usaríamos despliegue continuo, porque ahí un reinicio no afecta a nadie.

## 6. ¿Qué ataque evita la verificación de la firma que no evita el escaneo de la imagen?

Trivy revisa **qué contiene** la imagen: paquetes y librerías con vulnerabilidades conocidas. No dice **quién la construyó**. Un atacante con una credencial filtrada de GHCR puede subir una imagen propia con una etiqueta que parece legítima (`sha-manual`, o reemplazando una etiqueta). Esa imagen puede tener una puerta trasera en el código, sin ningún CVE, y Trivy la aprobaría. Es lo que mostramos en el ejercicio 6.

La verificación con cosign comprueba que el **digest** de la imagen lo firmó el workflow `cd.yml` de **este** repositorio, desde `main` o desde un tag, con la identidad OIDC de GitHub Actions. Después se despliega por digest, así que nadie puede cambiar la imagen entre la verificación y el despliegue. Protege la integridad de la cadena de suministro, que es la amenaza de *tampering* en STRIDE. El escaneo cubre las vulnerabilidades conocidas. Los dos controles se complementan.

**En Orderflow Analytics** hoy la imagen se construye en la misma máquina con `docker compose up --build`, así que no hay un registro de por medio. En cuanto se publique en GHCR para desplegarla en el computador del restaurante, cualquiera con una credencial del registro podría reemplazarla por una que, por ejemplo, altere los movimientos de inventario o los totales de la analítica, sin ningún CVE que Trivy detecte. Firmar en el pipeline y verificar el digest antes de desplegar es lo que cierra esa puerta.
