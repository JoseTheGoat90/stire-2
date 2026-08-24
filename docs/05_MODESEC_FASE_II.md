# STIRE — 05. Avance MODESEC Fase II: Diseño Multimedial
**Diagrama de Contenidos, Ventana Estándar, Fichas de Descripción, Guía de Metáforas y Mapa de Navegación**

---

> **Nota de honestidad documental:** este documento sigue la regla del proyecto de no reportar
> como existente lo que no está implementado. La interfaz real de STIRE (`frontend/`, Next.js 16 +
> React 19) **solo usa texto, tablas, formularios y badges de color** — no reproduce audio, ni
> video, ni animaciones. Toda propuesta de audio, video o animación en las fichas de la sección 3
> está marcada explícitamente como **(propuesto)** y corresponde a una recomendación de diseño
> para un sprint futuro, no a una funcionalidad ya construida. Todo lo demás (rutas, componentes,
> textos de UI, colores) se derivó leyendo directamente `frontend/src/app/`, `frontend/src/components/
> dashboard/` y `frontend/src/app/globals.css`.

---

## 3.1 Diagrama de Contenidos

El diagrama de contenidos se deriva de la jerarquía académica real de STIRE
(`Clase → Sección/Corte → Tema → Unidad de Aprendizaje → Contenido/Actividad → Preguntas`,
documentada en `docs/STIRE_FUNCTIONAL_VISION.md` §4 y `docs/01_ARQUITECTURA_Y_DISENO.md` §6.2).

Se organiza en **3 módulos**, cada uno mapeado 1:1 a una **Sección/Corte** de una asignatura
concreta de Algoritmia: **"Fundamentos de Algoritmia y Programación — Grupo A"** (nombre de
ejemplo usado en `README.md` y `docs/STIRE_FUNCTIONAL_VISION.md`).

```mermaid
graph TD
    CLASE["🏫 CLASE\nFundamentos de Algoritmia y Programación — Grupo A"]

    CLASE --> M1["📦 MÓDULO 1 (Sección)\nPrimer Corte — Fundamentos y Variables"]
    CLASE --> M2["📦 MÓDULO 2 (Sección)\nSegundo Corte — Estructuras de Control"]
    CLASE --> M3["📦 MÓDULO 3 (Sección)\nTercer Corte — Funciones y Estructuras de Datos"]

    M1 --> T1["Tema: Variables y Tipos de Datos"]
    M1 --> T2["Tema: Entrada y Salida de Datos"]
    T1 --> U1["UA: Declaración de Variables"]
    T1 --> U2["UA: Tipos de Datos Primitivos"]
    T2 --> U3["UA: Entrada/Salida Estándar (cin/cout)"]

    M2 --> T3["Tema: Estructuras Condicionales"]
    M2 --> T4["Tema: Estructuras Repetitivas"]
    T3 --> U4["UA: IF / ELSE"]
    T3 --> U5["UA: Selección Múltiple (SWITCH)"]
    T4 --> U6["UA: Ciclo WHILE"]
    T4 --> U7["UA: Ciclo FOR"]

    M3 --> T5["Tema: Funciones"]
    M3 --> T6["Tema: Arreglos"]
    T5 --> U8["UA: Definición y Paso de Parámetros"]
    T6 --> U9["UA: Arreglos Unidimensionales"]
    T6 --> U10["UA: Búsqueda y Ordenamiento Básico"]

    U1 -.-> C1["📄 Contenido Teórico"]
    U1 -.-> A1["📝 Actividad: Quiz MCQ"]
    U6 -.-> C2["📄 Contenido Teórico"]
    U6 -.-> A2["📝 Actividad: Taller CODING"]
    U9 -.-> C3["📄 Contenido Teórico"]
    U9 -.-> A3["📝 Actividad: Parcial DRAG_DROP"]

    style M1 fill:#6366f1,color:#fff
    style M2 fill:#06b6d4,color:#fff
    style M3 fill:#10b981,color:#fff
```

### Tabla de Contenidos por Módulo

