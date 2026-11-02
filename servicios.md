## 1. Tabla Resumen de Servicios

| ID | Servicio | Método | Ruta | HU(s) | Estado |
| :---: | :--- | :---: | :--- | :---: | :---: |
| **S-01** | Subir versión de avance de memoria | POST | `/api/avances` | HU-01 | Implementado |
| **S-02** | Consultar historial de entregas de avance | GET | `/api/avances` | HU-01 / HU-02 | En desarrollo |
| **S-03** | Registrar revisión y retroalimentación | POST | `/api/revisiones` | HU-02 | En desarrollo |
| **S-04** | Validar requisitos y emitir visto bueno para defensa | POST | `/api/defensas/{estudianteId}/autorizacion` | HU-07 | En desarrollo |
| **S-05** | Consultar observaciones y retroalimentación | GET | `/api/revisiones` | HU-03 | En desarrollo |

Nota de arquitectura: Los cinco servicios corresponden a API_TRAMITACION (localhost:8080)

## 2. Fichas Técnicas de Servicios

### S-01: Subir versión de avance de memoria

* HU que soporta: HU-01 (Carga de informe de avance).
* Método y ruta: `POST /api/avances`
* Propósito: Registrar formalmente una nueva entrega de memoria en el sistema, persistiendo los metadatos y el archivo adjunto en la base de datos BD02_TRAMITACION, actualizando el estado del proceso a "Esperando revisión" para habilitar su posterior evaluación por parte del profesor guía.
* Roles autorizados: Prememorista / memorista.
* Estado: Implementado.

#### Entrada
* estudianteId (entero, obligatorio): Identificador numérico del estudiante.
* archivoPdf (binario/archivo, obligatorio): Documento formal de la memoria o avance en formato PDF.

#### Salida (HTTP 201 Created)

```json
{
  "avanceId": 1,
  "estudianteId": 202173001,
  "nombreArchivo": "avance_memoria_v1.pdf",
  "tamanoBytes": 1542000,
  "fechaEntrega": "2026-10-26T18:30:00Z",
  "estado": "Esperando revisión",
  "esVersionFinal": false,
  "mensaje": "Avance registrado exitosamente."
}
```

#### Códigos de Respuesta

* `201 Created`: La entrega del avance fue recibida y almacenada satisfactoriamente en el sistema.
* `400 Bad Request`: Faltan campos obligatorios en el formulario o el archivo cargado no corresponde a un formato PDF válido.
* `403 Forbidden`: El usuario autenticado no posee el rol de memorista asignado a la memoria que intenta actualizar.
* `500 Internal Server Error`: No se pudo registrar el avance.


### S-02: Consultar entregas pendientes de revisión

* HU que soporta: HU-02 (Revisión de avance y retroalimentación).
* Método y ruta: `GET /api/avances`
* Propósito: Permitir al profesor guía consultar y visualizar de forma centralizada todos los avances de memoria que sus estudiantes han entregado y que se encuentran en estado "Esperando revisión", facilitando el acceso rápido a los documentos y fechas límite.
* Roles autorizados: Profesor Guía.
* Estado: En desarrollo.

#### Entrada

* estudianteId (entero, obligatorio): Identificador único del memorista cuyas entregas se consulta.

#### Salida (HTTP 200 OK)

```json
[
  {
    "avanceId": 101,
    "estudianteId": 202173001,
    "nombreArchivo": "avance_memoria_v1.pdf",
    "tamanoBytes": 1542000,
    "fechaEntrega": "2026-10-26T18:30:00Z",
    "estado": "Esperando revisión",
    "esVersionFinal": false
  }
]
```

#### Códigos de Respuesta

* `200 OK`: La consulta se realizó con éxito. Si el memorista no tiene entregas, devuelve una lista vacía `[]`, lo cual también cuenta como un exito.
* `400 Bad Request`: Falta el parámetro estudianteId o no corresponde a un entero positivo.
* `500 Internal Server Error`: No se pudieron consultar los avances.

