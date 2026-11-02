# Reflexión final

## 1. Diferencia entre un hallazgo de SAST, uno de SCA y uno del escaneo de la imagen

El SAST, el SCA y el escaneo de la imagen buscan problemas de seguridad, pero cada uno mira algo distinto, y de eso depende quién lo puede corregir y cómo.

- **SAST (CodeQL)** analiza el código que escribió el equipo, sin ejecutarlo. En el taller encontró H-01: `java/spring-disabled-csrf-protection` (severidad 8.8) en `SeguridadConfig.java`, porque la protección CSRF está desactivada. Se corrige editando nuestro propio código o se acepta con una justificación escrita en `docs/seguridad.md`. Es lo que se vio en el ejercicio 4.
- **SCA (Trivy sobre dependencias)** revisa las librerías de terceros que declara el `pom.xml`, incluidas las transitivas. En el ejercicio 1, al agregar `commons-text 1.9`, apareció el CVE-2022-42889, y también detectó H-03 (Tomcat) y H-04 (Jackson). Se corrige subiendo la versión de la librería.
- **Escaneo de imagen (Trivy sobre la imagen Docker)** revisa todo lo que quedó empaquetado: el JAR y también el sistema operativo con sus paquetes. En el taller aparece como H-05: la imagen base `eclipse-temurin` trae paquetes de Ubuntu 24.04 con vulnerabilidades MEDIUM y LOW. Se corrige cambiando o actualizando la imagen base.

La diferencia práctica es quién escribió lo que se analiza. El SAST ve código propio, el SCA ve código ajeno que elegimos usar, y la imagen ve además lo que trae el sistema operativo, que ni el SAST ni el SCA revisan. El ejercicio 1 lo detectaron el SCA y la imagen a la vez, pero H-01 solo lo podía encontrar el SAST y H-05 solo el escaneo de la imagen.

En Orderflow Analytics el SAST serviría para revisar el código propio de la API, por ejemplo si una consulta a la base H2 arma el SQL concatenando texto que llega de una tablet. El SCA revisaría las librerías de las que depende el POS y la API, y el escaneo de imagen revisaría lo que quede dentro de la imagen que hoy se construye con `docker compose up --build`. Hoy su `ci.yml` no los aplica, así que ninguno de esos tres tipos de hallazgo se vería hasta que alguien los explotara.

## 2. ¿Por qué Gitleaks revisa todo el historial y no solo los archivos actuales?

Porque Git guarda cada commit, y borrar un secreto del archivo no lo borra del repositorio. En el ejercicio 2 se agregó una llave a `application.properties` y, en un segundo commit, se borró esa línea. Aun así, el job **Secretos (Gitleaks)** siguió fallando: el archivo actual estaba limpio, pero el commit anterior seguía teniendo la llave, y cualquiera que clone el repositorio la puede recuperar con `git log -p`.

Por eso el job descarga todo el historial (`fetch-depth: 0`) y revisa cada commit, no solo el estado final. Si solo mirara los archivos actuales, el pipeline pasaría en verde con una llave filtrada todavía accesible.

La consecuencia es que una llave que llegó al historial se da por comprometida: hay que revocarla y generar otra, no basta con borrarla. En el taller esto es la razón por la que las claves de los usuarios de la API llegan por GitHub Secrets y nunca pasan por un commit.

En Orderflow Analytics el riesgo es mayor porque el repositorio es público: una clave que se subiera por error (de la base de datos, de un servicio externo o de la analítica) quedaría visible para cualquiera, y borrarla en el commit siguiente no la quitaría del historial. Habría que agregar Gitleaks sobre todo el historial en su `ci.yml` y, si ya hubo algún secreto en un commit anterior, tratarlo como comprometido y rotarlo.

## 3. ¿Por qué el umbral de la imagen es menos estricto que el de las dependencias? ¿Lo endurecerían en su proyecto?

En el taller, el SCA bloquea vulnerabilidades HIGH o CRITICAL con corrección, y el escaneo de la imagen bloquea solo las CRITICAL con corrección. La razón está en lo que cada control puede arreglar:

- Las dependencias las controla el equipo desde el `pom.xml`. Si existe una versión corregida, subirla es posible, como se hizo con Tomcat (H-03) y Jackson (H-04).
- La imagen incluye paquetes del sistema operativo de la imagen base. El hallazgo H-05 registra que trae vulnerabilidades MEDIUM y LOW sin corrección publicada. El equipo no las puede arreglar, y un umbral más estricto dejaría el pipeline en rojo por algo fuera de su control.

El riesgo que queda se compensa con otras medidas: Dependabot propone las nuevas versiones de la imagen base y el reporte completo de la imagen se guarda como artefacto (`reporte-imagen`).

**¿Lo endurecerían?** En el taller lo mantenemos como está. Las críticas con corrección ya se bloquean, y las que quedan son de baja severidad y sin solución disponible, así que endurecerlo solo frenaría despliegues. Lo revisaríamos si el servicio se expusiera a Internet (hoy no lo está, ver H-07) o cuando la imagen base se actualice con regularidad.

En Orderflow Analytics, si se agregara el escaneo de imagen, empezaríamos con el mismo umbral para no bloquear al equipo con hallazgos que no puede corregir. Pero como el sistema lo usan meseros y cocina durante el servicio, lo endureceríamos hasta HIGH con corrección en cuanto la imagen base se mantenga al día, porque ahí una vulnerabilidad explotable afectaría a la operación del restaurante.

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
