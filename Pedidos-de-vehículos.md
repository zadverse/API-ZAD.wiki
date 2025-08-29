## Servicio para registrar/actualizar pedidos de vehículos.

URL: `http://apps.grupo-premier.com.mx:1100/api/zad/vehicles/salesOrders`

## Método: `POST`

* Parametros:
  - `dealerID`: ID de la agencia (M)

* Requiere Autenticación: `Authorization: Bearer <token>`: [`.../api/zad/login`](https://github.com/JCZamudio22/API-ZAD/wiki/login)

- Se espera recibir request body del objeto [`salesOrder`](https://gitlab.com/sadverse/api-zad/-/wikis/Veh%C3%ADculos/Pedidos#objeto-salesorder) para registrar el pedido
- Se ejecutará el "Query" tanto para validar como para registrar, y este regresará el resultado correspondiente. En caso de ERROR del "Query" el servicio debe devolver el Response con error: "salesOrderID" = null y "message" = (mensaje de error)

### Acciones

- Reemplazar las variables del Query por las propiedades del json
- Las colecciones **upsellConcepts** y **promissoryNotes ** se llenan con cada objeto de cada colección, el resto se deben dejar _null_ todas las propiedades

Response exitoso:
```json
{
  "success": true,
  "salesOrderID": = null,
  "message": "Pedido registrado exitosamente"
}
```

Response con error:
```json
{
  "success": false,
  "salesOrderID": = null,
  "message": $Query.message
}
```

## Método PUT

<details>
<summary>Método PUT</summary>

>>>

Este método realizará lo mismo que el Método POST. En el query existe la variable `@metodoAPI` para identificar su validación.

>>>

</details>

## OBJETO salesOrder
```json
{
  "ID": null,
  "number": "011228",
  "date": "2025-08-18",
  "vehicle": {
    "ID": 58956,
    "inventoryNmber": 58956,
    "VIN": "LK6SMAE38TB073706"
  },
  "vendor": {
    "ID": 1,
    "number": 205,
    "names": "GABRIEL",
    "paternalLastName": "CAMARGO",
    "maternalLastName": "CRUZ"
  },
  "customerID": 13,
  "salesType": {
    "ID": 4,
    "description": "CONTADO"
  },
  "totalAmount": 385000,
  "financialAttempt": false,
  "financialAmount": 3000000,
  "taxAmount": 24062.5,
  "taxPercentage": 258500,
  "ISANAmount": 0.00,
  "depositAmount": 0,
  "participationAmmount": 0,
  "bonusAmmount": 0,
  "usedVehicle": {
    "ID": 58951,
    "inventoryNmber": 58951,
    "VIN": "JN8BT27T8GW015174",
    "amount": 125000
  },
  "upsellConcepts": [
    {
      "ID": 25,
      "description": "COMISION X APERTURA",
      "amount": 1500,
      "reference": "2470",
      "expirationDate": "2025-09-20"
    },
    {
      "ID": 17,
      "description": "GASTOS POR COMPROBAR",
      "amount": 1500,
      "reference": "2470",
      "expirationDate": "2025-09-20"
    },
    {
      "ID": 18,
      "description": "GASTOS POR COMPROBAR2(REGALOS)",
      "amount": 1500,
      "reference": "2470",
      "expirationDate": "2025-09-20"
    }
  ],
  "promissoryNotes": [
    {
      "reference": "1",
      "expirationDate": "2025-09-21",
      "amount": 100000
    }
  ],
  "CFDIUsage": {
    "code": "G03",
    "description": "Gastos en general"
  },
  "additional": {
    "salesOrderID": ""
  }
}

```
