## 1. Tabla Resumen de Servicios

| ID | Servicio | Método | Ruta | HU(s) | Estado |
| :---: | :--- | :---: | :--- | :---: | :---: |
| **S-01** | Subir versión de avance de memoria | POST | `/api/avances` | HU-01 | En desarrollo |
| **S-02** | Consultar entregas pendientes de revisión | GET | `/api/revisiones/pendientes` | HU-02 | En desarrollo |
| **S-03** | Registrar revisión y retroalimentación | POST | `/api/revisiones` | HU-02 | En desarrollo |
| **S-04** | Validar requisitos y emitir visto bueno para defensa | PUT | `/api/memorias/{id}/estado-defensa` | HU-07 | En desarrollo |

Nota de arquitectura: Los servicios S-01, S-02 y S-03 corresponden a API_TRAMITACION (puerto 8080), mientras que S-04 es gestionado por API_VALIDACIONES (puerto 8081), tal como se detalla en sus fichas y en el diagrama de secuencia.

## 2. Fichas Técnicas de Servicios

### S-01: Subir versión de avance de memoria

* HU que soporta: HU-01 (Carga de informe de avance).
* Método y ruta: `POST /api/avances`
* Propósito: Registrar formalmente una nueva entrega de memoria en el sistema, persistiendo los metadatos y el archivo adjunto en la base de datos `BD02_TRAMITACION`, actualizando el estado del proceso a "Esperando revisión" para habilitar su posterior evaluación por parte del profesor guía.
* Roles autorizados: Prememorista / memorista.
* Estado: En desarrollo.

#### Entrada
* `estudianteId` (entero, obligatorio): Identificador numérico del estudiante que realiza la entrega.
* `archivoPdf` (binario/archivo, obligatorio): Documento formal de la memoria o avance en formato PDF.

#### Salida (HTTP 201 Created)
```json
{
  "avanceId": 101,
  "estudianteId": 202173001,
  "nombreArchivo": "avance_memoria_v1.pdf",
  "tamanoBytes": 1542000,
  "fechaEntrega": "2026-10-26T18:30:00Z",
  "estado": "Esperando revisión",
  "mensaje": "Avance registrado exitosamente."
}
```

#### Códigos de Respuesta
* `201 Created`: La entrega del avance fue recibida y almacenada satisfactoriamente en el sistema.
* `400 Bad Request`: Faltan campos obligatorios en el formulario o el archivo cargado no corresponde a un formato PDF válido.
* `401 Unauthorized`: El usuario no ha iniciado sesión o la sesión ha caducado.
* `403 Forbidden`: El usuario autenticado no posee el rol de memorista asignado a la memoria que intenta actualizar.
* `413 Payload Too Large`: El documento PDF excede el tamaño máximo permitido por el servidor.

### S-02: Consultar entregas pendientes de revisión

* HU que soporta: HU-02 (Revisión de avance y retroalimentación).
* Método y ruta: `GET /api/revisiones/pendientes`
* Propósito: Permitir al profesor guía consultar y visualizar de forma centralizada todos los avances de memoria que sus estudiantes han entregado y que se encuentran en estado "Esperando revisión", facilitando el acceso rápido a los documentos y fechas límite.
* Roles autorizados: Profesor Guía.
* Estado: En desarrollo.

#### Entrada
* `profesorId` (entero, obligatorio): Identificador único del profesor que consulta sus pendientes.
* `limite` (entero, opcional): Número máximo de entregas a retornar.

#### Salida (HTTP 200 OK)
```json
[
  {
    "avanceId": 101,
    "estudianteNombre": "Javiera Pérez",
    "tituloMemoria": "Portal Web de Gestión de Memorias",
    "version": 1,
    "fechaEntrega": "2026-10-26T18:30:00Z",
    "archivoUrl": "/archivos/avances/avance_memoria_v1.pdf",
    "estado": "Esperando revisión"
  }
]
```
#### Códigos de Respuesta
* `200 OK`: La consulta se realizó con éxito. El backend devuelve la lista en formato JSON con todas las entregas que están en estado "Esperando revisión". (Si el profesor no tiene ninguna memoria pendiente de revisar, devuelve una lista vacía `[]`, lo cual también cuenta como un `200 OK` exitoso).
* `400 Bad Request`: La solicitud viene mal formulada desde el frontend; por ejemplo, si no se envió el parámetro `profesorId` en la URL o si se mandó una letra en vez de un número (ejemplo: `/api/revisiones/pendientes?profesorId=abc`).
* `401 Unauthorized`: El usuario no ha iniciado sesión en el sistema o su sesión caducó, por lo que la API no puede verificar quién está haciendo la consulta.
* `403 Forbidden`: El usuario sí inició sesión, pero no tiene permisos de docente (por ejemplo, si un estudiante intenta entrar directamente a la URL para ver las revisiones asignadas a un profesor).


