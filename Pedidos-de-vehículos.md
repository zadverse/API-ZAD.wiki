## Servicio para registrar/actualizar pedidos de vehículos.

URL: `http://apps.grupo-premier.com.mx:1100/api/zad/vehicles/salesOrders`

<details>
<summary>Método POST</summary>
>>>

* Parametros:
  - `dealerID`: ID de la agencia (M)

* Requiere Autenticación: `Authorization: Bearer <token>`: [`.../api/zad/login`](https://github.com/JCZamudio22/API-ZAD/wiki/login)

- Se espera recibir request body del objeto [`salesOrder`](https://github.com/zadverse/API-ZAD/wiki/Pedidos-de-veh%C3%ADculos#objeto-salesorder) para registrar el pedido.

Response exitoso:
```json
{
  "success": true,
  "salesOrderID": = 1234,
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

* Datos requeridos
>>>
</details>

<details>
<summary>Método PUT</summary>
>>>

Este método es similar al Método POST.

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