| Módulo (Sección/Corte) | Tema | Unidad de Aprendizaje | Tipo de Actividad Sugerida | Tipo(s) de Pregunta |
|---|---|---|---|---|
| **1 — Fundamentos y Variables** | Variables y Tipos de Datos | Declaración de Variables | Quiz Corto | MCQ, FILL_CODE |
| 1 — Fundamentos y Variables | Variables y Tipos de Datos | Tipos de Datos Primitivos | Quiz Corto | MCQ, MATCHING |
| 1 — Fundamentos y Variables | Entrada y Salida de Datos | Entrada/Salida Estándar (`cin`/`cout`) | Taller Guiado | CODING |
| **2 — Estructuras de Control** | Estructuras Condicionales | IF / ELSE | Quiz Corto | MCQ, DRAG_DROP |
| 2 — Estructuras de Control | Estructuras Condicionales | Selección Múltiple (SWITCH) | Taller Guiado | CODING, FILL_CODE |
| 2 — Estructuras de Control | Estructuras Repetitivas | Ciclo WHILE | Taller Guiado | CODING |
| 2 — Estructuras de Control | Estructuras Repetitivas | Ciclo FOR | Parcial Teórico-Práctico | CODING, MCQ |
| **3 — Funciones y Estructuras de Datos** | Funciones | Definición y Paso de Parámetros | Taller Guiado | CODING, MATCHING |
| 3 — Funciones y Estructuras de Datos | Arreglos | Arreglos Unidimensionales | Taller Guiado | CODING, DRAG_DROP |
| 3 — Funciones y Estructuras de Datos | Arreglos | Búsqueda y Ordenamiento Básico | Parcial Teórico-Práctico | CODING, DRAG_DROP |

> Los nombres concretos de temas y unidades son un **ejemplo pedagógico ilustrativo** alineado con
> Algoritmia I, no datos extraídos de una fila real en la base de datos (el sistema aún no tiene
> seed de contenido de producción). Los tipos de pregunta (`MCQ`, `CODING`, `FILL_CODE`,
> `DRAG_DROP`, `MATCHING`) sí corresponden al enum real `ActivityQuestion.type` documentado en
> `docs/01_ARQUITECTURA_Y_DISENO.md` §6.3.

---

## 3.2 Ventana Estándar

**Base real de código:** `frontend/src/components/dashboard/DashboardLayout.tsx` +
`frontend/src/components/dashboard/Sidebar.tsx`, usados por los layouts de `/admin`, `/docente`,
`/estudiante` y `/tutor`.

El layout real de STIRE **no tiene una barra de Header superior ni un Footer de página
independientes**: el componente `Sidebar` concentra simultáneamente las funciones de
identificación (logo + rol, arriba) y de sesión (usuario + cierre de sesión, abajo), mientras que
`<main className="main-content">` recibe el contenido de cada ruta. La maqueta siguiente muestra
la Ventana Estándar tal como existe hoy, y **propone** (marcado explícitamente) un Header de
página superior como mejora de usabilidad no implementada aún.

### Maqueta ASCII — Estado Real + Propuesta de Header

