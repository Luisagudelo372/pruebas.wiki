**Tasa de éxito general: 76.6%** (49/64 tareas completadas sin ayuda) | Meta >= 75% ✅

**Satisfacción general (1-5):** No reportada en los datos — **Tasa de abandono:** ~23.4% (15/64 intentos requirieron ayuda)

**Principales hallazgos:**
1. T5 (agregar segundo medicamento) fue la tarea con mayor fricción: solo 5/8 la completaron sin ayuda y el tiempo promedio (5.3 min) superó casi el doble la meta de 3 min, indicando un problema claro de nomenclatura e intuitividad en esa pantalla.
2. Las tareas de consulta e historial (T2, T3, T6) fueron las más fluidas, todas por debajo de 1.8 min y con 7/8 completadas sin ayuda, lo que sugiere que la arquitectura de información del dashboard y sidebar funciona bien.
3. La edición de datos del paciente (T4, T7) presentó leve fricción inicial — algunos usuarios buscaron opciones en el menú principal antes del perfil — pero una vez ubicada la sección, el flujo fue directo.

**Puntos de fricción:**
- Nomenclatura poco clara en la acción de agregar medicamento a un paciente existente (T5).
- Punto de entrada al flujo de registro (inicio y fin del flujo en T1) generó confusión en 2 participantes.
- Botón de guardar no visible de inmediato al editar teléfono (T7).
- Opciones de edición no se buscan intuitivamente dentro del perfil del paciente; algunos usuarios las buscaron primero en el menú principal.

**Fortalezas observadas:**
- El dashboard centraliza bien la información crítica: alertas, historial de llamadas y estado de pacientes son accesibles sin navegación profunda.
- La persistencia de sesión y datos (T8) funcionó sin ningún problema percibido por los usuarios.
- El flujo de registro inicial (T1), aunque de dos pasos, se completó dentro del tiempo meta con la mayoría de participantes desenvolviéndose con naturalidad.
- Las consultas de historial semanal (T6) resultaron fáciles de replicar, lo que indica rutas de navegación consistentes y memorables.

---

## 3.4 Análisis de Resultados

**Conclusiones por hipótesis:**

| Hipótesis | Validada | Observaciones |
|-----------|----------|---------------|
| H1: Registro inicial genera dificultades | Parcialmente | 6/8 lo completaron sin ayuda y dentro del tiempo meta, pero 2 participantes tuvieron problemas al iniciar y terminar el flujo. La dificultad existe pero es menor de lo anticipado. |
| H2: Historial fácil de encontrar (sidebar) | Sí | T2 y T6 tuvieron las tasas de éxito más altas (7/8) y los tiempos más bajos (1.76 y 1.36 min). El sidebar cumple su función como punto de acceso intuitivo. |
| H3: Edición pasa desapercibida | Parcialmente | En T4 no hubo errores de navegación, pero en T7 varios participantes buscaron primero en el menú principal. La edición dentro del perfil no es completamente obvia, aunque una vez encontrada es eficiente. |

**Conclusión general:** La aplicación supera la meta mínima de éxito del 75% y presenta tiempos de tarea competitivos en la mayoría de flujos. El punto crítico a resolver es T5 (agregar segundo medicamento), que concentra la mayor fricción tanto en tasa de éxito como en tiempo. Los flujos de consulta e historial son la mayor fortaleza del producto. Se recomienda priorizar la revisión del lenguaje y la entrada a la pantalla de medicamentos antes de la siguiente iteración.

---

## 3.5 Ajustes

**Cambios aplicados antes de entrega:**

| Ajuste | Complejidad | Estado |
|--------|-------------|--------|
| Renombrar el CTA de agregar medicamento a un paciente existente para que sea más descriptivo y distinguible del flujo de registro inicial | Baja | Hecho |
| Hacer más visible el botón de guardar en la pantalla de edición del perfil del paciente | Baja | Hecho |

**Cambios propuestos para futuro (Sprint 4+):**

| Mejora | Justificación |
|--------|---------------|
| Rediseñar el flujo de T5 (agregar segundo medicamento) con un acceso directo desde el perfil del paciente, separado visualmente del flujo de registro | Fue la única tarea que superó el tiempo meta y la de menor tasa de éxito; representa el mayor riesgo de abandono en uso real |
| Añadir indicadores visuales o tooltips en las opciones de edición del perfil | Varios participantes buscaron edición en el menú principal antes del perfil; un guiño visual reduciría ese error de navegación sin rediseño estructural |