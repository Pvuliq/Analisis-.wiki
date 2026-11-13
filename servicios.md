## 1. Tabla Resumen de Servicios

| ID | Servicio | Método | Ruta | HU(s) | Estado |
| :---: | :--- | :---: | :--- | :---: | :---: |
| **S-01** | Subir versión de avance de memoria | POST | `/api/avances` | HU-01 | Implementado |
| **S-02** | Consultar historial de entregas de avance | GET | `/api/avances` | HU-01 / HU-02 | Implementado |
| **S-03** | Registrar revisión y retroalimentación | POST | `/api/revisiones` | HU-02 | Implementado |
| **S-04** | Validar requisitos y emitir visto bueno para defensa | POST | `/api/defensas/{estudianteId}/autorizacion` | HU-07 | Implementado |
| **S-05** | Consultar entregas pendientes de revisión | GET | `/api/revisiones/pendientes` | HU-02 | Implementado |
| **S-06** | Consultar estado y requisitos de autorización de defensa | GET | `/api/defensas/{estudianteId}` | HU-07 | Implementado |
| **S-07** | Registrar propuesta inicial de tema de memoria | POST | `/api/propuestas` | HU-09 | Documentado |
| **S-08** | Consultar propuesta inicial registrada del estudiante | GET | `/api/propuestas/{estudianteId}` | HU-09 | Documentado |
***


Nota de arquitectura: Los cinco servicios corresponden a API_TRAMITACION (localhost:8080)

## 2. Fichas Técnicas de Servicios

### S-01: Subir versión de avance de memoria

- HU que soporta: HU-01 (Entregar nueva versión de avance del documento).
- Método y ruta: `POST /api/avances`
- Propósito: Registrar una nueva entrega en PDF del memorista, guardar la fecha y hora exacta y dejarla en estado "Esperando revisión" para el profesor guía.
- Roles autorizados: Prememorista / Memorista.
- Estado: Implementado.

#### Entrada

- estudianteId (texto, obligatorio): ROL del memorista.
- archivoPdf (archivo PDF, obligatorio): Documento de avance a entregar.
- profesorGuiaId (texto, opcional): ROL del profesor guía.
- esVersionFinal (booleano, obligatorio): Indica si corresponde a la versión final de la memoria (`true` o `false`).

#### Salida

```json
{
  "avanceId": 1,
  "estudianteId": "202473021-5",
  "nombreArchivo": "avance_memoria_v1.pdf",
  "tamanoBytes": 1542000,
  "fechaEntrega": "2026-10-26T18:30:00.000Z",
  "estado": "Esperando revisión",
  "esVersionFinal": false,
  "mensaje": "Avance registrado exitosamente."
}
```

#### Códigos de Respuesta

- `201 Created`: El avance quedó guardado correctamente.
- `400 Bad Request`: Falta el archivo PDF, falta el estudiante o el archivo supera el tamaño permitido.
- `500 Internal Server Error`: Error interno al guardar el avance.

### S-02: Consultar historial de entregas de avance

- HU que soporta: HU-01 y HU-02 (Consulta de entregas del memorista).
- Método y ruta: `GET /api/avances`
- Propósito: Listar todas las versiones de avance entregadas por un memorista, con su estado actual.
- Roles autorizados: Prememorista / Memorista, Profesor Guía.
- Estado: Implementado.

#### Entrada

- estudianteId (texto, obligatorio): ROL del memorista.

#### Salida

```json
[
  {
    "avanceId": 101,
    "estudianteId": "202473021-5",
    "profesorGuiaId": "202473009-6",
    "nombreArchivo": "avance_memoria_v1.pdf",
    "tamanoBytes": 1542000,
    "fechaEntrega": "2026-10-26T18:30:00.000Z",
    "estado": "Esperando revisión",
    "esVersionFinal": 0
  }
]
```

#### Códigos de Respuesta