```
┌──────────────────────────────────────────────────────────────────────────┐
│ [MENÚ / IDENTIDAD]   🧠 STIRE            │ [HEADER — propuesto]          │
│  "estudiante"                            │ 📘 Unidades de Aprendizaje    │
├───────────────────────────────────────────────────────────────────────────┤
│ ┌───────────────┐  ┌─────────────────────────────────────────────────┐  │
│ │ [MENÚ]         │  │ [CONTENIDO]                                     │  │
│ │                │  │                                                  │  │
│ │ Principal      │  │  ┌────────────┐  ┌────────────┐  ┌────────────┐ │  │
│ │  📊 Dashboard  │  │  │ Card: UA 1 │  │ Card: UA 2 │  │ Card: UA 3 │ │  │
│ │  📘 Unidades   │  │  │ Dominio 40%│  │ Dominio 80%│  │ Dominio 0% │ │  │
│ │  📈 Progreso   │  │  │ [Ver más]  │  │ [Ver más]  │  │ [Marcar]   │ │  │
│ │                │  │  └────────────┘  └────────────┘  └────────────┘ │  │
│ │ Comunicación   │  │                                                  │  │
│ │  🤖 Tutor IA   │  │  [ACCIONES] → botones dentro de cada card:      │  │
│ │  💬 Mensajes   │  │  "👁️ Marcar como Vista", "Iniciar actividad"    │  │
│ │                │  │                                                  │  │
│ └────────────────┘  └─────────────────────────────────────────────────┘  │
│ ┌───────────────┐                                                        │
│ │ [FOOTER]       │  ← real: pie del Sidebar, no de la página             │
│ │ 🙂 AB          │                                                        │
│ │ Ana Bustamante │                                                        │
│ │ ana@stire.app  │                                                        │
│ │ [🚪 Cerrar Ses.]│                                                       │
│ └───────────────┘                                                        │
└──────────────────────────────────────────────────────────────────────────┘
```

### Ficha de Secciones Funcionales

| Sección Funcional | Elemento Real en el Código | Función | Estado |
|---|---|---|---|
| **Header** | No existe como barra propia. La franja superior del `Sidebar` (`sidebar-header`) muestra el logo `🧠 STIRE` y el rol activo (`estudiante` / `docente` / `admin`). | Identidad de marca y contexto de rol. | Parcial — *(propuesto: header de página con título/breadcrumb por ruta, ver maqueta)* |
| **Menú** | `Sidebar.tsx`: navegación agrupada en secciones (`Principal`, `Comunicación`/`Administración`) que cambian según `user.role`, resaltando el link activo con `pathname === item.href`. | Navegación principal entre las rutas del rol. | ✅ Implementado |
| **Contenido** | `<main className="main-content">{children}</main>` en `DashboardLayout.tsx`; cada `page.tsx` de ruta renderiza tarjetas (`card`, `cards-grid`), tablas (`table-container`) o el chat del Tutor. | Área principal donde se consume/produce información (unidades, progreso, chat). | ✅ Implementado |
| **Acciones** | Botones contextuales dentro del contenido: `btn btn-primary` ("Marcar como Vista", "Iniciar Sesión"), envío de formularios (`handleSubmit`), botón de envío del chat (`chat-send-btn`). | Disparar operaciones de negocio (marcar progreso, enviar mensaje de chat, autenticarse). | ✅ Implementado |
| **Footer** | No existe footer de página. El pie del `Sidebar` (`sidebar-footer`) muestra avatar con iniciales, nombre, correo y botón "🚪 Cerrar Sesión". | Identificación de sesión activa y cierre de sesión. | Parcial — cumple la función de "footer de sesión", pero no de footer de página *(propuesto: footer de página con versión/enlaces institucionales)* |

---

## 3.2.1 Fichas de Descripción de Ventanas (7 Categorías MODESEC)

Cobertura mínima exigida: Login, Dashboard del Estudiante, Unidades de Aprendizaje, Resolución de
Actividad, Chat con el Tutor IA, Progreso/Mastery.

---

### Ficha 1 — Login

| Categoría | Descripción |
|---|---|
| **Imagen** | Tarjeta centrada (`auth-card`) sobre fondo oscuro degradado, sin ilustración gráfica; solo tipografía y formulario. |
| **Nombre de ventana** | Iniciar Sesión (`/login`) |
| **Texto** | Encabezado "🧠 STIRE — Sistema Tutor Inteligente con Repetición Espaciada"; etiquetas "Correo Electrónico" y "Contraseña"; botón "Iniciar Sesión" (con estado "Iniciando sesión..."); enlace "¿No tienes cuenta? Regístrate aquí"; alerta de error "⚠️ {mensaje}". |
| **Audio** | *(propuesto)* Sonido corto de confirmación al iniciar sesión correctamente; tono de error suave (no intrusivo) ante credenciales inválidas. |
| **Video** | *(propuesto)* Micro-clip de bienvenida (10–15 s) explicando qué es STIRE, reproducible opcionalmente debajo del formulario. |
| **Animación** | *(propuesto)* Transición de *fade-in* de la tarjeta al cargar; *shake* sutil del formulario al fallar la validación. |
| **Acciones del estudiante** | Escribir correo y contraseña; enviar formulario (`POST /auth/login`); navegar a `/register` si no tiene cuenta. |

