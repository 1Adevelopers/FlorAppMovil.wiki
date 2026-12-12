# Pruebas Unitarias de Red y Repositorio con MockWebServer (`ContactoRepositoryTest`)

Esta sección documenta las **pruebas unitarias del repositorio de Contacto** (`ContactoRepository`). Verifican cómo reacciona la app ante distintas respuestas HTTP del servidor **sin requerir el backend Django activo ni un dispositivo físico conectado**, gracias a **MockWebServer**.

| Dato | Valor |
| :--- | :--- |
| Herramienta | MockWebServer (`com.squareup.okhttp3:mockwebserver:4.11.0`) |
| Lenguaje / framework | Java 17 + JUnit 4 |
| Tipo de prueba | Unitaria en JVM (corre en la PC; **teléfono físico y backend Django NO requeridos**) |
| ID automatización | `AUT-UNIT-04` y `AUT-UNIT-05` (integrados en la suite JVM `[P3-01]`) |
| Clase probada | `com.ispc.florappmovil.data.ContactoRepository` |
| Clase de test | `app/src/test/java/com/ispc/florappmovil/data/ContactoRepositoryTest.java` |
| Endpoint involucrado | `POST api/interacciones/` (formulario de contacto) |
| Responsables | Eric Heredia / Darío Bosque |
| Reporte | [ContactoRepositoryTest](https://drive.google.com/file/d/1FtkTZbjHKSw08aqF9ZfVUxMHPmfxcmWI/view?usp=sharing)<br>[ContactoViewModelTest](https://drive.google.com/file/d/17nYQpdXHt4p1GY37KV6NFsyh5tsCLze_/view?usp=sharing) |

---

## 1. ¿Qué es MockWebServer?

MockWebServer es un **servidor HTTP simulado** que se levanta en memoria dentro del propio test, en la JVM de la PC. Antes de cada prueba se le indica **qué código y cuerpo HTTP debe responder** (por ejemplo `200 OK` o `500 Internal Server Error`) y luego se verifica tanto la reacción del repositorio como la estructura exacta de la petición enviada por Retrofit.

```text
ContactoRepositoryTest ──► ContactoRepository ──► Retrofit ──► MockWebServer (servidor local en JVM)
   "respondé 500"            envía el formulario      POST          responde lo que le indicó el test
```

**Ventajas frente a probar contra Django:**

| Con el backend real | Con MockWebServer |
| :--- | :--- |
| Hay que encender Django y la base de datos | No necesita ningún servidor ni base de datos encendida |
| Es difícil forzar un error `500` controlado | Se elige la respuesta exacta (`200`, `201`, `400`, `500`…) |
| El resultado depende de la red Wi-Fi y los datos | Resultado determinista y 100 % repetible |
| Mayor tiempo de arranque y red | Se ejecuta en milisegundos dentro de la JVM |

---

## 2. Capa probada: el repositorio

El **repositorio** es la clase encargada de comunicarse con la API REST. Las pantallas (`ContactoActivity`) y el `ContactoViewModel` le solicitan el envío de datos sin acoplarse a los detalles de red.

Con la integración de las pruebas unitarias del módulo de Contacto (`[P2-03]` y `[P3-01]`), quedan cubiertas las tres capas de arquitectura en Android:

| Capa | Test | Cómo simula las dependencias |
| :--- | :--- | :--- |
| Validación de entrada | `ContactoValidadorTest` (`AUT-UNIT-01` / `02`) | Lógica pura en JVM (reglas de longitud, espacios y símbolos) |
| ViewModel | `ContactoViewModelTest` (`AUT-UNIT-02` / `03`) | Mockito: repositorio simulado y verificación de `LiveData` |
| **Repositorio (Red)** | **`ContactoRepositoryTest` (`AUT-UNIT-04` / `05`)** | **MockWebServer: servidor HTTP simulado en JVM** |

### Cambio realizado en `ContactoRepository`

Anteriormente devolvía `true` de forma simulada sin ejecutar tráfico de red. En la versión final realiza el envío HTTP real contra la API:

- **`ContactoRepository()`**: constructor por defecto que usa la app en ejecución; se conecta al backend configurado en `RetrofitClient` (`BuildConfig.BASE_URL`).
- **`ContactoRepository(FlorAppApi api)`**: constructor sobrecargado para pruebas unitarias; recibe una instancia de `FlorAppApi` apuntando a la URL dinámica de `MockWebServer`.
- **`enviarMensajeContacto(nombre, email, mensaje)`**: serializa `ContactoRequest`, envía `POST api/interacciones/` y devuelve:
  - `true` si el servidor responde con código **2xx** (`200 OK` / `201 Created`),
  - `false` si responde con código de **error HTTP** (`400`, `500`…),
  - lanza una excepción si ocurre un fallo de conexión.

> Es una llamada **sincrónica** (`execute()`): en la app se invoca en segundo plano fuera del hilo principal (`UI Thread`).

---

## 3. Pruebas implementadas

| ID automatización | Método | Respuesta simulada | Qué verifica |
| :--- | :--- | :--- | :--- |
| `AUT-UNIT-04` | `enviarMensajeContacto_respuesta200_devuelveTrue` | `200 OK` | Devuelve `true`; verifica que el método HTTP fue `POST`, la ruta `/api/interacciones/` y que el cuerpo JSON contiene el `email` enviado |
| `AUT-UNIT-05` | `enviarMensajeContacto_respuesta500_devuelveFalse` | `500 Internal Server Error` | Devuelve `false` de forma controlada sin lanzar excepciones no capturadas; confirma que se realizó exactamente 1 petición |

### Estructura de cada test (Arrange – Act – Assert)

| Momento | Qué hace |
| :--- | :--- |
| `@Before` | Inicia `MockWebServer` en un puerto libre y crea Retrofit + `ContactoRepository` apuntando a `servidor.url("/")` |
| **Arrange** | Encola la respuesta esperada: `servidor.enqueue(new MockResponse().setResponseCode(200))` |
| **Act** | Invoca `repositorio.enviarMensajeContacto(...)` con datos de prueba |
| **Assert** | Verifica el retorno booleano (`assertTrue` / `assertFalse`) e inspecciona la petición recibida con `servidor.takeRequest()` |
| `@After` | Apaga y libera el puerto del servidor simulado (`servidor.shutdown()`) |

---

## 4. Configuración

En `app/build.gradle`, dentro del bloque `dependencies`:

```groovy
testImplementation 'com.squareup.okhttp3:mockwebserver:4.11.0'
```

Se utiliza la versión **4.11.0** para mantener compatibilidad binaria exacta con la versión de OkHttp configurada en el proyecto (`logging-interceptor:4.11.0`). Al declararse con `testImplementation`, opera exclusivamente en `src/test` y **no se empaqueta en el APK de producción**.

Tras agregar o modificar dependencias: ejecutar **Sync Now** en Android Studio.

---

## 5. Ejecutar las pruebas

### Requisitos previos
- **Teléfono móvil físico:** **NO REQUERIDO** (corre íntegramente en la JVM de la PC).
- **Backend Django / Base de datos:** **NO REQUERIDO** (MockWebServer intercepta y responde las peticiones en memoria).

### Desde Android Studio
Abrir `ContactoRepositoryTest.java` y presionar el botón **▶ verde** junto al nombre de la clase → **Run 'ContactoRepositoryTest'**.

### Desde la terminal (raíz del proyecto `FlorAppMovil`)

- **Consola PowerShell / Terminal de Android Studio:**
  ```powershell
  # Ejecutar únicamente ContactoRepositoryTest
  ./gradlew :app:testDebugUnitTest --tests "*ContactoRepositoryTest"

  # Ejecutar toda la suite unitaria JVM (Validador, ViewModel y Repository)
  ./gradlew :app:cleanTestDebugUnitTest :app:testDebugUnitTest
  ```

- **Consola CMD de Windows:**
  ```cmd
  :: Ejecutar únicamente ContactoRepositoryTest
  gradlew.bat :app:testDebugUnitTest --tests "*ContactoRepositoryTest"

  :: Ejecutar toda la suite unitaria JVM (Validador, ViewModel y Repository)
  gradlew.bat :app:cleanTestDebugUnitTest :app:testDebugUnitTest
  ```

### Generar y abrir el Informe HTML
El reporte consolidado se genera automáticamente en `app/build/reports/tests/testDebugUnitTest/index.html`:

- **Desde PowerShell / Terminal de Android Studio:**
  ```powershell
  Start-Process "app\build\reports\tests\testDebugUnitTest\index.html"
  ```
- **Desde CMD:**
  ```cmd
  start app\build\reports\tests\testDebugUnitTest\index.html
  ```

---

## 6. Resultado de la ejecución

| Etapa / Fecha | Ambiente | Resultado |
| :--- | :--- | :--- |
| Sprint 2 (13/10/2026) | Windows 10 – Android Studio – JUnit 4 (JVM local) | ✅ **2 de 2** tests aprobados en `ContactoRepositoryTest` (669 ms) |
| **Cierre Final Regular (Diciembre 2026)** | **Windows 10 – Gradle CLI / JUnit 4 (JVM local)** | ✅ **100 % aprobada (`0` fallos):** `ContactoRepositoryTest` (`AUT-UNIT-04` / `AUT-UNIT-05`) junto con `ContactoValidadorTest` y `ContactoViewModelTest`, sincronizado en `Testing.md` y en la planilla `QA Test Cases` (`[P3-01]`) |

---

## 7. Problemas frecuentes

| Síntoma | Causa probable y solución |
| :--- | :--- |
| `MockWebServer` o `MockResponse` en rojo | Falta la dependencia `testImplementation 'com.squareup.okhttp3:mockwebserver:4.11.0'` o falta ejecutar **Sync Now** en `app/build.gradle`. |
| `Cannot resolve symbol` en clases de la app | La clase de test se creó en `androidTest` o en `main`. Debe ubicarse en `app/src/test/java/com/ispc/florappmovil/data/` (carpeta **(test)**). |
| `java.lang.NoSuchMethodError` de OkHttp | Versión de `mockwebserver` distinta a la de `okhttp3` / `logging-interceptor`. Mantener ambas en `4.11.0`. |
| La terminal PowerShell no reconoce `gradlew.bat` | Ejecutar con prefijo relativo `.\gradlew.bat` o `./gradlew`. |

---

## 8. Cómo agregar otro test

1. Agregar un nuevo método anotado con `@Test` dentro de `ContactoRepositoryTest.java`.
2. Encolar la respuesta HTTP a simular, por ejemplo un rechazo de validación del servidor:
   ```java
   servidor.enqueue(new MockResponse().setResponseCode(400));
   ```
3. Invocar `repositorio.enviarMensajeContacto(...)` y verificar el comportamiento con `assertTrue`, `assertFalse` o `assertEquals`.
4. Registrar el identificador en la planilla de casos de prueba (columna **"Herramienta e ID del test"**), por ejemplo:
   `MockWebServer + JUnit – AUT-UNIT-06 (ContactoRepositoryTest.enviarMensajeContacto_respuesta400_devuelveFalse)`