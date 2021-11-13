---
sidebar_position: 1
title: Añadir Variedad
sidebar_label: Añadir Variedad
---


## 1. Añadir
|MÓDULO |MÉTODO |SHORTNAME|ACTION|<a>*</a>|Endpoint Path | 
|-------------------------|--------------|--------------|--------------|--------------|--------------| 
|variedad|POST|var|add|/|http://178.128.144.217:8006/api/var/add/| 

## 2. Header
:::info
Requiere del Token que se generó en el login, el cual debe ser enviado a través del header de forma obligatoria.
:::

| Nombre | Descripción | Obligatorio | Ejemplo  |
-------------------------------------------------|---- | ---- | ---- |
| **Authorization** |  token de usuario previamente autenticado y cuyo token no haya vencido. | SI :white_check_mark:| Token 26cb29... |



### 2.1 Estructura:

```json
{
    "Authorization": "Token <Token number>"    
}
```

### 2.2 Ejemplo:

```json
{
    "Authorization": "Token 26cb29be0f9b266f9ec6716c22b8f3cc2d6bd848695f905ea1002797241336d8"    
}
```
## 3. Request (Solicitud)

### 3.1 Estructura

```json
{
    "TR_VAR_NOM": ""
}
```

### 3.2 Demo

```json
{
    "TR_VAR_NOM": "Norteño"
}
```

## 4. Response (Respuesta)
### 4.1 Correcto

:::success
Se obtiene un json con los datos de la variedad creada y el status **201**
:::

```json
HTTP 201 Created
Allow: POST, OPTIONS
Content-Type: application/json
Vary: Accept
// highlight-start
{
    "TR_VAR_COD": 20,
    "TR_VAR_NOM": "Norteño"
}
// highlight-end
```

### 4.2 Incorrecto

:::caution
Se obtiene un json con los detalles del error y el status **400**
:::

```json
HTTP 400 Bad Request
Allow: POST, OPTIONS
Content-Type: application/json
Vary: Accept
// highlight-start
{
    "TR_VAR_NOM": [
        "Este campo no puede estar en blanco."
    ]
}
// highlight-end
`````