# PetStoreAutomation

Proyecto de automatización web de JPetStore con Java, Selenium y Cucumber.
El entorno de trabajo utiliza macOS, Java 21 y el wrapper de Gradle 9.6.0.

El catálogo del entorno de pruebas está en
[petstore.octoperf.com/catalog](https://petstore.octoperf.com/catalog).

## Raíz del proyecto

Abre la carpeta que contiene `build.gradle`, `settings.gradle` y `gradlew`.
En esta Mac, la ubicación actual es:

```bash
cd /Users/dessireesanchez/Proyectos/PetStoreAutomation
```

La configuración de Java y Gradle utiliza archivos del proyecto y detección
de JDK, sin fijar rutas personales. Si mueves la carpeta, ejecuta los comandos
desde su nueva ubicación.

## Preparar Java

Esta Mac tiene SDKMAN y Temurin 21.0.10 instalados. El archivo `.sdkmanrc`
selecciona esa versión para la terminal del proyecto. Desde la raíz, ejecuta:

```bash
sdk env
java -version
./gradlew --version
```

Si `sdk` no está disponible en la terminal, carga SDKMAN antes de ejecutar
los comandos anteriores:

```bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
```

En otra Mac con SDKMAN, `sdk env install` instala la versión declarada si falta.
La activación con `sdk env` se repite en cada terminal nueva; no cambia el JDK
predeterminado de otros proyectos.

Después de activar el entorno, `java -version` y `Launcher JVM` deben mostrar
Java 21. `Daemon JVM` debe indicar Java 21 y el archivo
`gradle/gradle-daemon-jvm.properties` como origen de la selección.

Ese archivo exige un JDK 21 instalado y tiene prioridad sobre
`org.gradle.java.home`, incluso si tu configuración global de Gradle apunta
a Java 25. La toolchain de `build.gradle` también exige Java 21 para compilar
y ejecutar los tests. La compilación utiliza UTF-8 y genera bytecode de Java 21.

La selección del daemon sigue el mecanismo nativo de
[criterios JVM de Gradle](https://docs.gradle.org/current/userguide/gradle_daemon.html#sec:daemon_jvm_criteria).

## Usar Gradle

Ejecuta `./gradlew` desde la raíz. El wrapper fija Gradle 9.6.0; no hace falta
instalar ni seleccionar un Gradle global. La primera ejecución puede descargar
esa distribución y las dependencias.

Para comprobar las instalaciones Java que detecta Gradle, ejecuta:

```bash
./gradlew javaToolchains
```

`gradle/gradle-daemon-jvm.properties` se regenera con
`./gradlew updateDaemonJvm`. La configuración utiliza los JDK instalados y no
incluye URLs ni repositorios para descargar Java. En Windows, utiliza
`gradlew.bat` con un JDK 21 instalado. `.gitattributes` conserva los finales de
línea adecuados para ambos lanzadores cuando se utiliza Git.

## Abrir el proyecto en IntelliJ IDEA

Abre la raíz `PetStoreAutomation` e importa el proyecto Gradle.
Configura el JDK antes de sincronizar las dependencias:

1. Abre **File > Project Structure > Project**.
2. En **SDK**, agrega el JDK desde
   `~/.sdkman/candidates/java/21.0.10-tem` y asígnale el nombre `21`.
3. Selecciona ese SDK y el nivel de lenguaje **21**, sin opciones preview.
4. En **Settings > Build, Execution, Deployment > Build Tools > Gradle**,
   selecciona el wrapper del proyecto y **Project SDK** como **Gradle JVM**.
5. Recarga el proyecto Gradle.

Los archivos del proyecto referencian el SDK `21`. Si IntelliJ todavía no lo
tiene registrado, debes agregarlo con los pasos anteriores.

## Comprobar la compilación

Compila los fuentes principales y los de pruebas desde la raíz del proyecto:

```bash
./gradlew testClasses
```

Para reconstruir desde cero, utiliza `./gradlew clean testClasses`. Chrome debe
estar instalado para ejecutar los escenarios web; `DriverManager` utiliza
`ChromeDriver`. Selenium Manager puede resolver el driver compatible.

## Ejecutar Cucumber

La suite [`RunCucumberTest`](src/test/java/runner/RunCucumberTest.java) es el
runner: el punto de entrada que reúne y ejecuta los escenarios. Utiliza JUnit
Platform para buscar los archivos `.feature` bajo `src/test/resources/Feature`
y sus implementaciones en los paquetes `steps` y `hook`. Cucumber utiliza el
BOM 7.18.0 y JUnit el BOM 5.10.2, la versión empleada por ese motor de
Cucumber. La configuración sigue la
[suite recomendada por Cucumber](https://github.com/cucumber/cucumber-jvm/blob/v7.18.0/cucumber-junit-platform-engine/README.md#suites-with-different-configurations).

Para ejecutar los escenarios con Chrome desde la raíz, utiliza:

```bash
./gradlew test
```

Para ejecutar el escenario técnico de User ID, utiliza:

```bash
./gradlew test --tests runner.RunCucumberTest -PcucumberTags="@userId" --rerun-tasks
```

Puedes combinar etiquetas con `and`, `or` y `not`, por ejemplo,
`-PcucumberTags="@signup and not @technical"`. Para filtrar por el nombre
del escenario, utiliza una expresión regular:

```bash
./gradlew test --tests runner.RunCucumberTest -PcucumberName="Generar y completar el User ID desde la tabla"
```

En este motor, la expresión debe coincidir con el nombre completo. Para buscar
una parte, utiliza `.*`, por ejemplo, `-PcucumberName=".*desde la tabla.*"`.

Si indicas ambos filtros, el escenario debe cumplir los dos. `--rerun-tasks`
fuerza una nueva ejecución cuando Gradle considera las pruebas actualizadas.

Para comprobar que Cucumber encuentra el escenario y sus definiciones de
pasos sin abrir Chrome ni ejecutar los hooks o las acciones, utiliza:

```bash
./gradlew test --tests runner.RunCucumberTest -PcucumberDryRun=true
```

El modo simulación no valida el registro, los resultados esperados ni el código
interno de los pasos. Tampoco comprueba que el método del formulario reciba
correctamente la tabla de datos. La ejecución normal permanece activa por
defecto; el modo simulación solo se habilita para el comando que incluye la
propiedad `cucumberDryRun=true`. Puedes combinarla con los filtros anteriores.

Gradle reenvía estas opciones al proceso Java que ejecuta los tests:

| Opción de Gradle | Propiedad de Cucumber | Valor predeterminado |
| --- | --- | --- |
| `-PcucumberDryRun=true` | `cucumber.execution.dry-run` | `false` |
| `-PcucumberTags="@userId"` | `cucumber.filter.tags` | Sin filtro |
| `-PcucumberName="expresión"` | `cucumber.filter.name` | Sin filtro |

También puedes pasar las propiedades de Cucumber mediante `-D`, por ejemplo,
`./gradlew test -Dcucumber.filter.tags="@userId"`. Si defines la misma opción
con `-P` y `-D`, tiene prioridad `-P`.

Para ejecutar desde IntelliJ, abre `RunCucumberTest.java` y utiliza el icono
de ejecución junto a la clase. También puedes crear una configuración Gradle
con `test -PcucumberTags="@userId"`. Las opciones `-P` pertenecen a Gradle;
si ejecutas directamente la suite como JUnit, usa las propiedades `-D` en
**VM options**. Para simular allí, agrega
`-Dcucumber.execution.dry-run=true`.

### Reportes

Cada ejecución genera reportes locales, además del resumen de consola:

| Reporte | Archivo |
| --- | --- |
| Cucumber HTML, con escenarios y pasos | `build/reports/cucumber/cucumber.html` |
| Cucumber JSON, para otras herramientas | `build/reports/cucumber/cucumber.json` |
| Cucumber JUnit XML, para integración continua | `build/reports/cucumber/cucumber.xml` |
| Gradle HTML | `build/reports/tests/test/index.html` |

Los reportes corresponden a la última ejecución y sus filtros; una simulación
también los sobrescribe y no demuestra que las acciones web funcionen. Los
reportes de Gradle se generan al ejecutar desde Gradle. Al ejecutar directamente
la clase en IntelliJ, usa la raíz del proyecto como **Working directory** para
conservar las rutas de los reportes Cucumber. `./gradlew clean` elimina los
archivos generados bajo `build/`.

## Estado de los tests

La cobertura web contiene 39 ejecuciones: dos en `CreateUser.feature`,
25 en `RegistrationValidation.feature` y 12 en `SignIn.feature`.
El escenario técnico `@userId` genera un identificador a partir de la tabla,
verifica el valor en el formulario y lo sustituye por un valor explícito.
Ese escenario y el recorrido `TC-SIGNUP-01` usan **Sign In → Register Now**
y comprueban que el formulario esté visible.

Para ejecutar el escenario técnico de User ID en macOS, utiliza:

```bash
./gradlew test --tests runner.RunCucumberTest -PcucumberTags="@userId" --rerun-tasks
```

Este comando aplica el filtro al proceso Java de pruebas sin configurar
`JAVA_TOOL_OPTIONS` para todas las JVM. En esta suite con
JUnit Platform, `CUCUMBER_FILTER_TAGS=@userId` no filtró los escenarios durante
la verificación del 9 de noviembre de 2026.

El paso `completa el formulario con los siguientes datos:` ya recibe la
`DataTable` de Gherkin. Usa `asMaps(String.class, String.class)` para leer cada
fila por sus encabezados `Campo` y `Valor`. Comprueba que exista al menos una
fila de datos, que los encabezados sean los esperados y que cada campo y valor
contengan texto. Completa y verifica los campos del registro: la indicación
`U + 9 caracteres alfanuméricos generados` produce un identificador con ese
formato mediante Commons Lang, ya declarado en el proyecto. Si la tabla trae
un valor explícito, lo utiliza tal como está. Sustituye `{timestamp}` en Email
y conserva los datos en la instancia de pasos del escenario para el login.
La comprobación del email exige `qa_user_` seguido de dígitos y el dominio
`testpetstore.com`, evitando aprobar un placeholder sin resolver.

La prueba de tabla comprueba el formato generado, su igualdad con el
contenido del campo y su sustitución por `UQA0000003`.

`TC-SIGNUP-01` completa los doce campos, comprueba las preferencias
por defecto (`english`, `FISH`, MyList y MyBanner desmarcados) y pulsa
**Save Account Information**. Comprueba la ruta `/catalog` con **Sign In**
visible y sin **Sign Out** ni **My Account**. Después inicia sesión con el
User ID y la contraseña recién registrados y comprueba **Sign Out**,
**My Account** y el saludo con el nombre ingresado. Lee además el User ID
exacto desde **My Account** y vuelve a catálogo. Estas aserciones
sustituyen la comprobación anterior del texto `docs`.

Para ejecutar únicamente este recorrido real, utiliza su ID:

```bash
./gradlew test --tests runner.RunCucumberTest '-PcucumberName=TC-SIGNUP-01.*' --rerun-tasks
```

El recorrido crea una cuenta sintética en JPetStore; la suite completa prepara
otras cuentas dentro de los escenarios que las necesitan.
La prueba `@userId` solo escribe campos y no guarda cuentas. Los reportes
quedan en las rutas indicadas arriba; el modo simulación no crea cuentas.

`RegistrationValidation.feature` cubre duplicados, confirmación distinta,
complejidad y límites de contraseña, doce campos obligatorios y conservación
del formulario ante error. La ausencia de sesión automática (`@TC-SIGNUP-12`)
se comprueba en `TC-SIGNUP-01`. `SignIn.feature` cubre acceso por User ID y
email, rechazos, campos vacíos, máscara de contraseña, presencia de Remember Me
y cierre de sesión. `@TC-SIGNIN-01` selecciona la prueba de email y el recorrido
de cierre de sesión, que primero verifica el acceso válido por User ID.
Las cuentas se crean y verifican por UI dentro del escenario que las requiere.

Los incumplimientos de JPetStore conservan sus expectativas y hacen fallar
la prueba. Un HTTP 500 no se considera un rechazo funcional válido. Los
mensajes de registro deben explicar el motivo correspondiente; los tests
no se limitan a aceptar cualquier texto de error. Las comprobaciones de
persistencia de Remember Me siguen bloqueadas por la ausencia del control.
La prueba de vencimiento a los catorce días está excluida.

### Datos de contraseña y evidencia

Las contraseñas de prueba se generan en memoria con `SecureRandom` durante
la ejecución. Java y Gherkin contienen reglas y descriptores, sin valores
literales de credenciales. La tabla del recorrido principal usa
`contraseña generada del escenario` para contraseña y confirmación. Los
ejemplos de frontera indican longitud o regla que debe incumplirse.

Las pruebas de `PasswordDataTest` comprueban la forma de los datos generados
y la redacción de diagnósticos. Los valores se registran solo durante el
escenario para ocultarlos en mensajes; ese registro se limpia al terminar.
Un fallo adjunta URL, texto visible y una captura al reporte Cucumber. La
captura se omite si pudiera mostrar una credencial. Los informes detallados
de resultados y defectos se conservan localmente en `IA/local/`.

### Ejecución durante el desarrollo

Las etiquetas separan funcionalidad, prioridad y propósito. Sus cantidades
incluyen las variantes de `Examples`, no solo las definiciones de escenarios:

| Filtro | Variantes | Selección |
| --- | ---: | --- |
| `@web` | 39 | Todos los escenarios web. |
| `@alta` o `@regression` | 38 | Casos funcionales del alcance acordado. |
| `@signup` | 27 | Registro, incluido el caso técnico. |
| `@signup and not @technical` | 26 | Casos funcionales de registro. |
| `@signin` | 12 | Login y sesión. |
| `@smoke` | 1 | Registro con preferencias por defecto y sin sesión automática. |
| `@technical` o `@userId` | 1 | Generación y sustitución de User ID, sin guardar la cuenta. |

`@alta` expresa prioridad funcional; `@smoke` selecciona una comprobación
breve del registro. Ninguno depende del resultado aprobado o fallido de
la última ejecución. Los casos que reproducen defectos siguen incluidos.
El smoke cubre en un solo recorrido los objetivos de TC-SIGNUP-01 y
TC-SIGNUP-12.

Para ejecutar solo smoke, utiliza:

```bash
./gradlew test --tests runner.RunCucumberTest -PcucumberTags=@smoke --rerun-tasks
```

Ejecuta primero el escenario concreto, después el bloque afectado si cambia
código compartido y al finalizar una ejecución general. Para seleccionar
una sola variante web, utiliza el runner y el nombre completo o su regex:

```bash
./gradlew test --tests runner.RunCucumberTest '-PcucumberName=TC-SIGNIN-02.*User ID' --rerun-tasks
```

Para ejecutar las pruebas de datos sin abrir Chrome, utiliza:

```bash
./gradlew test --tests data.PasswordDataTest --rerun-tasks
./gradlew test --tests page.RegistrationErrorReasonTest --rerun-tasks
```

Para ejecutar un bloque web, utiliza etiquetas:

```bash
./gradlew test --tests runner.RunCucumberTest -PcucumberTags=@signin --rerun-tasks
./gradlew test --tests runner.RunCucumberTest -PcucumberTags=@validacionRegistro --rerun-tasks
```

Al terminar, `./gradlew test --rerun-tasks` ejecuta la cobertura completa,
incluidos los casos que reproducen defectos. Gradle también puede listar
escenarios filtrados como `SKIPPED`; esos escenarios no abren el navegador
ni realizan acciones. La suite completa conserva los fallos del producto,
por lo que no se debe interpretar un build fallido como un fallo automático
del código de pruebas sin revisar el resultado y la evidencia de cada caso.

En la general final del 12 de noviembre de 2026 se ejecutaron 42 escenarios
web: 16 aprobados y 26 fallidos frente a los requisitos documentados. Las
30 pruebas unitarias del soporte pasaron. Los fallos se agruparon en nueve
hallazgos en el informe local. El acceso que muestra sesión al enviar ambos
campos de login vacíos se recomienda como primera revisión. TC-SIGNUP-11
no pudo comprobar conservación de datos porque el email duplicado no provocó
el error requerido. No hubo omisiones ni fallos de cierre del navegador.
