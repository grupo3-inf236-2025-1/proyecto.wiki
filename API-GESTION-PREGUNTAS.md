# API de Gestión de Preguntas

Esta API permite administrar las preguntas del sistema, incluyendo su creación, lectura, actualización y eliminación.

## Endpoints

### 1. Crear una Nueva Pregunta

Agrega una nueva pregunta al banco de preguntas.

- **Endpoint:** `POST /api/preguntas`
- **Autenticación:** (Especificar si se requiere, ej: Bearer Token)

#### Parámetros del Request (Cuerpo - JSON)

| Campo           | Tipo    | Validación                                  | Descripción                                     |
| :-------------- | :------ | :------------------------------------------ | :---------------------------------------------- |
| `enunciado`     | string  | `required`, `string`                        | El texto principal o enunciado de la pregunta.  |
| `alternativa_a` | string  | `required`, `string`                        | Texto de la opción A.                           |
| `alternativa_b` | string  | `required`, `string`                        | Texto de la opción B.                           |
| `alternativa_c` | string  | `required`, `string`                        | Texto de la opción C.                           |
| `alternativa_d` | string  | `required`, `string`                        | Texto de la opción D.                           |
| `correcta`      | string  | `required`, `in:A,B,C,D`                    | Indica cuál de las alternativas es la correcta. |
| `categoria_id`  | integer | `required`, `exists:categoria_pregunta,id` | ID de la categoría a la que pertenece la pregunta. |

#### Ejemplo de Request

```json
{
  "enunciado": "¿Cuál es la capital de Chile?",
  "alternativa_a": "Valparaíso",
  "alternativa_b": "Santiago",
  "alternativa_c": "Concepción",
  "alternativa_d": "La Serena",
  "correcta": "B",
  "categoria_id": 1
}
```

#### Respuestas

**Éxito (Código 201 Created):** Retorna el objeto de la pregunta recién creada.

```json
{
  "id": 123,
  "enunciado": "¿Cuál es la capital de Chile?",
  "alternativa_a": "Valparaíso",
  "alternativa_b": "Santiago",
  "alternativa_c": "Concepción",
  "alternativa_d": "La Serena",
  "correcta": "B",
  "categoria_id": 1,
  "created_at": "2023-10-27T10:00:00.000000Z",
  "updated_at": "2023-10-27T10:00:00.000000Z"
}
```

**Error de Validación (Código 422 Unprocessable Entity):** Si alguno de los campos no cumple con las reglas de validación.

```json
{
  "message": "The given data was invalid.",
  "errors": {
    "enunciado": [
      "The enunciado field is required."
    ],
    "correcta": [
      "The selected correcta is invalid."
    ]
  }
}
```

### 2. Obtener Todas las Preguntas

Recupera una lista de todas las preguntas existentes.

- **Endpoint:** `GET /api/preguntas`
- **Autenticación:** (Especificar si se requiere)
- **Parámetros del Request:** Ninguno

#### Respuestas

**Éxito (Código 200 OK):** Retorna un array de objetos de pregunta.

```json
[
  {
    "id": 123,
    "enunciado": "¿Cuál es la capital de Chile?",
    "alternativa_a": "Valparaíso",
    "alternativa_b": "Santiago",
    "alternativa_c": "Concepción",
    "alternativa_d": "La Serena",
    "correcta": "B",
    "categoria_id": 1,
    "created_at": "2023-10-27T10:00:00.000000Z",
    "updated_at": "2023-10-27T10:00:00.000000Z"
  },
  {
    "id": 124,
    "enunciado": "¿Resultado de 2+2?",
    "alternativa_a": "3",
    "alternativa_b": "4",
    "alternativa_c": "5",
    "alternativa_d": "6",
    "correcta": "B",
    "categoria_id": 2,
    "created_at": "2023-10-28T11:00:00.000000Z",
    "updated_at": "2023-10-28T11:00:00.000000Z"
  }
]
```

**Error (Código 500 Internal Server Error):** Si ocurre un problema en el servidor.

### 3. Obtener una Pregunta Específica

Recupera los detalles de una pregunta por su ID.

- **Endpoint:** `GET /api/preguntas/{id}`
- **Autenticación:** (Especificar si se requiere)