---

### Ficha 2 — Dashboard del Estudiante

| Categoría | Descripción |
|---|---|
| **Imagen** | Grilla de tarjetas (`stats-grid`, `cards-grid`) con iconos emoji grandes (🤖 📈 💬) y barras de progreso de color. |
| **Nombre de ventana** | Panel del Estudiante (`/estudiante`) |
| **Texto** | Saludo personalizado "¡Hola, {nombre}! 👋"; subtítulo "Aquí tienes un resumen de tu progreso en Fundamentos de Algoritmia"; tarjetas de estadística "Total Unidades", "Dominados", "En Práctica", "Por Estudiar"; sección "📋 Recomendaciones de Estudio". |
| **Audio** | *(propuesto)* Notificación sonora discreta cuando llegan nuevas recomendaciones de estudio. |
| **Video** | *(propuesto)* Ninguno planeado en el dashboard principal (se prioriza texto y datos accionables). |
| **Animación** | *(propuesto)* Conteo animado (*count-up*) de las cifras de `stats-grid`; relleno progresivo animado de las barras `progress-bar-fill` al cargar la vista. |
| **Acciones del estudiante** | Navegar a Tutor IA, Progreso o Mensajes desde las tarjetas de acceso rápido; revisar recomendaciones de unidades pendientes. |

---

### Ficha 3 — Unidades de Aprendizaje

| Categoría | Descripción |
|---|---|
| **Imagen** | Cuadrícula de tarjetas `card card-glow`, una por unidad, con badge de estado y barra de dominio coloreada (verde/amarillo/gris según `mastery`). |
| **Nombre de ventana** | Unidades de Aprendizaje (`/estudiante/unidades`) |
| **Texto** | Encabezado "📘 Unidades de Aprendizaje"; subtítulo "Explora los temas de Fundamentos de Algoritmia"; badges de estado ("No visto", "Visto", "En práctica", "Dominado") y de dificultad ("Básico", "Intermedio", "Avanzado"); botón "👁️ Marcar como Vista"; estado vacío "Sin unidades disponibles". |
| **Audio** | *(propuesto)* Sonido de "logro desbloqueado" al pasar una unidad a estado "Dominado". |
| **Video** | *(propuesto)* Reproductor embebido para contenidos teóricos de tipo `video` (el backend ya modela `content.type = 'video'`, pero el frontend actual solo trata el campo `data` como texto/enlace, sin reproductor). |
| **Animación** | *(propuesto)* Transición de color de la barra de dominio al actualizarse tras una entrega calificada; micro-animación de "check" al marcar una unidad como vista. |
| **Acciones del estudiante** | Ver detalle/descripción de la unidad; marcar unidad como vista (`POST /progress/view/:id`); (futuro) iniciar una actividad de la unidad. |

---

### Ficha 4 — Resolución de Actividad

> **Nota de honestidad documental:** esta ventana **no existe todavía como página en el
> frontend** (no hay ruta `/estudiante/actividades/[id]` ni componente equivalente en
> `frontend/src/app/`). El backend sí expone el flujo completo (`POST /submissions/start`,
> `POST /submissions/:id/submit`, motor de evaluación Strategy con 5 tipos de pregunta), por lo
> que esta ficha es una **propuesta de diseño de la ventana faltante**, priorizada por ser el
> núcleo pedagógico del sistema.

