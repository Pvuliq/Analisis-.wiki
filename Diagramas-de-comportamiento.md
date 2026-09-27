A continuación se presentan los diagramas que modelan el comportamiento de las funcionalidades prioritarias del sistema.

### HU-01: Entregar nueva versión de avance del documento

![Diagrama_de_Secuencia_HU-01](uploads/3399c87a4f7fa788119144de5743423b/Diagrama_de_Secuencia_HU-01.png)

* **Historia de Usuario:** HU-01: Entregar nueva versión de avance del documento.
* **Tipo de diagrama y escenario:** Diagrama de Secuencia. Escenario: Curso normal (el estudiante adjunta el archivo correctamente, el sistema lo procesa, cambia su estado y notifica automáticamente al docente).
* **Actores y objetos participantes:**
  * Actores: `Prememorista / Memorista`, `Profesor Guía`.
  * Boundary (Frontera): `InterfazEntrega`.
  * Control: `ControlEntrega`.
  * Entidad: `v:VersionEntrega`.
* **Justificación:** Un diagrama de secuencia es apropiado porque interesa representar las interacciones específicas en el tiempo. Modela el intercambio de mensajes entre el actor y el sistema, y cómo los objetos internos colaboran cronológicamente para persistir el avance y gatillar la notificación asíncrona.

---

### HU-02: Registrar observaciones y correcciones sobre el avance

![Diagrama_de_Actividades_HU-02](uploads/4dd14fea61876fdc1c372a6f5d79d5b5/Diagrama_de_Actividades_HU-02.png)

* **Historia de Usuario:** HU-02: Registrar observaciones y correcciones sobre el avance entregado.
* **Tipo de diagrama y escenario:** Diagrama de Actividades. Escenario: Curso normal con bifurcación de decisión (el docente evalúa el documento y toma distintos caminos dependiendo de si el avance cumple o no con el estándar esperado).
* **Actores y objetos participantes:**
  * Actor: `Profesor Guía`.
* **Justificación:** Un diagrama de actividades es el más adecuado cuando interesa representar un flujo de trabajo y sus decisiones. Modela visualmente las rutas alternativas de la evaluación docente (corrección mayor vs. observaciones formativas) antes de converger en la vinculación del archivo y la actualización final del estado.

---

### HU-07: Entregar visto bueno formal para la defensa

![Diagrama_de_Estados_HU-07](uploads/5d2b25defe054e93c6340e13161c7c9e/Diagrama_de_Estados_HU-07.png)

* **Historia de Usuario:** HU-07: Entregar visto bueno formal para la defensa.
* **Tipo de diagrama y escenario:** Diagrama de Estados. Escenario: Cambio de estado del proceso de titulación ante la emisión del visto bueno, incluyendo el escenario alternativo de bloqueo por falta de cumplimiento de requisitos.
* **Actores y objetos participantes:**
  * Entidad del Dominio: `Memoria` (o Proceso de Titulación).
* **Justificación:** Un diagrama de estados es apropiado porque lo relevante es el cambio de estado de un concepto del dominio. Permite evidenciar cómo el sistema controla las reglas de negocio, autorizando la transición hacia "Apto para defensa" solo cuando se cumplen las condiciones, o impidiendo la acción si los requisitos previos no están satisfechos.