- `200 OK`: Lista de entregas obtenida con éxito (devuelve `[]` si aún no hay entregas).
- `400 Bad Request`: Falta el parámetro `estudianteId` o su formato es inválido.
- `500 Internal Server Error`: Error interno al consultar los avances.

### S-03: Registrar revisión y retroalimentación

- HU que soporta: HU-02 (Registrar observaciones y correcciones sobre el avance).
- Método y ruta: `POST /api/revisiones`
- Propósito: Guardar las observaciones del profesor guía asociadas a un avance específico y cambiar el estado de esa entrega a "Revisado".
- Roles autorizados: Profesor Guía.
- Estado: Implementado.

#### Entrada

- avanceId (entero, obligatorio): Identificador del avance que se está revisando.
- observaciones (texto, obligatorio): Comentarios o correcciones para el memorista.
- resultado (texto, obligatorio): Decisión de la revisión ("Avance suficiente" o "Necesita correcciones").

#### Salida

```json
{
  "message": "Revisión guardada y estado actualizado",
  "id": 201,
  "avanceId": 1,
  "resultado": "Avance suficiente"
}
```

#### Códigos de Respuesta

- `201 Created`: La revisión quedó guardada y el avance pasó a estado "Revisado".
- `400 Bad Request`: Falta algún campo obligatorio o el identificador del avance no es válido.
- `500 Internal Server Error`: Error interno al guardar la revisión.

### S-04: Validar requisitos y emitir visto bueno para defensa

- HU que soporta: HU-07 (Entregar visto bueno formal para la defensa).
- Método y ruta: `POST /api/defensas/{estudianteId}/autorizacion`
- Propósito: Verificar que el memorista tenga su versión final entregada y aprobada, cambiar el estado de la memoria a "Apto para defensa" y notificar automáticamente a Jefatura de Carrera y Secretaría.
- Roles autorizados: Profesor Guía.
- Estado: Implementado.

#### Entrada

- estudianteId (texto, obligatorio): ROL del memorista.

#### Salida

```json
{
  "estudianteId": "202473021-5",
  "estado": "Apto para defensa",
  "versionFinalRegistrada": true,
  "revisionFinalAprobada": true,
  "autorizacionEmitida": true,
  "notificacionesRegistradas": 2,
  "fechaAutorizacion": "2026-10-26T19:20:00.000Z"
}
```

#### Códigos de Respuesta

- `201 Created`: Visto bueno emitido y notificaciones registradas.
- `200 OK`: El visto bueno ya había sido emitido previamente.
- `400 Bad Request`: El formato de `estudianteId` es inválido.
- `500 Internal Server Error`: Error interno al registrar la autorización.

### S-05: Consultar entregas pendientes de revisión

- HU que soporta: HU-02 (Registrar observaciones y correcciones sobre el avance).
- Método y ruta: `GET /api/revisiones/pendientes`
- Propósito: Listar todos los avances entregados que aún no han sido revisados, para que el profesor guía pueda seleccionarlos y evaluarlos.
- Roles autorizados: Profesor Guía.
- Estado: Implementado.

#### Entrada

- No recibe parámetros.

#### Salida

```json
[
  {
    "avanceId": 101,
    "estudianteIdentificacion": "202473021-5",
    "estudianteId": "202473021-5",
    "profesorGuiaId": "202473009-6",
    "nombreArchivo": "avance_memoria_v1.pdf",
    "tamanoBytes": 1542000,
    "fechaEntrega": "2026-10-26T18:30:00.000Z",
    "estado": "Esperando revisión",
    "esVersionFinal": 0
  }
]
```

#### Códigos de Respuesta

- `200 OK`: Lista de entregas pendientes obtenida con éxito.
- `500 Internal Server Error`: Error interno al consultar las entregas pendientes.

### S-06: Consultar estado y requisitos de autorización de defensa

