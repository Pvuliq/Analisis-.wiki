## 1. Tabla Resumen de Servicios

| ID | Servicio | Método | Ruta | HU(s) | Estado |
| :---: | :--- | :---: | :--- | :---: | :---: |
| **S-01** | Subir versión de avance de memoria | `POST` | `/api/avances` | HU-01 | En desarollo |
| **S-02** | Consultar entregas pendientes de revisión | `GET` | `/api/revisiones/pendientes` | HU-02 | En desarollo |
| **S-03** | Registrar revisión y retroalimentación | `POST` | `/api/revisiones` | HU-02 | En desarollo |
| **S-04** | Validar requisitos y emitir visto bueno para defensa | `POST` | `/api/defensas/autorizar` | HU-07 | En desarollo |

## 2. Fichas Técnicas de Servicios

### S-02: Consultar entregas pendientes de revisión

* HU que soporta: HU-02 (Revisión de avance y retroalimentación).
* Método y ruta: `GET /api/revisiones/pendientes`
* Propósito: Permitir al profesor guía consultar y visualizar de forma centralizada todos los avances de memoria que sus estudiantes han entregado y que se encuentran en estado "Esperando revisión", facilitando el acceso rápido a los documentos y fechas límite.
* Roles autorizados: Profesor Guía.
* Estado: En desarollo.

#### Entrada
* `profesorId` (entero, obligatorio): Identificador único del profesor que consulta sus pendientes.
* `limite` (entero, opcional): Número máximo de entregas a retornar.

#### Salida Exitosa (HTTP 200 OK)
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

#### Códigos de Respuesta
* `200 OK`: La consulta se realizó con éxito. El backend devuelve la lista en formato JSON con todas las entregas que están en estado "Esperando revisión". (Si el profesor no tiene ninguna memoria pendiente de revisar, devuelve una lista vacía `[]`, lo cual también cuenta como un `200 OK` exitoso).
* `400 Bad Request`: La solicitud viene mal formulada desde el frontend; por ejemplo, si no se envió el parámetro `profesorId` en la URL o si se mandó una letra en vez de un número (ejemplo: `/api/revisiones/pendientes?profesorId=abc`).
* `401 Unauthorized`: El usuario no ha iniciado sesión en el sistema o su sesión caducó, por lo que la API no puede verificar quién está haciendo la consulta.
* `403 Forbidden`: El usuario sí inició sesión, pero no tiene permisos de docente (por ejemplo, si un estudiante intenta entrar directamente a la URL para ver las revisiones asignadas a un profesor).

## 3. Diagramas de Secuencia