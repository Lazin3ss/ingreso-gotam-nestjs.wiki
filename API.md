# Empleados

Permite manejar una tabla de empleados.

## `GET` /api/empleados

### Request 1: No Body
Devuelve todos los empleados en un arreglo.
### Request 2: Body (JSON)
Devuelve un empleado por ID.
```json
{
    "id": number
}
```
### Request 3: Body (JSON)
Devuelve un empleado por nombre.
```json
{
    "nombre": string
}
```
### Response Example: JSON
```json
{
    "id": 1,
    "nombre": "Nombre de Empleado",
    "fechaDeNacimiento": "1970-01-01T00:00:00.000Z",
    "esDesarrollador": true,
    "descripcion": "Descripción del empleado.",
    "areaDeTrabajoId": 1,
    "fechaDeAlta": "1970-01-01T00:00:00.000Z",
    "updatedAt": "1970-01-01T00:00:00.000Z",
    "fechaDeBaja": "1970-01-01T00:00:00.000Z"
}
```

## `POST` /api/empleados

### Request: Body (JSON)
Agrega un empleado.
```json
{
    "nombre": string,
    "fechaDeNacimiento": string,
    "esDesarrollador": boolean (optional),
    "descripcion": string (optional),
    "areaDeTrabajoId": number (optional)
}
```
### Response Example: JSON
```json
{
    "id": 1,
    "nombre": "Nombre de Empleado",
    "fechaDeNacimiento": "1970-01-01T00:00:00.000Z",
    "esDesarrollador": true,
    "descripcion": "Descripción del empleado.",
    "areaDeTrabajoId": 1,
    "fechaDeAlta": "1970-01-01T00:00:00.000Z",
    "updatedAt": "1970-01-01T00:00:00.000Z",
    "fechaDeBaja": "1970-01-01T00:00:00.000Z"
}
```

## `PATCH` /api/empleados

### Request: Body (JSON)
Modifica la información de un empleado según la ID estipulada.
```json
{
    "id": number
    "nombre": string,
    "fechaDeNacimiento": string,
    "esDesarrollador": boolean (optional),
    "descripcion": string (optional),
    "areaDeTrabajoId": number (optional)
}
```
### Response Example: JSON
```json
{
    "id": 1,
    "nombre": "Nombre de Empleado Modificado",
    "fechaDeNacimiento": "1970-01-01T00:00:00.000Z",
    "esDesarrollador": false,
    "descripcion": "Nueva descripción.",
    "areaDeTrabajoId": 1,
    "fechaDeAlta": "1970-01-01T00:00:00.000Z",
    "updatedAt": "1970-01-01T00:00:00.000Z",
    "fechaDeBaja": "1970-01-01T00:00:00.000Z"
}
```

## `DELETE` /api/empleados

### Request: Body (JSON)
Elimina un empleado según la ID estipulada.
```json
{
    "id": number
}
```

# Áreas de trabajo

Permite manejar una tabla de áreas de trabajo.

## `GET` /api/areasdetrabajo

### Request 1: No Body
Devuelve todas las áreas de trabajo en un arreglo.
### Request 2: Body (JSON)
Devuelve un área de trabajo por ID.
```json
{
    "id": number
}
```
### Request 3: Body (JSON)
Devuelve un área de trabajo por nombre, y te permite crear una en caso de que no se encuentre.
```json
{
    "nombre": string,
    "createIfDoesntExist": boolean
}
```
### Response Example: JSON
```json
[
    {
        "id": 1,
        "nombre": "Nombre de área de trabajo",
        "cretedAt": "1970-01-01T00:00:00.000Z",
        "updatedAt": "1970-01-01T00:00:00.000Z"
    }
    {
        "id": 2,
        "nombre": "Nombre de segunda área de trabajo",
        "cretedAt": "1970-01-01T00:10:00.000Z",
        "updatedAt": "1970-01-01T00:10:00.000Z"
    }
]
```

## `POST` /api/areasdetrabajo

### Request: Body (JSON)
Agrega un área de trabajo.
```json
{
    "nombre": string
}
```
### Response Example: JSON
```json
{
    "id": 1,
    "nombre": "Nombre de área de trabajo",
    "cretedAt": "1970-01-01T00:00:00.000Z",
    "updatedAt": "1970-01-01T00:00:00.000Z"
}
```

## `PATCH` /api/areasdetrabajo

### Request: Body (JSON)
Modifica la información de un área de trabajo según la ID estipulada.
```json
{
    "id": number,
    "nombre": string
}
```
### Response Example: JSON
```json
{
    "id": 1,
    "nombre": "Nombre de área de trabajo modificada",
    "cretedAt": "1970-01-01T00:00:00.000Z",
    "updatedAt": "1970-01-01T00:00:00.000Z"
}
```

## `DELETE` /api/areasdetrabajo

### Request: Body (JSON)
Elimina un área de trabajo según la ID estipulada.
```json
{
    "id": number
}