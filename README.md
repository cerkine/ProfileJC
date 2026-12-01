# 📱 ProfileJC — Arquitectura UI, ViewModel y Navigation en Jetpack Compose

Proyecto de ejemplo para **DAM (Desarrollo de Aplicaciones Multiplataforma)** que demuestra cómo conectar pantallas en **Jetpack Compose** mediante **Navigation Compose** compartiendo estado de forma reactiva con un **ViewModel** y **StateFlow**.

---

## 1. Arquitectura General del Proyecto

El proyecto sigue el patrón **UDF (Unidirectional Data Flow / Flujo de Datos Unidireccional)**:
* **Los datos (Estado)** bajan desde el `ProfileViewModel` hacia las pantallas (`ShowProfile` y `EditProfile`).
* **Los eventos (Acciones del usuario)** suben desde los componentes de UI hacia el `ProfileViewModel`.
* **La navegación** nunca se ejecuta dentro del `ViewModel`; las pantallas reciben lambdas (`onEditPress`, `navigate`) desde `Navigation.kt`.

```mermaid
flowchart TD
    subgraph MainActivity
        Nav["Navigation.kt<br/>(NavController + NavHost)"]
    end

    VM["ProfileViewModel<br/>(StateFlow&lt;ProfileUiState&gt;)"]

    subgraph Pantallas ["Pantallas (Composables)"]
        Show["ShowProfile.kt<br/>(Solo lectura)"]
        Edit["EditProfile.kt<br/>(Formulario edición)"]
    end

    Nav -- "1. Crea y comparte instancia" --> VM
    Nav -- "2. Inyecta VM + lambda navegar" --> Show
    Nav -- "2. Inyecta VM + lambda volver" --> Edit

    VM -- "uiState (collectAsStateWithLifecycle)" --> Show
    VM -- "uiState (collectAsStateWithLifecycle)" --> Edit

    Edit -- "onNameChange / onEmailChange / onSubmit" --> VM
    Show -- "onEditPress()" --> Nav
    Edit -- "onSuccess -> popBackStack()" --> Nav
```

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

## 3. ¿Cómo funciona cada pieza?

### A. El Alcance (*Scope*) del ViewModel en `Navigation.kt`
En este proyecto, el `ProfileViewModel` se instancia en `Navigation` (fuera del `NavHost`) y se pasa como parámetro a ambos destinos:

```kotlin
val navController = rememberNavController()
val profileViewModel: ProfileViewModel = viewModel() // Vive mientras Navigation esté activo
```

* **¿Por qué se hace así?** Porque tanto `ShowProfile` como `EditProfile` necesitan leer y modificar **los mismos datos**. Si cada pantalla creara su propio `viewModel()`, tendrían dos copias distintas en memoria y los cambios hechos en `EditProfile` nunca se verían al volver a `ShowProfile`.

### B. El Estado Único (`ProfileUiState`) y `StateFlow`
En `ProfileViewModel.kt` agrupamos todos los campos de la pantalla en una única `data class` inmutable:

```kotlin
data class ProfileUiState(
    val name: String = "",
    val surname: String = "",
    val email: String = "",
    val isError: Boolean = false
)
```

* `_uiState` (`MutableStateFlow`) es **privado** para que ninguna pantalla pueda modificar el estado directamente sin pasar por los métodos del ViewModel.
* `uiState` (`StateFlow`) es **público** y de solo lectura.
* Las actualizaciones se hacen siempre con `_uiState.update { it.copy(...) }`, garantizando inmutabilidad y seguridad frente a hilos concurrentes.

### C. Observación segura en la UI
En `ShowProfile.kt` y `EditProfile.kt` consumimos el flujo con:

```kotlin
val uiState by profileViewModel.uiState.collectAsStateWithLifecycle()
val (name, surname, email, isError) = uiState
```

* **`collectAsStateWithLifecycle()`**: Suscribe la pantalla a los cambios del `StateFlow` respetando el ciclo de vida de Android (deja de recolectar si la app pasa a segundo plano, ahorrando recursos).
* Cada vez que `uiState` cambia, Compose **recompone** automáticamente solo los componentes afectados (`OutlinedTextField`, mensajes de error, etc.).

---

## 4. Flujo Completo de Edición y Navegación (Paso a Paso)

Este diagrama muestra qué ocurre exactamente cuando el usuario pulsa **Confirm** en `EditProfile`:

```mermaid
sequenceDiagram
    actor Usuario
    participant Edit as EditProfile (UI)
    participant VM as ProfileViewModel
    participant Nav as NavController
    participant Show as ShowProfile (UI)

    Usuario->>Edit: Escribe email y pulsa "Confirm"
    Edit->>VM: onSubmit(onSuccess = navigate)
    VM->>VM: validateEmail(currentEmail)
    
    alt Email NO válido
        VM->>VM: _uiState.update { it.copy(isError = true) }
        VM-->>Edit: Emite nuevo uiState (isError = true)
        Edit-->>Usuario: Muestra supportingText de error
    else Email SÍ válido
        VM->>VM: _uiState.update { it.copy(isError = false) }
        VM->>Nav: Ejecuta onSuccess() -> navController.popBackStack()
        Nav->>Show: Vuelve a mostrar ShowProfile
        VM-->>Show: Emite uiState actualizado
        Show-->>Usuario: Muestra Name, Surname y Email guardados
    end
```

---

## 5. Reglas de Oro y Errores Típicos en Examen / Práctica

| ❌ Qué NO hacer | ✅ Qué SÍ hacer (como en este repo) | Por qué |
| :--- | :--- | :--- |
| Pasar `navController` dentro del `ProfileViewModel`. | Pasar lambdas de navegación (`onEditPress`, `navigate`) a los Composables. | El `ViewModel` no debe conocer componentes de UI ni de navegación (evita fugas de memoria y facilita los tests). |
| Guardar variables con `remember { mutableStateOf("") }` dentro de `EditProfile` para datos persistentes. | Guardar el estado en `ProfileUiState` dentro del `ViewModel`. | Al rotar la pantalla o navegar hacia atrás, el estado local con `remember` se
