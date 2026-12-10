# Pruebas Automatizadas de Interfaz y Accesibilidad (Espresso)

Esta sección documenta las **pruebas automatizadas de interfaz y accesibilidad** realizadas con **Espresso** y **Espresso Accessibility Checks**, organizadas bajo el patrón **Screen Object** sobre dispositivo físico Android.

| Dato | Valor |
| :--- | :--- |
| Herramienta | Espresso 3.5.1 + `espresso-accessibility` 3.5.1 |
| Lenguaje / framework | Java 17 + JUnit 4 (`AndroidJUnit4`) |
| Tipo de prueba | Instrumentada de interfaz y auditoría WCAG 2.1 AA (corre en teléfono físico) |
| Patrón | Screen Object (una clase por pantalla) + Suite dedicada de Accesibilidad |
| ID automatización | `AUT-ESP-01` (`LoginFlujoCriticoTest`) y `AUT-ESP-02` (`AccesibilidadCompletaTest`) |
| Clases de test | `app/src/androidTest/java/com/ispc/florappmovil/flujos/LoginFlujoCriticoTest.java`<br>`app/src/androidTest/java/com/ispc/florappmovil/accesibilidad/AccesibilidadCompletaTest.java` |
| Dispositivo probado | Samsung Galaxy J7 Pro (SM-J730GM), Android 9, conectado por USB |
| Responsables | Eric Heredia / Darío |
| Reporte | [LoginFlujoCriticoTest](https://drive.google.com/file/d/1fLTTT4pUiuPuzqyX129UmocRO8pWzuta/view?usp=sharing) |

---

## 1. ¿Qué es cada cosa?

### Espresso
Es la herramienta oficial de Google para probar la interfaz de apps Android. El test se ejecuta **dentro de la app**, en el dispositivo físico, y simula las interacciones reales de un usuario: tocar botones, ingresar credenciales y verificar los elementos visibles en pantalla.

| | Appium (`AUT-LOG-01`) | Espresso (`AUT-ESP-01` / `AUT-ESP-02`) |
| :--- | :--- | :--- |
| Dónde corre | Fuera de la app, desde la PC | Dentro del proyecto (`androidTest`) |
| Qué necesita | Node.js, servidor Appium, driver UiAutomator2 | Nada extra: viene integrado con Android Studio |
| Cómo encuentra los elementos | Texto del id (`com.ispc.florappmovil:id/btnLogin`) | Directo con `R.id.btnLogin` |
| Tipo de prueba | Caja negra | Caja gris (conoce el código y recursos de la app) |

### Screen Object
Es un patrón para **organizar** las pruebas de interfaz: se crea **una clase por pantalla** que encapsula la interacción con sus vistas (qué botones tiene, cómo se completan los campos). El test invoca únicamente esos métodos de negocio, por lo que se lee como un caso de prueba estructurado:

```java
new IngresoScreen()
        .verificarVisible()
        .tocarIniciarSesion()
        .iniciarSesion("profe@gmail.com", "123456")
        .verificarSesionActiva()
        .presionarAtras()
        .aceptarCerrarSesion()
        .verificarVisible();
```

**Ventaja:** si cambia un identificador en un archivo XML, se corrige en **una sola clase** (la Screen correspondiente) y no en todos los tests.

### Flujo crítico y auditoría integral de accesibilidad
- **Flujo crítico (`AUT-ESP-01`):** valida el recorrido esencial de la aplicación: inicio de sesión con credenciales reales contra Django (`profe@gmail.com` / `123456`), validación de estado autenticado en Galería (`"Mi Perfil"`) y cierre de sesión seguro mediante el modal de confirmación.
- **Auditoría de accesibilidad (`AUT-ESP-02`):** recorre de forma dedicada las pantallas públicas y componentes de navegación (`IngresoActivity`, `GaleriaActivity` y `navbar.xml`) ejecutando `AccessibilityChecks` desde la vista raíz para certificar cero incumplimientos WCAG 2.1 Nivel AA.

---

## 2. Estructura

```text
app/src/androidTest/java/com/ispc/florappmovil/
├── screens/
│   ├── BaseScreen.java                  → método común esperarVisible()
│   ├── IngresoScreen.java               → pantalla de Ingreso
│   ├── LoginScreen.java                 → pantalla de Login (inyecta texto con replaceText())
│   └── GaleriaScreen.java               → Galería y modal de salida
├── flujos/
│   └── LoginFlujoCriticoTest.java       → flujo E2E de login y cierre de sesión (AUT-ESP-01)
└── accesibilidad/
    └── AccesibilidadCompletaTest.java   → auditoría WCAG 2.1 AA en Ingreso, Galería y navbar (AUT-ESP-02)
```

| Clase | Responsabilidad | Métodos principales |
| :--- | :--- | :--- |
| `BaseScreen` | Base común de todas las Screens | `esperarVisible()`: reintenta hasta 15 s hasta que una vista aparezca mientras responde el servidor Django local |
| `IngresoScreen` | Pantalla de Ingreso (`IngresoActivity`) | `verificarVisible()`, `tocarIniciarSesion()` |
| `LoginScreen` | Pantalla de Login (`LoginActivity`) | `escribirEmail()`, `escribirPassword()`, `tocarIngresar()`, `iniciarSesion()` utilizando `replaceText()` para evitar bloqueos de teclado en dispositivo físico |
| `GaleriaScreen` | Galería (`GaleriaActivity`) y modal de salida | `verificarSesionActiva()`, `presionarAtras()`, `aceptarCerrarSesion()` |
| `AccesibilidadCompletaTest` | Suite específica de auditoría WCAG 2.1 AA | `auditarAccesibilidad_PantallaIngreso()`, `auditarAccesibilidad_PantallaGaleriaYNavbar()` |

---

## 3. Flujos automatizados (`AUT-ESP-01` y `AUT-ESP-02`)

### 3.1. Flujo Crítico de Autenticación (`AUT-ESP-01` — `LoginFlujoCriticoTest`)

| Paso | Acción | Verificación |
| :-- | :--- | :--- |
| 1 | Se limpia la sesión previa en `EncryptedSharedPreferences` y se abre `IngresoActivity` | Se visualizan los botones Iniciar sesión, Registrarse e Ingresar como invitado |
| 2 | Toca `"Iniciar sesión"` (`btnLogin`) | Se abre la pantalla de Login (`LoginActivity`) |
| 3 | Inyecta `profe@gmail.com` y `123456` con `replaceText()` y toca `"Iniciar sesión"` | — |
| 4 | Espera la respuesta JWT del backend Django local | La barra de navegación muestra **"Mi Perfil"** (sesión activa) |
| 5 | Presiona el botón físico `"Atrás"` (`pressBack()`) | Se despliega el modal **"¿Deseás cerrar sesión?"** |
| 6 | Toca `"Aceptar"` en el modal | Cierra la sesión y retorna a `IngresoActivity` con 0 fallos de accesibilidad |

### 3.2. Auditoría de Accesibilidad (`AUT-ESP-02` — `AccesibilidadCompletaTest`)

| Caso | Pantalla / Componente Evaluado | Verificación |
| :-- | :--- | :--- |
| 1 | `IngresoActivity` (`btnLogin`) | Verifica visibilidad, área táctil mínima (48×48 dp) y ejecuta clic disparando el chequeo de árbol completo sin excepciones |
| 2 | `GaleriaActivity` y `navbar.xml` (`btnNavFichas`, `btnNavContacto`) | Audita contrastes cromáticos, dimensiones táctiles y etiquetas `contentDescription` en la barra de navegación y tarjetas |

### Acciones de Espresso utilizadas

| Código | Significado |
| :--- | :--- |
| `onView(withId(R.id.btnLogin))` | Busca la vista por su identificador de recurso |
| `.perform(click())` | Ejecuta el evento táctil sobre el componente |
| `.perform(replaceText("..."), closeSoftKeyboard())` | Inyecta el texto directamente en el `EditText` sin disparar eventos de teclado del sistema operativo (evita `InjectEventSecurityException` en teléfonos físicos) y cierra el teclado |
| `.check(matches(isDisplayed()))` | Verifica que el elemento sea visible en pantalla |
| `.check(matches(withText("Mi Perfil")))` | Verifica el texto exacto renderizado en la vista |
| `pressBack()` | Simula la pulsación del botón Atrás del dispositivo |
| `.inRoot(isDialog())` | Apunta la búsqueda de vistas al contenedor del cuadro de diálogo modal |

---

## 4. Chequeos automáticos de accesibilidad

En ambas clases de prueba se habilita la auditoría desde la vista raíz antes de ejecutar los casos:

```java
@BeforeClass
public static void configurarChequeosDeAccesibilidad() {
    AccessibilityChecks.enable().setRunChecksFromRootView(true);
}
```

A partir de ese momento, **en cada acción de clic o escritura**, Espresso analiza **toda la jerarquía visual de la pantalla** mediante el *Accessibility Test Framework* de Google. Ante cualquier incumplimiento, el test falla detallando el `res-name` de la vista y la regla infringida.

| Chequeo | Regla |
| :--- | :--- |
| Contraste de texto | Mínimo 4.5:1 en texto normal y 3:1 en texto grande o componentes gráficos (WCAG 2.1, 1.4.3) |
| Tamaño táctil | Mínimo 48×48 dp en todo elemento interactivo (WCAG 2.1, 2.5.5 / guía Material Android) |
| Etiquetas accesibles | Elementos interactivos con texto visible o `android:contentDescription` para TalkBack (`SpeakableTextPresentCheck`) |

### Hallazgos y correcciones aplicadas

| Bug | Issue / Tarea | Pantalla / Archivo | Hallazgo detectado | Corrección implementada |
| :--- | :--- | :--- | :--- | :--- |
| BUG-ACC-01 | #66 | Login (`activity_login.xml`) | El enlace `"¿No tenés cuenta? Registrate"` (`tvIrARegistro`) medía 40dp de alto (`TouchTargetSizeCheck`) | Se estableció `android:minHeight="48dp"` y `android:gravity="center"` en `activity_login.xml` |
| BUG-ACC-02 | #67 | Galería y Gestión (`item_ficha.xml`, `item_ficha_gestion.xml`) | La etiqueta de categoría (`tvCategoria`) presentaba contraste de 1.84:1 (`TextContrastCheck`) | Se configuró fondo `@color/gris_badge_fondo` (`#4A4D52`) con texto `@color/white` y texto principal `@color/texto_principal` (`#212B36`) superando el ratio 5.2:1 |
| BUG-ACC-03 | Remediación XML / Recursos | Barra de navegación y paleta (`navbar.xml`, `colors.xml`) | Contenedores de navegación inferiores a 48dp sin descripción accesible y comentarios XML en `colors.xml` que generaban fallo en `aapt2` | Se asignó `minWidth="48dp"`, `minHeight="48dp"` y `contentDescription` en `btnNavFichas`, `btnNavContacto`, `btnNavIngreso` y `layoutBtnGestion`; se ocultaron íconos decorativos con `importantForAccessibility="no"` y se calibró `colors.xml` (`@color/gris` `#595C60`, `@color/verde1` `#2E6C23`) |
| BUG-ACC-04 | Remediación Formularios / Splash | Tarjetas, ABM, Galería y Splash (`item_ficha_gestion.xml`, `activity_abm_fichas.xml`, `activity_galeria.xml`, `activity_splash.xml`) | Botones de acción sin altura mínima de 48dp y controles (`spinnerCategorias`, `btnConfirmacion`, `imgPlanta`) sin etiqueta legible (`SpeakableTextPresentCheck`) | Se agregó `minHeight="48dp"` en `btnActualizar` y `btnBorrar`; `contentDescription` en `imgPlanta`, `btnConfirmacion` (48×48 dp) y `spinnerCategorias` (`"Filtrar fichas por categoría"`); e `importantForAccessibility="no"` en `viewHalo` |

Tras aplicar todas las correcciones, tanto el flujo crítico completo (`AUT-ESP-01`) como la auditoría dedicada (`AUT-ESP-02`) se ejecutan con **0 hallazgos de accesibilidad**.

---

## 5. Configuración

1. **Dependencias en `app/build.gradle`:**
   ```groovy
   androidTestImplementation 'androidx.test.espresso:espresso-core:3.5.1'
   androidTestImplementation 'androidx.test.espresso:espresso-accessibility:3.5.1'
   ```
   Ambas dependencias utilizan `androidTestImplementation`, por lo que operan exclusivamente en tiempo de pruebas y **no incrementan el peso ni los permisos del APK de producción**.

2. **Configuración de red local en `app/build.gradle` y `local.properties`:**
   - En `local.properties`, definir la IPv4 local de la PC donde corre Django (`florapp.ip=192.168.1.6`).
   - En `app/build.gradle`, **comentar la URL de producción de PythonAnywhere** y **descomentar la línea de conexión local** antes de compilar y ejecutar las pruebas instrumentadas.

---

## 6. Ejecutar la prueba

### Requisitos previos (Teléfono físico obligatorio)
- **Conexión de teléfono móvil físico OBLIGATORIA:** conectar el dispositivo por USB con **Depuración USB** habilitada, pantalla desbloqueada y conectado a la **misma red Wi-Fi** que la PC.
- Verificar que ADB reconozca el dispositivo en estado `device` y desactivar las animaciones del sistema para evitar `PerformException`:
  ```cmd
  adb devices
  adb shell settings put global window_animation_scale 0
  adb shell settings put global transition_animation_scale 0
  adb shell settings put global animator_duration_scale 0
  ```
- Backend Django encendido en red local con fixtures cargados: `python manage.py runserver 0.0.0.0:8000`.
- Usuario docente de prueba registrado en la base de datos: **`profe@gmail.com`** / **`123456`**.
- **No** requiere servidor Appium activo.

### Desde Android Studio
Abrir `LoginFlujoCriticoTest.java` o `AccesibilidadCompletaTest.java` y presionar el botón **▶ verde** junto al nombre de la clase → **Run**.

### Desde la terminal (raíz del proyecto `FlorAppMovil`)

- **Consola PowerShell / Terminal de Android Studio (suite completa o clase específica):**
  ```powershell
  ./gradlew connectedDebugAndroidTest
  ./gradlew :app:connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.class=com.ispc.florappmovil.flujos.LoginFlujoCriticoTest"
  ```

- **Consola CMD de Windows (suite completa o clase específica):**
  ```cmd
  gradlew.bat connectedDebugAndroidTest
  gradlew.bat :app:connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=com.ispc.florappmovil.flujos.LoginFlujoCriticoTest
  ```

### Generar y abrir el Informe HTML
El reporte consolidado se genera automáticamente en `app/build/reports/androidTests/connected/index.html`:

- **Desde PowerShell / Terminal de Android Studio:**
  ```powershell
  Start-Process "app\build\reports\androidTests\connected\index.html"
  ```
- **Desde CMD:**
  ```cmd
  start app\build\reports\androidTests\connected\index.html
  ```

---

## 7. Resultado de la ejecución

| Ejecución | Resultado |
| :--- | :--- |
| 1ª | ❌ Falla por accesibilidad en Login: `BUG-ACC-01` (tamaño táctil inferior a 48dp en `tvIrARegistro`) |
| 2ª (tras corregir Login) | ❌ Falla por accesibilidad en Galería (`BUG-ACC-02`, contraste 1.84:1 en `tvCategoria`) y bloqueo `InjectEventSecurityException` al usar `typeText()` en dispositivo físico |
| 3ª (tras remediación integral P2-05 y `replaceText()`) | ✅ **100 % aprobada**: `LoginFlujoCriticoTest` (`AUT-ESP-01`) y `AccesibilidadCompletaTest` (`AUT-ESP-02`) ejecutados con éxito y **0 hallazgos de accesibilidad** (`0` excepciones `AccessibilityViewCheckException`) |

**Ambiente:** Samsung Galaxy J7 Pro (SM-J730GM), Android 9 – Backend Django local (`0.0.0.0:8000`) – Usuario `profe@gmail.com` – Diciembre 2026.

---

## 8. Problemas frecuentes

| Síntoma | Causa probable y solución |
| :--- | :--- |
| `AccessibilityViewCheckException` | El chequeo detectó un incumplimiento real de WCAG 2.1 AA. Revisar el `res-name` indicado en el mensaje de error, corregirlo en el archivo XML o en `colors.xml` y volver a ejecutar. |
| `InjectEventSecurityException` (`INJECT_EVENTS`) | El teléfono físico bloquea eventos simulados del teclado del sistema al usar `typeText()`. Reemplazar por `replaceText()` en la clase Screen correspondiente (`LoginScreen.java`). |
| `PerformException` durante transiciones | Las animaciones del dispositivo físico están activas. Ejecutar los tres comandos `adb shell settings put global ... 0` antes de lanzar Gradle. |
| `No connected devices!` | El teléfono físico no está conectado, tiene la pantalla bloqueada o no aceptó la huella de Depuración USB. Verificar con `adb devices` que figure como `device`. |
| `NoMatchingViewException` o timeout esperando `"Mi Perfil"` | La petición de login no llegó al backend: comprobar que Django corra en `0.0.0.0:8000`, que la URL local esté descomentada en `app/build.gradle`, que `florapp.ip` coincida con la IPv4 de la PC y que exista el usuario `profe@gmail.com`. |
| `AccessibilityChecks` en rojo | Falta declarar `espresso-accessibility:3.5.1` en `app/build.gradle` o ejecutar **Sync Now**. |
| Clases de la app en rojo dentro del test | La clase de prueba se creó dentro de `src/test` en lugar de `src/androidTest` (o falta importar `com.ispc.florappmovil.R`). |

---

## 9. Cómo agregar otro flujo

1. Si el recorrido involucra una pantalla nueva (por ejemplo, `ABMFichasActivity` o `ContactoActivity`), crear su clase Screen en `screens/` extendiendo `BaseScreen` con un método por cada acción.
2. Crear la clase de prueba en `flujos/` encadenando los métodos de las Screens y utilizando `replaceText()` para entradas de texto.
3. Mantener `@BeforeClass` con `AccessibilityChecks.enable().setRunChecksFromRootView(true)` para auditar automáticamente las pantallas nuevas.
4. Registrar el identificador de automatización en la planilla de casos de prueba (columna **"Herramienta e ID del test"**), por ejemplo:
   `Espresso + Accessibility Checks – AUT-ESP-03 (GestionFichasFlujoTest)`