### S-03: Registrar revisión y retroalimentación

* HU que soporta: HU-02 (Revisión de avance y retroalimentación).
* Método y ruta: `POST /api/revisiones`
* Propósito: Guardar comentarios y revisiones realizados por el profesor guía al avance.
* Roles autorizados: Profesor Guía.
* Estado: En desarrollo.

#### Entrada

* avanceId (entero, obligatorio): Identificador del avance a revisar.
* observaciones (texto, obligatorio):  Comentarios y correcciones para el memorista.
* resultado (texto, obligatorio): Decisión del profesor guía, "Avance suficiente" o "Necesita correcciones".

#### Salida (201 Created)

```json
{
  "id": 201,
  "message": "Revisión guardada",
  "avanceId": 1,
  "resultado": "Avance suficiente"
}
```

#### Códigos de respuesta

* `201 Created`: La revisión quedó registrada exitosamente.
* `400 Bad Request`: Falta un campo obligatorio o el formato es inválido.
* `404 Not Found`: El avance (avanceId) no existe en el sistema.
* `500 Internal Server Error`: No se pudo guardar la revisión.

### S-04: Actualizar estado de habilitación para defensa

* HU que soporta: HU-07 (Validación de checklist y emisión de visto bueno para defensa).
* Método y ruta: `Post /api/defensas/{estudianteId}/autorizacion`
* Propósito: Modificar y actualizar el estado de habilitación a defensa de una memoria en el sistema, cambiando su condición de "No apto para defensa" a "Apto para defensa" tras verificar que cumple con todas las revisiones e hitos reglamentarios requeridos.
* Roles autorizados: Profesor Guía.
* Estado: En desarrollo.

#### Entrada

* estudianteId (entero, obligatorio): Identificador numérico único del memorista.

#### Salida

```json
{
  "estudianteId": 1,
  "estado": "Apto para defensa",
  "versionFinalRegistrada": true,
  "revisionFinalAprobada": true,
  "autorizacionEmitida": true,
  "notificacionesRegistradas": 1,
  "fechaAutorizacion": "2026-10-26T19:20:00Z"
}
```

#### Códigos de Respuesta
* `201 Created`: El visto bueno quedó registrado.
* `200 OK`: El visto bueno ya había sido emitido.
* `400 Bad Request`: Faltan campos obligatorios en el cuerpo JSON o el identificador en la ruta no corresponde a un valor numérico válido.
* `500 Internal Server Error`: No se pudo registrar la autorización de defensa.


### S-05: Consultar observaciones y retroalimentación
 
* HU que soporta: HU-02 (Revisión de avance y retroalimentación)
* Método y ruta: `GET /api/revisiones`
* Propósito: Permitir al memorista consultar las observaciones, correcciones que el profesor guía registró sobre sus avances.
* Roles autorizados: Prememorista / memorista.
* Estado: En desarrollo.

#### Entrada

* No recibe parámetros.

#### Salida

```json
[
  {
    "id": 1,
    "avanceId": 1,
    "documento": "avance_memoria_v1.pdf",
    "profesor_id": 1,
    "observaciones": "Corregir parte 2.",
    "resultado": "Necesita correcciones",
    "fecha_revision": "2026-10-26T19:00:00Z"
  }
]
```

#### Códigos de Respuesta

* `200 OK`: La consulta se realizó con éxito. Si aún no hay revisiones registradas, devuelve una lista vacía [].
* `500 Internal Server Error`: No se pudieron consultar las revisiones.


## 3. Diagramas de Secuencia
**HU-01**

![Diagrama_HU-01](uploads/57530beadbd49b1a1e936cf3cb505200/Diagrama_HU-01.jpg)

**HU-02**

![Diagrama_HU-2.drawio](uploads/c99b1194982b5f8c8ca8f73cf772a3d4/Diagrama_HU-2.drawio.png)

**HU-07**

![Diagrama_HU-07.drawio](uploads/f99b3de3f09dc37507177dc30d902512/Diagrama_HU-07.drawio.png)