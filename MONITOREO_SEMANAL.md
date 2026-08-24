# 📋 Bitácora de Monitoreo Semanal — STIRE

**Proyecto:** STIRE — Sistema Tutor Inteligente con Repetición Espaciada
**Curso:** DDSE3 — 2026-2
**Grupo:** [PENDIENTE: número/nombre de grupo asignado por el docente]
**Docente:** Dr. Raúl Emiro Toscano Miranda
**Repositorio:** https://github.com/JoseTheGoat90/stire-2
**Semana:** [PENDIENTE: número de semana del calendario académico] — Clase 02
**Fecha de corte:** 2026-08-24

---

## §1. Estructura del Equipo y Roles

| Integrante | Rol Principal | Horario de Reunión Individual | GitHub User |
|---|---|---|---|
| [PENDIENTE: nombre] | Líder / Scrum Master | [PENDIENTE: día y hora] | [PENDIENTE: usuario GitHub] |
| [PENDIENTE: nombre] | Desarrollador Frontend | [PENDIENTE: día y hora] | [PENDIENTE: usuario GitHub] |
| [PENDIENTE: nombre] | Desarrollador Backend | [PENDIENTE: día y hora] | [PENDIENTE: usuario GitHub] |
| [PENDIENTE: nombre] | Diseñador UI/UX & Instruccional | [PENDIENTE: día y hora] | [PENDIENTE: usuario GitHub] |

> El historial de commits del repositorio actualmente registra un único autor genérico
> (`Stire Dev <estudiante@stire.local>`), por lo que no fue posible inferir automáticamente
> los nombres reales ni los usuarios de GitHub individuales del equipo. **El equipo debe
> completar esta tabla manualmente** antes de la entrega. Si el proyecto es individual,
> reemplazar la tabla por una sola fila con el nombre del estudiante y marcar los demás
> roles como "N/A — proyecto individual".

---

## §2. Avances del Sprint / Semana Actual

### 2.1 Entregables Cumplidos

- [x] [Backend - Equipo STIRE]: Backend NestJS 11 + TypeORM + MySQL operativo con ~9.900 líneas de TypeScript, 20 controladores, 27 entidades y ~82 endpoints distribuidos en los módulos de identidad, jerarquía académica, motor de evaluación (Strategy Pattern), Judge Engine (cola BullMQ + sandbox Docker), progreso de aprendizaje (mastery), repetición espaciada (SM-2) y Tutor IA.
- [x] [Backend - Equipo STIRE]: Suite de pruebas en verde (18 archivos de test, 103 tests según `README.md`) y 5 migraciones versionadas de base de datos.
- [x] [Frontend - Equipo STIRE]: Interfaz Next.js 16 + React 19 (App Router) con las 16 rutas funcionales para los tres roles (admin, docente, estudiante) más el chat del Tutor IA, incluyendo layout estándar (`DashboardLayout.tsx` + `Sidebar.tsx`) y cliente HTTP centralizado (`frontend/src/lib/api.ts`).
- [x] [Diseño Instruccional - Equipo STIRE]: Documentación técnica y funcional consolidada en `docs/` (visión funcional, arquitectura DDD/MER, flujos de negocio, motores de evaluación/tutor, estándares de seguridad).
- [x] [Equipo STIRE - Sesión Claude Code]: Avance de MODESEC Fase II — Diseño Multimedial (`docs/05_MODESEC_FASE_II.md`), derivado de la jerarquía académica real y de los componentes de interfaz existentes.
- [x] [Equipo STIRE - Sesión Claude Code]: Pitch en inglés de 60 segundos con guión, fonética y prompt ROCAS documentado (`docs/PITCH_EN.md`) — reenfocado, a petición del equipo, como pitch de avance de sprint sobre los entregables reales de esta semana en lugar de pitch de producto.
- [ ] [PENDIENTE: Equipo]: Verificar en clase presencial si algún otro entregable de la guía de Clase 02 quedó fuera del alcance de esta bitácora.

### 2.2 Evidencia de Ingeniería de Prompts

**Herramienta IA utilizada:** Claude Code (agente de ingeniería sobre el repositorio, modelo de
la familia Claude Sonnet 5), ejecutado directamente sobre el código fuente del proyecto.

#### Prompt 1 — Generación de `docs/05_MODESEC_FASE_II.md` (Entregable 2)

