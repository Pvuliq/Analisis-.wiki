
## 1. Criterios de Evaluación Utilizados 

* **Valor de Negocio:**
  * Alto: Historias indispensables para el flujo de titulación.
  * Bajo: Visualización agregada o consulta secundaria que optimizan la gestión pero no bloquean el avance inmediato.
* **Esfuerzo de Implementación:**
  * Bajo: Operaciones directas de consulta, visualización de datos existentes o formularios simples.
  * Alto: Manejo de archivos (PDFs), transiciones complejas de estados en la base de datos, la lógica de notificaciones.

## 2. Matriz de Valor vs Esfuerzo

![Matriz_esfuerzo-valor](uploads/9444857f9951b5351c74b0c7bd3d1117/Matriz_esfuerzo-valor.png)

## 3. Tabla de Respaldo de Historias de Usuario

| HU | Func. | Rol | Valor | Esfuerzo | Cuadrante | Justificación |
| :---: | :---: | :--- | :---: | :---: | :--- | :--- |
| HU-01 | F-01 | Prememorista / Memorista | Alto | Alto | 2 | Requiere validación de formatos, carga de documentos pesados. Es indispensable para el inicio del flujo del sistema. |
| HU-02 | F-01 | Profesor Guía | Alto | Alto | 2 | Requiere asociar archivos y observaciones a versiones específicas del documento con notificaciones automáticas. |
| HU-03 | F-01 | Prememorista / Memorista | Alto | Bajo | 1 | Consulta directa de retroalimentación, cerrando el ciclo de revisión con bajo esfuerzo técnico. |
| HU-04 | F-02 | Profesor Guía | Bajo | Bajo | 3 | Consulta de lectura y filtrado de estudiantes asignados, optimiza la organización docente pero no detiene el avance de la memoria. |
| HU-05 | F-02 | Jefe de Carrera | Bajo | Alto | 4 | Vista consolidada que exige procesar múltiples estados, requiere que el sistema cuente con datos cargados para ser útil. |
| HU-06 | F-02 | Secretaria | Bajo | Bajo | 3 | Consulta de datos para la logística externa de salas. Es una lectura directa de bajo esfuerzo. |
| HU-07 | F-03 | Profesor Guía | Alto | Bajo | 1 | Habilita el paso a la defensa mediante una validación y cambio de estado puntual en el sistema. |
| HU-08 | F-03 | Correferente | Alto | Alto | 2 | Formaliza la evaluación técnica obligatoria del informe final con registro de notas y observaciones previas al examen oral. |

## 4. Mapa de historias de usuario

![Mapa_de_historias_V1](uploads/619e1b6d6904bfde18b0f18678cf81de/Mapa_de_historias_V1.png)

## 5. Justificaciones