| Categoría | Descripción |
|---|---|
| **Imagen** | *(propuesto)* Panel de dos columnas: enunciado + input de respuesta a la izquierda, temporizador y navegación entre preguntas a la derecha. |
| **Nombre de ventana** | Resolución de Actividad *(propuesto: `/estudiante/actividades/[id]`)* |
| **Texto** | *(propuesto)* Título de la actividad, enunciado de la pregunta actual, contador "Pregunta X de N", indicador de intentos restantes (`attemptsAllowed`), botón "Enviar Respuesta". |
| **Audio** | *(propuesto)* Tic sutil del temporizador al quedar menos de 1 minuto (solo si `timeLimit` está definido); sonido de éxito/error tras cada envío. |
| **Video** | *(propuesto)* Ninguno durante la resolución (se evita distraer al estudiante); posible video de instrucciones antes de iniciar. |
| **Animación** | *(propuesto)* Spinner mientras una pregunta `CODING` espera el veredicto asíncrono del Judge Engine (`isCorrect: null` hasta que el sandbox Docker responde); barra de progreso de envío por pregunta. |
| **Acciones del estudiante** | Iniciar intento (`POST /submissions/start`); responder cada tipo de pregunta (seleccionar opción MCQ, escribir/editar código CODING, completar espacios FILL_CODE, ordenar ítems DRAG_DROP, emparejar conceptos MATCHING); enviar el intento completo (`POST /submissions/:id/submit`). |

---

### Ficha 5 — Chat con el Tutor IA

| Categoría | Descripción |
|---|---|
| **Imagen** | Ventana de chat (`chat-container`) con avatar 🧠 en el encabezado, burbujas diferenciadas por rol (`chat-message user` / `chat-message tutor`) y área de entrada tipo textarea. |
| **Nombre de ventana** | Tutor Inteligente (`/tutor`) |
| **Texto** | Encabezado "🤖 Tutor Inteligente" / "Tu asistente personal de Fundamentos de Algoritmia"; mensaje de bienvenida inicial listando capacidades ("Explicar conceptos", "Recomendar qué estudiar", "Resolver dudas"); placeholder "Escribe tu pregunta... (Enter para enviar)". |
| **Audio** | *(propuesto)* Sonido suave de "mensaje recibido" al llegar la respuesta del tutor. |
| **Video** | *(propuesto)* Ninguno — el canal es puramente conversacional por diseño pedagógico (método socrático textual). |
| **Animación** | ✅ Parcialmente implementado: indicador de "escribiendo" con tres puntos animados (`chat-typing-dot`) mientras `isLoading` es verdadero. *(propuesto adicional: scroll suave ya presente vía `scrollIntoView`, mantenerlo como estándar de UX)*. |
| **Acciones del estudiante** | Escribir y enviar un mensaje (`POST /tutor/chat`); leer código formateado en bloques `pre/code` dentro de la respuesta del tutor; continuar la conversación dentro de la ventana de contexto de 6 mensajes. |

---

### Ficha 6 — Progreso / Mastery

| Categoría | Descripción |
|---|---|
| **Imagen** | Tarjetas de estadística superiores (`stats-grid`) + tabla detallada (`table-container`) con una fila por unidad. |
| **Nombre de ventana** | Mi Progreso (`/estudiante/progreso`) |
| **Texto** | Encabezado "📈 Mi Progreso" / "Visualiza tu avance en cada unidad de aprendizaje"; tarjetas "Dominio Promedio", "Unidades Dominadas", "En Práctica"; columnas de tabla "Unidad", "Dificultad", "Estado", "Dominio", "Revisiones", "Última Revisión"; estado vacío "Sin progreso aún". |
| **Audio** | *(propuesto)* Ninguno — vista de consulta, se prioriza silencio para no distraer del análisis de datos. |
| **Video** | *(propuesto)* Ninguno planeado. |
| **Animación** | *(propuesto)* Relleno animado de las barras de dominio por fila al cargar la tabla; resaltado transitorio de la fila cuya unidad acaba de subir de estado tras un repaso SM-2. |
| **Acciones del estudiante** | Consultar su dominio por unidad y su historial de revisiones; identificar visualmente (color) qué unidades requieren refuerzo antes del próximo repaso SM-2 (`review_schedules.nextReviewDate`). |

