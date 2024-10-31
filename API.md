# Empleados

Permite manejar una tabla de empleados.

## Endpoints

### `GET` /api/empleados

#### Request 1: No Body
Devuelve todos los empleados dentro de un arreglo.

#### Response Example 1: JSON
```json
[
  {
    "id": 1,
    "nombre": "Raul",
    "fechaDeNacimiento": "1990-06-22T00:00:00.000Z",
    "esDesarrollador": true,
    "descripcion": "Tiene sus años, pero se la banca.",
    "areaDeTrabajoId": 1,
    "fechaDeAlta": "2024-10-30T07:28:09.884Z",
    "updatedAt": "2024-10-30T07:29:41.608Z",
    "fechaDeBaja": "2024-10-30T07:29:41.608Z"
  },
  {
    "id": 2,
    "nombre": "Francisco",
    "fechaDeNacimiento": "2000-03-24T00:00:00.000Z",
    "esDesarrollador": true,
    "descripcion": "Se cambió a Backend, parece estar más contento",
    "areaDeTrabajoId": 2,
    "fechaDeAlta": "2024-10-30T07:28:45.516Z",
    "updatedAt": "2024-10-30T08:25:12.592Z",
    "fechaDeBaja": "2024-10-30T08:25:12.591Z"
  }
]
```


#### Request 2: Body (JSON)
Devuelve un empleado por ID.
```json
{
    "id": number
}
```

#### Request 2: Body (JSON)
Devuelve un empleado por nombre.
```json
{
    "nombre": string
}
```

#### Response Example 2: JSON
```json
{
    "id": 1,
    "nombre": "Raul",
    "fechaDeNacimiento": "1990-06-22T00:00:00.000Z",
    "esDesarrollador": true,
    "descripcion": "Tiene sus años, pero se la banca.",
    "areaDeTrabajoId": 1,
    "fechaDeAlta": "2024-10-30T07:28:09.884Z",
    "updatedAt": "2024-10-30T07:29:41.608Z",
    "fechaDeBaja": "2024-10-30T07:29:41.608Z"
  }
```

### `POST` /api/empleados