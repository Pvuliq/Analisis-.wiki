### HU-01: Entregar nueva versión de avance del documento
* **Funcionalidad principal:** F-01 Gestión de avances y entregas.
* **Descripción:** Como **Prememorista / Memorista**, quiero entregar una nueva versión de avance de mi documento para que mi Profesor Guía pueda revisarlo de manera oficial.
* **Valor para el usuario/negocio:** Mantiene un registro centralizado de las entregas y evita la pérdida o confusión de versiones a través de canales informales.
* **Criterios de aceptación:**
  1. Dado un proceso de memoria activo, cuando el estudiante adjunta un nuevo documento, entonces el sistema registra la fecha y hora exacta de la entrega.
  2. Dado un documento recién entregado, cuando finaliza la carga, entonces el estado del avance cambia a "Esperando revisión".
  3. Dado que se registró una entrega exitosa, cuando el sistema procesa el documento, entonces notifica automáticamente al Profesor Guía correspondiente.

### HU-02: Registrar observaciones y correcciones sobre el avance
* **Funcionalidad principal:** F-01 Gestión de avances y entregas.
* **Descripción:** Como **Profesor Guía**, quiero registrar mis observaciones y correcciones sobre el avance entregado para que el memorista sepa qué debe mejorar.
* **Valor para el usuario/negocio:** Asegura que la retroalimentación académica quede documentada formalmente en la plataforma de manera auditable.
* **Criterios de aceptación:**
  1. Dado un avance en estado "Esperando revisión", cuando el Profesor Guía ingresa sus observaciones, **entonces** estas quedan vinculadas permanentemente a esa versión específica del documento.
  2. Dado que el profesor finaliza su revisión, cuando confirma la evaluación, entonces el estado de la entrega se actualiza a "Revisado".
  3. Dado que existe una evaluación registrada, cuando el sistema confirma la acción, entonces el sistema envía una notificación al estudiante informando sobre las nuevas correcciones.

### HU-03: Conocer observaciones dadas por el profesor guía
* **Funcionalidad principal:** F-01 Gestión de avances y entregas.
* **Descripción:** Como **Prememorista / Memorista**, quiero conocer las observaciones dadas por mi profesor guía para aplicar las correcciones solicitadas en mi documento.
* **Valor para el usuario/negocio:** Provee un acceso directo e inequívoco a la retroalimentación para que el estudiante pueda iterar su trabajo de forma eficiente.
* **Criterios de aceptación:**
  1. Dado un documento con revisión finalizada, cuando el estudiante consulta su entrega, entonces el sistema despliega las observaciones exactas emitidas por el profesor.
  2. Dado que el estudiante visualiza la evaluación, cuando solicita el detalle, entonces el sistema habilita la descarga del documento adjunto con los comentarios.
  3. Dado un avance sin evaluación, cuando el estudiante intenta consultar las observaciones, entonces el sistema indica claramente que el documento sigue en proceso de revisión.

### HU-04: Conocer lista de estudiantes asignados y sus etapas
* **Funcionalidad principal:** F-02 Supervisión y seguimiento de memoristas.
* **Descripción:** Como **Profesor Guía**, quiero conocer la lista de estudiantes asignados y sus etapas para organizar mis tiempos de revisión.
* **Valor para el usuario/negocio:** Permite al docente planificar su carga académica y tiempos de revisión basándose en el estado actualizado y centralizado de sus alumnos.
* **Criterios de aceptación:**
  1. Dado un Profesor Guía con alumnos a cargo, cuando accede a su panel de seguimiento, entonces el sistema lista únicamente a los estudiantes vinculados a él.
  2. Dado que el profesor visualiza su lista de alumnos, cuando consulta la información de un registro, entonces el sistema exhibe la etapa actual de su proceso de memoria.
  3. Dado un profesor sin alumnos asignados en el periodo actual, cuando consulta su listado, entonces el sistema informa que no posee memoristas a su cargo.

### HU-05: Conocer estado global de procesos de titulación
* **Funcionalidad principal:** F-02 Supervisión y seguimiento de memoristas.
* **Descripción:** Como **Jefe De Carrera**, quiero conocer el estado global de los procesos de titulación para identificar posibles atrasos o cuellos de botella.
* **Valor para el usuario/negocio:** Otorga control y visibilidad gerencial sobre todo el ciclo de egreso, facilitando la toma de decisiones administrativas oportunas.
* **Criterios de aceptación:**
  1. Dado un Jefe de Carrera activo, cuando consulta los procesos de titulación, entonces el sistema presenta el total de memoristas agrupados por su estado de avance.
  2. Dado que se visualiza el resumen global, cuando se filtra por un estado de atraso, entonces el sistema lista detalladamente a los estudiantes en dicha condición crítica.
  3. Dado un proceso de titulación superando el tiempo máximo establecido, cuando el sistema consolida los registros; entonces destaca visualmente la anomalía para la jefatura.

