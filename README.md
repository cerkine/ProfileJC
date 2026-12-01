# ProfileJC — Arquitectura UI, ViewModel y Navigation en Jetpack Compose

Proyecto de referencia para **DAM (Desarrollo de Aplicaciones Multiplataforma)** que demuestra cómo conectar pantallas en **Jetpack Compose** mediante **Navigation Compose**, compartiendo estado de forma reactiva con un **ViewModel** y **StateFlow**.

---

## 1. Arquitectura General del Proyecto

El proyecto sigue el patrón **UDF (Unidirectional Data Flow / Flujo de Datos Unidireccional)**:
* **Los datos (Estado)** fluyen desde el `ProfileViewModel` hacia las pantallas (`ShowProfile` y `EditProfile`).
* **Los eventos (Acciones del usuario)** fluyen desde los componentes de UI hacia el `ProfileViewModel`.
* **La navegación** nunca se ejecuta dentro del `ViewModel`; las pantallas reciben lambdas (`onEditPress`, `navigate`) desde `Navigation.kt`.

```mermaid
flowchart LR
    Nav["Navigation.kt<br/>(NavController)"]
    VM["ProfileViewModel<br/>(StateFlow)"]

    subgraph UI ["Pantallas (Composables)"]
        direction TB
        Show["ShowProfile"]
        Edit["EditProfile"]
    end

    Nav -. "Inyecta VM y lambdas" .-> UI
    VM == "uiState (Datos)" ==> Show
    VM == "uiState (Datos)" ==> Edit
    Edit -- "Eventos (onNameChange...)" --> VM
    UI -- "onEditPress / popBackStack" --> Nav

    style Nav fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    style VM fill:#f3e5f5,stroke:#6a1b9a,color:#4a148c
    style Show fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    style Edit fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
```

* **Línea doble (`==>`)**: Flujo continuo de estado reactivo (`StateFlow`) hacia la interfaz.
* **Línea continua (`-->`)**: Eventos puntuales (interacciones del usuario o acciones de navegación).
* **Línea discontinua (`-.->`)**: Configuración e inyección inicial desde `Navigation.kt`.

---

## 2. Estructura de Archivos Clave

```text
com.example.profilejc
├── MainActivity.kt               # Punto de entrada: configura Scaffold y llama a Navigation()
└── ui/
    ├── navigation/
    │   ├── Routes.kt             # Sealed class con las rutas tipadas ("show_profile", "edit_profile")
    │   └── Navigation.kt         # Contiene el NavController, el NavHost y el ViewModel compartido
    └── screen/profile/
        ├── ProfileViewModel.kt   # Estado (ProfileUiState) y lógica de negocio / validación
        ├── ShowProfile.kt        # Pantalla de visualización del perfil
        └── EditProfile.kt        # Pantalla de edición y validación del formulario
```

---

## 3. Funcionamiento de los Componentes

### A. El Alcance (*Scope*) del ViewModel en `Navigation.kt`
En este proyecto, el `ProfileViewModel` se instancia en `Navigation` (fuera del `NavHost`) y se pasa como parámetro a ambos destinos:

```kotlin
val navController = rememberNavController()
val profileViewModel: ProfileViewModel = viewModel() // Vive mientras Navigation esté activo
```

* **Motivo:** Tanto `ShowProfile` como `EditProfile` necesitan leer y modificar **los mismos datos**. Si cada pantalla instanciara su propio `viewModel()`, tendrían copias independientes en memoria y los cambios realizados en `EditProfile` no se reflejarían al volver a `ShowProfile`.
* **Escalabilidad:** Este enfoque es adecuado para flujos pequeños y acoplados. En aplicaciones de mayor tamaño se utiliza `NavGraphBuilder` (mediante funciones de extensión) para dividir el grafo de navegación por módulos, asociando cada `ViewModel` a su propio `composable` o subgrafo.

### B. El Estado Único (`ProfileUiState`) y `StateFlow`
En `ProfileViewModel.kt` se agrupan todos los campos de la pantalla en una única `data class` inmutable:

```kotlin
data class ProfileUiState(
    val name: String = "",
    val surname: String = "",
    val email: String = "",
    val isError: Boolean = false
)
```

* `_uiState` (`MutableStateFlow`) es **privado** para impedir que la UI modifique el estado directamente sin pasar por los métodos del ViewModel.
* `uiState` (`StateFlow`) es **público** y de solo lectura.
* Las actualizaciones se realizan siempre con `_uiState.update { it.copy(...) }`, garantizando inmutabilidad y seguridad en concurrencia.

### C. Observación segura en la UI
En `ShowProfile.kt` y `EditProfile.kt` se consume el flujo mediante:

```kotlin
val uiState by profileViewModel.uiState.collectAsStateWithLifecycle()
val (name, surname, email, isError) = uiState
```

* **`collectAsStateWithLifecycle()`**: Suscribe la pantalla a los cambios del `StateFlow` respetando el ciclo de vida de Android (detiene la recolección cuando la aplicación pasa a segundo plano).
* Cada actualización de `uiState` provoca la **recomposición** automática únicamente de los componentes afectados.

---

## 4. Flujo de Edición y Validación

El siguiente diagrama detalla la secuencia de ejecución cuando el usuario pulsa el botón **Confirm** en `EditProfile`:

```mermaid
flowchart TD
    A(["Usuario pulsa 'Confirm' en EditProfile"]) --> B["ViewModel: onSubmit()"]
    B --> C{"¿Email válido?"}
    
    C -- "No" --> D["isError = true"]
    D --> E["EditProfile muestra supportingText de error"]
    
    C -- "Sí" --> F["isError = false + ejecuta onSuccess()"]
    F --> G["NavController: popBackStack()"]
    G --> H(["ShowProfile muestra los datos actualizados"])

    style C fill:#fff3e0,stroke:#ef6c00,color:#e65100
    style D fill:#ffebee,stroke:#c62828,color:#b71c1c
    style E fill:#ffebee,stroke:#c62828,color:#b71c1c
    style F fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    style G fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
```

---

## 5. Buenas Prácticas y Errores Frecuentes

| Práctica incorrecta | Práctica correcta (implementada en el repo) | Justificación técnica |
| :--- | :--- | :--- |
| Pasar `navController` como parámetro al `ProfileViewModel`. | Pasar lambdas de navegación (`onEditPress`, `navigate`) a los Composables. | El `ViewModel` no debe tener referencias a componentes de UI o navegación para evitar fugas de memoria y facilitar las pruebas unitarias. |
| Almacenar datos persistentes con `remember { mutableStateOf("") }` dentro de `EditProfile`. | Centralizar el estado en `ProfileUiState` dentro del `ViewModel`. | El estado local con `remember` se destruye ante cambios de configuración (como rotar la pantalla); el `ViewModel` conserva el estado. |
| Modificar propiedades de `uiState` directamente desde la vista (`uiState.name = "Ana"`). | Invocar funciones de evento (`profileViewModel.onNameChange("Ana")`). | Mantiene el **Flujo Unidireccional de Datos (UDF)**: toda transformación de estado pasa por el `ViewModel`. |
| Usar `navController.navigate(Routes.ShowProfile.route)` para regresar tras guardar. | Usar `navController.popBackStack()`. | Llamar a `navigate()` apila destinos indefinidamente en el *BackStack*, provocando que el botón "Atrás" del sistema devuelva al formulario de edición. |
