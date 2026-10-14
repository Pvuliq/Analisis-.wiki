
## 1. Criterios de evaluación utilizados 

* **Valor de negocio:**
  * Alto: Historias indispensables para el flujo del sistema.
  * Bajo: Visualización agregada o consulta secundaria que optimizan la gestión pero no bloquean el avance inmediato.
* **Esfuerzo de implementación:**
  * Bajo: Operaciones directas de consulta, visualización de datos existentes o formularios simples.
  * Alto: Manejo de archivos (PDFs), transiciones complejas de estados en la base de datos, la lógica de notificaciones.

## 2. Matriz de Valor vs Esfuerzo

![Matriz_esfuerzo-valor](uploads/022e5b3de76103829f8d3b962ada16fd/Matriz_esfuerzo-valor.png)

link: https://miro.com/app/board/uXjVHhnuNwk=/?share_link_id=155969862679

## 3. Tabla de respaldo

| HU | Func. | Rol | Valor | Esfuerzo | Cuadrante | Justificación |
| :---: | :---: | :--- | :---: | :---: | :--- | :--- |
| HU-01 | F-01 | Prememorista / Memorista | Alto | Alto | 2 | Requiere validación de formatos, carga de documentos pesados. Es indispensable para el inicio del flujo del sistema. |
| HU-02 | F-01 | Profesor Guía | Alto | Alto | 2 | Requiere asociar archivos u observaciones a versiones del documento con notificaciones. |
| HU-03 | F-01 | Prememorista / Memorista | Alto | Bajo | 1 | Consulta directa de retroalimentación, cerrando el ciclo de revisión con bajo esfuerzo técnico. |
| HU-04 | F-02 | Profesor Guía | Bajo | Bajo | 3 | Consulta de lectura y filtrado de estudiantes asignados, optimiza la organización docente pero no detiene el avance de la memoria. |
| HU-05 | F-02 | Jefe de Carrera | Bajo | Alto | 4 | Vista consolidada que exige procesar múltiples estados, requiere que el sistema cuente con datos cargados para ser útil. |
| HU-06 | F-02 | Secretaria | Bajo | Bajo | 3 | Consulta de datos para la logística externa de salas. Es una lectura directa de bajo esfuerzo. |
| HU-07 | F-03 | Profesor Guía | Alto | Bajo | 1 | Habilita el paso a la defensa mediante una validación y cambio de estado puntual en el sistema. |
| HU-08 | F-03 | Correferente | Alto | Alto | 2 | Formaliza la evaluación técnica obligatoria del informe final con registro de notas y observaciones previas al examen oral. |
| HU-09 | F-01 | Prememorista / Memorista | Alto | Bajo | 1 | Formulario estructurado para registro de tema y alcance en base de datos. Esencial para iniciar el proceso formal antes de admitir entregas de avance. |

## 4. Mapa de historias de usuario

![Mapa_de_historias](uploads/20e90a8a7ac8359b565718e324324fce/Mapa_de_historias.png)

link: https://miro.com/app/board/uXjVHhgUYiU=/?share_link_id=974868063281

## 5. Justificaciones

### Historias seleccionadas

* **HU-01: Entregar nueva versión de avance del documento (Funcionalidad: F-01 | Rol: Prememorista / Memorista):**  
  Se ubica en el Cuadrante 2 (Planificar) debido al esfuerzo técnico que implica la validación, subida y almacenamiento de archivos PDF. Se seleccionó de forma prioritaria porque es una de las partes más importantes del sistema, sin la carga de borradores por parte del alumno, no existe información sobre la cual operar revisiones, avances ni reportes posteriores. Atiende de forma directa la necesidad dada por el cliente de evitar el extravío de versiones por canales informales y ayuda directamente al **Objetivo de Producto 1**.

* **HU-02: Registrar observaciones y correcciones sobre el avance (Funcionalidad: F-01 | Rol: Profesor Guía):**  
  Se ubica en el Cuadrante 2 (Planificar) por requerir la vinculación de archivos, comentarios estructurados y emisión de notificaciones docentes. Su inclusión inmediata tras HU-01 es indispensable para la interacción esencial del proceso académico. Permite al profesor evaluar formalmente el trabajo y dejar un respaldo de las observaciones o comentarios, evitando la falta de seguimiento y registro de las correcciones, contribuyendo al **Objetivo de Proyecto 1**.

* **HU-07: Entregar visto bueno formal para la defensa (Funcionalidad: F-03 | Rol: Profesor Guía):**  
  Se ubica en el Cuadrante 1 (Hacer primero) por presentar un alto valor asociado a un esfuerzo técnico bajo. Se seleccionó para incorporar tempranamente el hito de término del ciclo de desarrollo, asegurando que el sistema controle las reglas que declaran a un memorista apto para rendir su examen. Con esta historia, el alcance seleccionado amplía su cobertura hacia una segunda capacidad de negocio (**F-03**) y materializa el **Objetivo de Producto 3**.

### Historias no seleccionadas

* **HU-03 (Conocer observaciones dadas por el profesor guía):**  
  A pesar de estar posicionada en el Cuadrante 1 (Hacer primero) por su bajo esfuerzo como consulta de lectura, quedó fuera de este primer corte debido a que depende de otras HU. Resulta técnicamente inviable consultar observaciones si previamente no se han construido y estabilizado los módulos de entrega del estudiante (HU-01) y revisión del docente (HU-02).

* **HU-08 (Entregar evaluación del informe final):**  
  Permanece bajo la línea de corte dado que el reglamento académico condiciona la participación del Correferente a que el trabajo ya cuente con la autorización y visto bueno emitido por el Profesor Guía (HU-07).

* **HU-04, HU-06 y HU-05 (Funcionalidad F-02 - Supervisión y seguimiento):**  
  Las vistas de consulta de alumnos por profesor (HU-04), extracción de datos para secretaría (HU-06) y el panel general para jefatura (HU-05) corresponden a funcionalidades de apoyo y reportería. Se pospusieron intencionalmente porque requieren que el flujo operativo de entregas y cambios de estado (F-01 y F-03) esté en funcionamiento y generando registros reales sobre los cuales consultar.