| Letra ROCAS | Contenido |
|---|---|
| **R — Rol** | Asistente de ingeniería documentando un LMS educativo real (STIRE), actuando como Diseñador Instruccional/UX que debe producir el Avance MODESEC Fase II sin inventar funcionalidad inexistente. |
| **O — Objetivo** | Producir `docs/05_MODESEC_FASE_II.md` con los 5 componentes exigidos por la guía (Diagrama de Contenidos en 3 módulos, Ventana Estándar con maqueta ASCII, Fichas de Descripción con las 7 categorías MODESEC para 6 ventanas mínimas, Guía de Metáforas y Mapa de Navegación en Mermaid). |
| **C — Contexto** | Suministrado por `CONTEXTO_CLAUDE_CODE.md` (secciones 2–6 y 9): jerarquía académica de 5 niveles, 16 rutas reales del frontend, y la advertencia explícita de que la interfaz **no tiene audio, video ni animaciones** — cualquier propuesta en esas categorías debe marcarse `(propuesto)`. |
| **A — Acción** | 1) Leer `docs/STIRE_FUNCTIONAL_VISION.md`, `01_ARQUITECTURA_Y_DISENO.md` y el código real de `frontend/src/app/`, `DashboardLayout.tsx`, `Sidebar.tsx` y `globals.css` antes de escribir una sola línea. 2) Derivar el Diagrama de Contenidos de la jerarquía Clase→Sección→Tema→Unidad real, no de una jerarquía inventada. 3) Construir la Ventana Estándar a partir de los componentes reales, señalando honestamente qué secciones (Header/Footer) no existen todavía como tales. 4) Cubrir explícitamente la ventana "Resolución de Actividad", verificando primero si existe como ruta — al confirmar que no existe, documentarla como ventana propuesta y no como implementada. 5) Fundamentar la Guía de Metáforas en la paleta de color real (`globals.css`) en vez de proponer una paleta nueva desconectada del código. |
| **S — Salida** | Un único archivo Markdown en `docs/05_MODESEC_FASE_II.md`, con tablas, diagramas Mermaid y una nota de honestidad documental al inicio. |

**Resultado obtenido:** el documento completo con los 5 componentes, incluyendo el hallazgo de que
la ventana "Resolución de Actividad" **no existe aún en el frontend** (solo el backend la soporta),
lo cual se documentó como cuello de botella real (ver §3).

#### Prompt 2 — Generación de `docs/PITCH_EN.md` (Entregable 3)

Documentado en detalle, **incluyendo sus cinco iteraciones** (borrador inicial fuera de rango;
refinamiento a 132 palabras con tabla fonética y lenguaje corporal; reenfoque de "pitch de
producto" a "pitch de avance de sprint"; simplificación quitando el marco de "carencia" y el
cierre abierto a preguntas; y una quinta iteración que agregó un guion base en español —sección
0 de `docs/PITCH_EN.md`, con referencia exacta de dónde ver cada parte de cada entregable— y
bajó el vocabulario del guion en inglés a un nivel más simple — las tres últimas disparadas por
retroalimentación directa y real del equipo, no planeadas de antemano), directamente en
`docs/PITCH_EN.md` §4 — no se duplica aquí para evitar desincronización entre ambos documentos.
Ver [`docs/PITCH_EN.md`](./docs/PITCH_EN.md#4-evidencia-del-prompt-rocas-y-sus-iteraciones).

---

## §3. Cuellos de Botella y Apoyo Requerido

### Bloqueos técnicos reales encontrados durante esta sesión

1. **Falta la ventana de "Resolución de Actividad" en el frontend.** El backend expone el flujo
   completo (`POST /submissions/start`, `POST /submissions/:id/submit`, motor de evaluación con 5
   tipos de pregunta), pero no existe ninguna página en `frontend/src/app/` donde el estudiante
   realmente responda una actividad. Es la ventana pedagógicamente más importante del sistema y
   hoy es la más incompleta. **Se requiere apoyo del equipo para priorizarla en el próximo sprint
   de frontend.**
2. **El historial de Git no permite reconstruir el roster del equipo.** Todos los commits del
   repositorio están firmados por un autor genérico (`Stire Dev <estudiante@stire.local>`), sin
   usuarios de GitHub individuales visibles en el historial. Esto bloqueó completar
   automáticamente la tabla de §1 (integrantes, roles, horarios, GitHub users); quedó con
   marcadores `[PENDIENTE]` que el equipo debe llenar manualmente.
3. **No hay identidad visual documentada previamente.** No existía una paleta de color, tipografía
   o guía de marca formalizada antes de esta sesión. La Guía de Metáforas del Entregable 2 tuvo que
   inferir la paleta directamente de `frontend/src/app/globals.css` (variables CSS `--primary`,
   `--success`, etc.) en lugar de partir de un documento de identidad visual ya aprobado.
4. **Desalineación de tipos Frontend/Backend** (ya señalada en `CONTEXTO_CLAUDE_CODE.md` §5):
   `ProgressState`/`Progress` del frontend no coinciden exactamente con la entidad
   `LearningProgress` del backend. No bloqueó la documentación de esta sesión, pero es deuda
   técnica relevante para cuando se construya la ventana de Resolución de Actividad.

### Dudas concretas para la clase presencial

1. ¿El proyecto STIRE de este repositorio es de desarrollo individual o grupal? La tabla de
   roles de §1 asume un equipo de 4 roles (guía de la Clase 02), pero el historial de commits
   sugiere un único desarrollador.
2. Dado que falta la ventana de Resolución de Actividad, ¿debe implementarse antes de continuar
   con Fase III de MODESEC, o es aceptable seguir documentando sobre el backend existente y
   dejar esa ventana como propuesta hasta el siguiente sprint?
3. ¿La metáfora "Laboratorio Virtual" elegida en el Entregable 2 es válida como única metáfora
   para las 7 categorías MODESEC, o se espera una metáfora distinta por tipo de ventana?

---

*Bitácora generada como parte del Entregable 1 de la Clase 02 (DDSE3). Commit exigido:
`docs: actualiza bitacora semana X`. Recuerda compartir el enlace del repositorio al
docente por la plataforma institucional una vez completados los datos [PENDIENTE].*