### S-03: Registrar revisión y retroalimentacion
* HU que soporta: HU-02 (Revisión de avance y retroalimentación).
* Método y ruta: POST /api/revisiones
* Propósito: Guardar comentarios y revisiones realizados por el profesor guía al avance.
* Roles autorizados: Profesor Guía.
* Estado: En desarrollo.

#### Entrada
* `avanceId` (entero, obligatorio): Identificador del avance a revisar.
* `profesorId` (entero, obligatorio): Identificador del profesor que emite la revisión.
* `observaciones` (texto, obligatorio):  Comentarios y correcciones para el memorista.

#### Salida (201 Created)
```json
  {
    "id": 201,
    "avanceId": 103,
    "profesorId": 12,
    "observaciones": "Las correcciones del capítulo 2 están bien. Corregir el formato del diagrama en la sección 3.",
    "fechaRegistro": "2026-10-26"
  }
```

#### Códigos de respuesta
* `201 Created`: La revisión quedo registrada exitosamente.
* `400 Bad Request`: Falta un campo obligatorio o el formato es inválido.
* `401 Unauthorized`: No hay sesión iniciada.
* `403 Forbidden`: El usuario no tiene rol de profesor guía para revisar el avance.
* `404 Not Found`: El avance (avanceId) no existe en el sistema.

### S-04: Actualizar estado de habilitación para defensa

- HU que soporta: HU-07 (Validación de checklist y emisión de visto bueno para defensa).
- Método y ruta: PUT /api/memorias/{id}/estado-defensa
- Propósito: Modificar y actualizar el estado de habilitación a defensa de un proyecto de memoria específico en el sistema, cambiando su condición de "No apto para defensa" a "Apto para defensa" tras verificar que cumple con todas las revisiones e hitos reglamentarios requeridos.
- Roles autorizados: Profesor Guía.
- Estado: En desarrollo.

#### Entrada
* **Parámetros de ruta (Path Parameters):**
  * `id` (entero, obligatorio): Identificador numérico único de la memoria cuyo estado se actualiza.
* **Cuerpo de la petición (application/json):**
  * `profesorId` (entero, obligatorio): Identificador del docente evaluador responsable de la autorización.
  * `estadoDefensa` (texto, obligatorio): Nuevo estado asignado a la memoria (`"Apto para defensa"`).
  * `versionFinalAprobada` (booleano, obligatorio): Confirmación de que el informe final incorpora todas las correcciones solicitadas.
  * `requisitosCompletados` (booleano, obligatorio): Declaración de cumplimiento de hitos y requisitos académicos.
  * `confirmacionVistoBueno` (booleano, obligatorio): Aprobación formal explícita para habilitar el paso a la comisión examinadora.

#### Salida (HTTP 200 OK)
```json
{
  "memoriaId": 80,
  "estadoDefensa": "Apto para defensa",
  "actualizadoPor": 501,
  "vistoBuenoEmitido": true,
  "fechaActualizacion": "2026-10-26T19:20:00Z",
  "mensaje": "Estado de habilitación para defensa actualizado exitosamente a 'Apto para defensa'."
}
```

#### Códigos de Respuesta
- `200 OK`: La actualización se procesó exitosamente y la memoria quedó en estado "Apto para defensa".
- `400 Bad Request`: Faltan campos obligatorios en el cuerpo JSON o el identificador en la ruta no corresponde a un valor numérico válido.
- `401 Unauthorized`: El usuario no ha iniciado sesión o el token de acceso expiró.
- `403 Forbidden`: El usuario autenticado no posee permisos de profesor guía sobre el proyecto de memoria indicado.
- `404 Not Found`: No se encontró ningún registro de memoria con el identificador proporcionado en la ruta.
- `422 Unprocessable Entity`: La solicitud no puede procesarse porque existen revisiones pendientes de resolver o el checklist no cumple las condiciones académicas mínimas para otorgar el visto bueno.


## 3. Diagramas de Secuencia
**HU-01**

<img width="839" height="497" alt="Diagrama de secuencia HU-01 drawio (1)" src="https://github.com/user-attachments/assets/5845291c-17df-4b27-b3cd-ab12e895ef46" />

**HU-02**

<img width="1042" height="567" alt="Diagrama de secuencia HU-02 drawio" src="https://github.com/user-attachments/assets/b2eebb27-45cb-4baf-9af2-153aa85c6b8a" />

**HU-07**

<img width="1011" height="567" alt="Diagrama de secuencia HU-07 drawio" src="https://github.com/user-attachments/assets/807a18e1-dc47-4d3c-9770-86ee455da972" />