- HU que soporta: HU-07 (Entregar visto bueno formal para la defensa).
- Método y ruta: `GET /api/defensas/{estudianteId}`
- Propósito: Consultar el estado actual del proceso de defensa de un memorista y comprobar si cumple con los requisitos previos (versión final subida, revisión aprobada y visto bueno emitido).
- Roles autorizados: Profesor Guía.
- Estado: Implementado.

#### Entrada

- estudianteId (texto, obligatorio): ROL del memorista.

#### Salida

```json
{
  "estudianteId": "202473021-5",
  "estado": "En revisión final",
  "versionFinalRegistrada": true,
  "revisionFinalAprobada": false,
  "autorizacionEmitida": false,
  "notificacionesRegistradas": 0,
  "fechaAutorizacion": null
}
```

#### Códigos de Respuesta

- `200 OK`: Estado y requisitos consultados correctamente.
- `500 Internal Server Error`: Error interno al consultar el estado de defensa.

### S-07: Registrar propuesta inicial de tema de memoria

- HU que soporta: HU-09 (Registrar propuesta inicial de tema de memoria).
- Método y ruta: `POST /api/propuestas`
- Propósito: Registrar los antecedentes iniciales de la memoria del estudiante y dejar la propuesta en estado "Pendiente de validación".
- Roles autorizados: Prememorista / Memorista.
- Estado: Implementado.

#### Entrada

- estudianteId (texto, obligatorio): ROL del memorista.
- tituloProvisional (texto, obligatorio): Título provisional de la memoria (máx. 100 caracteres).
- profesorGuiaId (texto, obligatorio): ROL del profesor guía seleccionado.
- correoInstitucional (texto, obligatorio): Correo `@usm.cl` del memorista.
- telefonoContacto (texto, obligatorio): Teléfono de contacto.
- origenMemoria (texto, obligatorio): Origen del tema seleccionado.
- descripcionProblema (texto, obligatorio): Descripción del problema (máx. 1000 caracteres).
- alcanceObjetivos (texto, obligatorio): Alcance y objetivos (máx. 1000 caracteres).
- compromisoEtico (booleano, obligatorio): Aceptación del compromiso ético.

#### Salida

```json
{
  "propuestaId": 1,
  "estudianteId": "202473021-5",
  "tituloProvisional": "Sistema de gestión de memorias",
  "estado": "Pendiente de validación",
  "mensaje": "Propuesta registrada exitosamente."
}
```

#### Códigos de Respuesta

- `201 Created`: Propuesta registrada correctamente.
- `400 Bad Request`: Faltan campos obligatorios, formato inválido o límite de caracteres excedido.
- `500 Internal Server Error`: Error interno al registrar la propuesta.

### S-08: Consultar propuesta inicial registrada del estudiante

- HU que soporta: HU-09 (Registrar propuesta inicial de tema de memoria).
- Método y ruta: `GET /api/propuestas/{estudianteId}`
- Propósito: Verificar si el estudiante ya tiene una propuesta registrada para ocultar el formulario.
- Roles autorizados: Prememorista / Memorista, Profesor Guía.
- Estado: Implementado.

#### Entrada

- estudianteId (texto, obligatorio): ROL del memorista.

#### Salida

```json
{
  "existe": true,
  "estado": "Pendiente de validación"
}
```

#### Códigos de Respuesta

- `200 OK`: Consulta realizada con éxito (si no tiene propuesta.
- `400 Bad Request`: El formato de `estudianteId` es inválido.
- `500 Internal Server Error`: Error interno al consultar la propuesta.

## 3. Diagramas de Secuencia

**HU-01**

![Diagrama_HU-01](uploads/57530beadbd49b1a1e936cf3cb505200/Diagrama_HU-01.jpg)

**HU-02**

![Diagrama_HU-2.drawio](uploads/c99b1194982b5f8c8ca8f73cf772a3d4/Diagrama_HU-2.drawio.png)

**HU-07**

![Diagrama_HU-07.drawio](uploads/f99b3de3f09dc37507177dc30d902512/Diagrama_HU-07.drawio.png)