---

## 3.3 Guía de Metáforas

### Metáfora elegida: **"El Laboratorio Virtual de Algoritmia"**

STIRE adopta la metáfora del **laboratorio virtual** — una de las analogías sugeridas por la
guía MODESEC — como hilo conductor conceptual y visual de toda la interfaz.

#### Justificación pedagógica

Los tres pilares de STIRE (mastery adaptativo, repetición espaciada, tutor socrático) encajan
naturalmente en la lógica de un laboratorio de ciencias:

1. **Unidades de Aprendizaje = Estaciones de Trabajo.** Cada unidad (`learning_units`) es una
   estación del laboratorio donde el estudiante realiza un "experimento" concreto (la actividad).
   No se avanza de estación sin haber completado satisfactoriamente la anterior — igual que un
   protocolo de laboratorio real, reforzando la idea de **dominio progresivo** (umbral de 60 %).
2. **El Tutor IA = Asistente de Laboratorio, no el Investigador Principal.** Un buen asistente de
   laboratorio guía el procedimiento y hace preguntas ("¿qué esperas que pase si cambias esta
   variable?") pero nunca ejecuta el experimento por el estudiante — esto es exactamente la
   restricción socrática ya implementada en `TutorContextService` (nunca escribe el código de la
   solución).
3. **La Repetición Espaciada (SM-2) = Mantenimiento y Recalibración de Equipos.** Un instrumento de
   laboratorio pierde precisión si no se recalibra periódicamente. De la misma forma, el
   conocimiento del estudiante se "descalibra" con el tiempo (curva de Ebbinghaus), y
   `review_schedules` programa las "recalibraciones" (repasos) en intervalos crecientes.
4. **El Judge Engine (Docker Sandbox) = La Cámara de Pruebas Aislada.** El código del estudiante
   se ejecuta en un entorno controlado y aislado (`--network none`, límites de CPU/RAM) — como una
   cámara de pruebas de laboratorio que protege tanto el experimento como el entorno externo.

Esta metáfora es coherente con la estética visual **ya existente** en `frontend/src/app/
globals.css`: fondo oscuro tipo "sala de control" (`--bg-primary: #0f0f1a`, `--bg-card: #16213e`),
tarjetas con resplandor (`card-glow`) que evocan pantallas de instrumentos, y una paleta de
indicador tipo semáforo de laboratorio (`--success: #10b981` verde = experimento exitoso,
`--warning: #f59e0b` ámbar = en progreso/precaución, `--danger: #ef4444` rojo = error/riesgo) que
el sistema ya usa en sus badges de estado.

#### Traducción a decisiones concretas de UI

| Elemento de Diseño | Decisión Derivada de la Metáfora | Estado |
|---|---|---|
| **Color** | Mantener la paleta oscura indigo/cian (`--primary: #6366f1`, `--secondary: #06b6d4`) como "iluminación de consola de laboratorio"; conservar el semáforo verde/ámbar/rojo para estado de dominio y de intentos. | ✅ Ya implementado — se documenta y formaliza como parte de la identidad visual. |
| **Iconografía** | 🧠 como símbolo central del laboratorio cognitivo (ya usado en el logo del Sidebar y en Login); 🤖 para el asistente de laboratorio (Tutor); *(propuesto)* incorporar iconografía adicional de instrumentos (🧪 ⚗️ 📊) en las cards de actividades tipo `CODING` para reforzar la metáfora. | Parcial — el núcleo (🧠, 🤖) ya existe; la extensión es propuesta. |
| **Lenguaje de la interfaz** | Mantener verbos de precisión y experimentación: "Iniciar intento", "Calificación", "Dominio %"; *(propuesto)* introducir micro-copy como "Recalibra tu dominio antes de que expire" en los recordatorios de repaso SM-2, y "Ejecuta tu experimento" como llamado a la acción en la futura ventana de Resolución de Actividad. | Parcial — lenguaje actual es neutro/funcional; la propuesta lo alinea explícitamente con la metáfora. |
| **Estructura espacial** | El Sidebar como "panel de control" fijo a la izquierda (siempre visible, como el tablero de instrumentos del laboratorio) y el contenido principal como la "mesa de trabajo" donde ocurre la actividad. | ✅ Ya implementado en `DashboardLayout.tsx`. |

---

## 3.3.3 Mapa de Navegación

Derivado de las **16 rutas reales** listadas en `frontend/src/app/` y de la navegación por rol
definida en `frontend/src/components/dashboard/Sidebar.tsx`. Se diferencian los flujos de
Estudiante, Docente y Administrador a partir del mismo punto de entrada público.

```mermaid
flowchart TD
    LANDING(["/  — Landing"]) --> LOGIN["/login"]
    LANDING --> REGISTER["/register"]
    REGISTER -->|"registro exitoso"| LOGIN
    LOGIN -->|"role: estudiante"| E_HOME
    LOGIN -->|"role: docente"| D_HOME
    LOGIN -->|"role: admin"| A_HOME

    subgraph ROL_ESTUDIANTE ["Flujo Estudiante"]
        E_HOME["/estudiante\nDashboard"]
        E_UNITS["/estudiante/unidades"]
        E_PROG["/estudiante/progreso"]
        E_MSG["/estudiante/mensajes"]
        E_TUTOR["/tutor"]
        E_ACT["(propuesto)\n/estudiante/actividades/[id]"]

        E_HOME --> E_UNITS
        E_HOME --> E_PROG
        E_HOME --> E_MSG
        E_HOME --> E_TUTOR
        E_UNITS -.->|"no implementado aún"| E_ACT
        E_ACT -.->|"al calificar (evento submission.graded)"| E_PROG
        E_PROG -->|"mastery < 60%"| E_TUTOR
    end

    subgraph ROL_DOCENTE ["Flujo Docente"]
        D_HOME["/docente\nDashboard"]
        D_CLASES["/docente/clases"]
        D_CLASE_ID["/docente/clases/[id]"]
        D_UNITS["/docente/unidades"]
        D_MSG["/docente/mensajes"]

        D_HOME --> D_CLASES
        D_CLASES --> D_CLASE_ID
        D_HOME --> D_UNITS
        D_HOME --> D_MSG
    end

    subgraph ROL_ADMIN ["Flujo Administrador"]
        A_HOME["/admin\nDashboard"]
        A_USERS["/admin/usuarios"]
        A_UNITS["/admin/unidades"]

        A_HOME --> A_USERS
        A_HOME --> A_UNITS
    end
```

### Tabla de Rutas por Rol

| Ruta | Rol(es) que la ven en el Sidebar | Sección del Menú |
|---|---|---|
| `/` | Público (no autenticado) | — Landing |
| `/login`, `/register` | Público (no autenticado) | — Autenticación |
| `/estudiante` | Estudiante | Principal |
| `/estudiante/unidades` | Estudiante | Principal |
| `/estudiante/progreso` | Estudiante | Principal |
| `/estudiante/mensajes` | Estudiante | Comunicación |
| `/tutor` | Estudiante (enlazado también desde `/estudiante`) | Comunicación |
| `/docente` | Docente | Principal |
| `/docente/clases`, `/docente/clases/[id]` | Docente | Principal |
| `/docente/unidades` | Docente | Principal |
| `/docente/mensajes` | Docente | Comunicación |
| `/admin` | Administrador | Administración |
| `/admin/usuarios` | Administrador | Administración |
| `/admin/unidades` | Administrador | Administración |
| `/estudiante/actividades/[id]` *(propuesto)* | Estudiante | Principal — no existe en `Sidebar.tsx` todavía |

---

*Este documento corresponde al Entregable 2 de la Clase 02 (DDSE3) — Avance MODESEC Fase II.
Toda sección marcada (propuesto) requiere validación y priorización del equipo antes de pasar a
implementación.*