### HU-06: Acceder a información para gestionar salas
* **Funcionalidad principal:** F-02 Supervisión y seguimiento de memoristas.
* **Descripción:** Como **Secretaria**, quiero tener acceso a la información de estudiantes y profesores para disponer de los datos necesarios para gestionar salas.
* **Valor para el usuario/negocio:** Extrae información de contacto y planificación consolidada desde la plataforma para habilitar la logística física y administrativa externa al sistema.
* **Criterios de aceptación:**
  1. Dado un proceso de memoria habilitado para defensa, cuando la Secretaria consulta la información pertinente, entonces el sistema despliega el nombre del estudiante, el Profesor Guía y el Correferente.
  2. Dada la necesidad de informar a los involucrados, cuando la Secretaria visualiza el detalle, entonces el sistema provee los correos electrónicos institucionales de los evaluadores.
  3. Dado un proceso que aún no cuenta con visto bueno, cuando se consultan los alumnos listos para defensa, entonces el sistema omite a dicho estudiante del listado.

### HU-07: Entregar visto bueno formal para la defensa
* **Funcionalidad principal:** F-03 Autorización de defensa.
* **Descripción:** Como **Profesor Guía**, quiero entregar el visto bueno formal para la defensa para que la memoria quede habilitada para el examen de título.
* **Valor para el usuario/negocio:** Formaliza el cierre de la fase de desarrollo y gatilla la logística administrativa para el hito final de titulación.
* **Criterios de aceptación:**
  1. Dado un trabajo de memoria con la revisión aprobada, cuando el Profesor Guía emite su autorización, entonces el estado del proceso cambia a "Apto para defensa".
  2. Dado que el estado del proceso se actualizó a "Apto para defensa", cuando el sistema registra el evento, entonces emite una notificación a Jefatura de Carrera y Secretaría.
  3. Dado un proceso que carece de la versión final del documento, cuando el Profesor Guía intenta emitir el visto bueno, entonces el sistema impide la acción notificando el requisito faltante.

### HU-08: Entregar evaluación del informe final
* **Funcionalidad principal:** F-03 Autorización de defensa.
* **Descripción:** Como **Correferente**, quiero entregar mi evaluación del informe final para que el estudiante pueda conocer mi revisión previa a la defensa.
* **Valor para el usuario/negocio:** Garantiza la transparencia del proceso y el registro de la segunda opinión evaluativa exigida por el reglamento antes del examen oral.
* **Criterios de aceptación:**
  1. Dado un estudiante en la etapa de "Apto para defensa", cuando el Correferente ingresa su evaluación, entonces el sistema la almacena vinculada al registro del estudiante.
  2. Dada la finalización del ingreso evaluativo del Correferente, cuando se procesa la información, entonces el sistema avisa al estudiante de la disponibilidad del nuevo documento de revisión.
  3. Dado que existe una evaluación de correferente ingresada, cuando el estudiante consulta sus revisiones, entonces el sistema despliega los comentarios completos y la calificación propuesta.

### HU-09: Registrar propuesta inicial de tema de memoria
- **Funcionalidad principal:** F-01 Gestión de avances y entregas.
- **Descripción:** Como **Prememorista / Memorista**, quiero registrar la propuesta inicial de mi tema de memoria (indicando su origen y alcance) para que mi Profesor Guía pueda validarla formalmente antes de comenzar el desarrollo.
- **Valor para el usuario/negocio:** Estandariza el inicio del proceso de titulación y asegura que el alumno y el profesor estén alineados sobre el contexto del proyecto (ej. si es feria de software o idea de un profesor) desde el primer día.
- **Criterios de aceptación:**
  1. Dado un estudiante habilitado para iniciar su memoria, cuando ingresa los datos de su propuesta de tema, entonces el sistema almacena la información en estado "Pendiente de validación".
  2. Dado que se ha registrado una nueva propuesta, cuando el sistema procesa el ingreso, entonces notifica automáticamente al Profesor Guía asociado para su revisión.
  3. Dada una propuesta en estado "Pendiente de validación", cuando el Profesor Guía emite su aprobación, entonces el sistema cambia el estado del estudiante habilitándolo para entregar avances del documento.
- **De dónde surge:** Surge como un vacío detectado al revisar el flujo lógico inicial del sistema. Se identificó que, previo a la entrega del primer avance de documento (HU-01), es requisito normativo que el profesor valide la idea, el origen (feria de software, propuesta docente) y el alcance de la memoria.
- **Lugar en la priorización:** Se ubica en el Cuadrante 1 (Alto Valor / Bajo Esfuerzo) de la matriz. Sin embargo, queda bajo la línea de corte actual, ya que el esfuerzo de desarrollo (código y prototipo) de este hito se centra en las 3 HU seleccionadas previamente en el Hito 2 (HU-01, HU-02 y HU-07), según lo exige la pauta.