#### Parámetros de Ruta

| Parámetro | Tipo    | Descripción       |
| :-------- | :------ | :---------------- |
| `id`      | integer | El ID de la pregunta. |

#### Respuestas

**Éxito (Código 200 OK):** Retorna el objeto de la pregunta solicitada.

```json
{
  "id": 123,
  "enunciado": "¿Cuál es la capital de Chile?",
  "alternativa_a": "Valparaíso",
  "alternativa_b": "Santiago",
  "alternativa_c": "Concepción",
  "alternativa_d": "La Serena",
  "correcta": "B",
  "categoria_id": 1,
  "created_at": "2023-10-27T10:00:00.000000Z",
  "updated_at": "2023-10-27T10:00:00.000000Z"
}
```

**Error (Código 404 Not Found):** Si la pregunta con el ID especificado no existe.

```json
{
  "message": "No query results for model [App\\Models\\Pregunta] 12345"
}
```

### 4. Actualizar una Pregunta

Modifica los datos de una pregunta existente.

- **Endpoint:** `PUT /api/preguntas/{id}`
- **Autenticación:** (Especificar si se requiere)

#### Parámetros de Ruta

| Parámetro | Tipo    | Descripción                  |
| :-------- | :------ | :--------------------------- |
| `id`      | integer | El ID de la pregunta a actualizar. |

#### Parámetros del Request (Cuerpo - JSON)

Los campos son opcionales. Solo se actualizarán los campos enviados. La validación `sometimes|required` asegura que si un campo está presente, debe tener un valor.

| Campo           | Tipo    | Validación                                           | Descripción                                     |
| :-------------- | :------ | :--------------------------------------------------- | :---------------------------------------------- |
| `enunciado`     | string  | `sometimes`, `required`, `string`                    | El texto principal o enunciado de la pregunta.  |
| `alternativa_a` | string  | `sometimes`, `required`, `string`                    | Texto de la opción A.                           |
| `alternativa_b` | string  | `sometimes`, `required`, `string`                    | Texto de la opción B.                           |
| `alternativa_c` | string  | `sometimes`, `required`, `string`                    | Texto de la opción C.                           |
| `alternativa_d` | string  | `sometimes`, `required`, `string`                    | Texto de la opción D.                           |
| `correcta`      | string  | `sometimes`, `required`, `in:A,B,C,D`                | Indica cuál de las alternativas es la correcta. |
| `categoria_id`  | integer | `sometimes`, `required`, `exists:categoria_pregunta,id` | ID de la categoría a la que pertenece la pregunta. |

#### Ejemplo de Request (Actualización parcial)

```json
{
  "enunciado": "¿Cuál es la capital actualizada de Chile?",
  "correcta": "B"
}
```

#### Respuestas

**Éxito (Código 200 OK):** Retorna el objeto de la pregunta actualizada.

```json
{
  "id": 123,
  "enunciado": "¿Cuál es la capital actualizada de Chile?",
  "alternativa_a": "Valparaíso",
  "alternativa_b": "Santiago",
  "alternativa_c": "Concepción",
  "alternativa_d": "La Serena",
  "correcta": "B",
  "categoria_id": 1,
  "created_at": "2023-10-27T10:00:00.000000Z",
  "updated_at": "2023-10-29T12:00:00.000000Z"
}
```

**Error de Validación (Código 422 Unprocessable Entity):** Si alguno de los campos enviados no cumple con las reglas de validación.

**Error (Código 404 Not Found):** Si la pregunta con el ID especificado no existe.

### 5. Eliminar una Pregunta

Elimina una pregunta del sistema.

- **Endpoint:** `DELETE /api/preguntas/{id}`
- **Autenticación:** (Especificar si se requiere)

#### Parámetros de Ruta

| Parámetro | Tipo    | Descripción                |
| :-------- | :------ | :------------------------- |
| `id`      | integer | El ID de la pregunta a eliminar. |

#### Respuestas

**Éxito (Código 204 No Content):** Indica que la pregunta fue eliminada correctamente. No hay cuerpo en la respuesta.

**Error (Código 404 Not Found):** Si la pregunta con el ID especificado no existe.