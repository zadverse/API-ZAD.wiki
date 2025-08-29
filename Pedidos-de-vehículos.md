## Servicio para registrar/actualizar pedidos de vehículos

URL: `http://apps.grupo-premier.com.mx:1100/api/zad/vehicles/salesOrders`

<details>
<summary>Método POST</summary>
<br>

* Parámetros:
  - `dealerID`: ID de la agencia. [`.../dealers`](https://github.com/zadverse/API-ZAD/wiki/dealers)

* Requiere Autenticación: `Authorization: Bearer <token>`: [`.../login`](https://github.com/zadverse/API-ZAD/wiki/login)

* Indicaciones:
  - Se espera recibir un request body del objeto [`salesOrder`](https://github.com/zadverse/API-ZAD/wiki/Pedidos-de-veh%C3%ADculos#objeto-salesorder) para registrar el pedido.

* Datos requeridos
  - `vehicle`: OBJETO Vehículo
    - `vehicle.ID`: ID del vehículo en el DMS. En caso de no tenerlo enviar `vehicle.inventoryNumber`

* Datos requeridos

  -`vehicle`: OBJETO Vehículo
    -`vehicle.ID`: ID del vehículo en el DMS. En caso de no tenerlo enviar `vehicle.inventoryNumber`


-`vehicle`: OBJETO Vehículo.
    -`vehicle.ID`: ID del vehículo en el DMS. En caso de no tenerlo enviar `vehicle.inventoryNumber`.
    -`vehicle.inventoryNumber`: Número de inventario del vehículo en el DMS. En caso de no tenerlo enviar `vehicle.VIN` y solo en caso de no tener `vehicle.ID`.
    -`vehicle.VIN`: Número de serie o VIN del vehículo. Solo en caso de no tener `vehicle.ID` y `vehicle.inventoryNumber`.
  -`vendor`: OBJETO Asesor de ventas que realiza el pedido.
    -`vendor.ID`: ID del asesor en el DMS. En caso de no tenerlo enviar `vendor.number`.
    -`vendor.number`: Número del asesor en el DMS. En caso de no tenerlo y no tener `vendor.ID` enviar lo siguiente: `vendor.firstName`, `vendor.paternalLastName` y `vendor.maternalLastName`.
    -`vendor.firstName`: Nombre(s) del asesor, solo en caso de no tener `vendor.ID` y `vendor.number`.
    -`vendor.paternalLastName`: Apellido Paterno del asesor, solo en caso de no tener `vendor.ID` y `vendor.number`.
    -`vendor.maternalLastName`: Apellido Materno del asesor, solo en caso de no tener `vendor.ID` y `vendor.number`.
  - `customerID`: ID del cliente en el DMS.
  - `salesType`: OBJETO Tipo de venta.
    - `salesType.ID`: ID del Tipo de venta en el DMS. En caso de no tenerlo enviar `salesType.description`.
    - `salesType.description`: Descripción del Tipo de venta en el DMS. Enviar solo en caso de no contar con `salesType.ID`.
  - `totalAmount`: Importe total de venta del vehículo.
  - `financialAttempt`: Si el asesor intentó vender primero por financiera.
  - `financialAmount`: Importe total de venta del vehículo.
  - `taxPercentage`: Porcentaje de IVA. En caso de no enviar se tomará el predeterminado del DMS.
  - `depositAmount`: Importe del enganche.
  - `participationAmmount`: Importe de Participación.
  - `bonusAmmount`: Importe de Bonificación.
  - `usedVehicle`: OBJETO Vehículo Usado a cuenta.
    - `usedVehicle.ID`: ID del vehículo usado en el DMS. En caso de no tenerlo enviar `usedVehicle.inventoryNumber`.
    - `usedVehicle.inventoryNumber`: Número de inventario del vehículo usado en el DMS. Solo en caso de no tener `usedVehicle.ID`.
    - `usedVehicle.VIN`: Número de serie o VIN del vehículo usado en el DMS. Solo en caso de no tener `usedVehicle.ID` y `usedVehicle.inventoryNumber`.
    - `usedVehicle.amount`: Importe a como se recibe el vehículo usado.
  - `upsellConcepts": COLECCION DE OBJETOS Otros Conceptos adicionales de venta.
    - `upsellConcepts.ID`: ID del concepto adicional de venta. En caso de no tenerlo enviar `upsellConcepts.description`.
    - `upsellConcepts.description`: Descripción del concepto adicional de venta. Enviar solo en caso de no tener `upsellConcepts.ID`.
    - `upsellConcepts.amount`: Importe del concepto adicional de venta.
    - `upsellConcepts.reference`: Referencia del concepto adicional de venta.
    - `upsellConcepts.expirationDate`: Fecha de vencimiento del concepto adicional de venta.
  - `CFDIUsage`: OBJETO Uso de CFDI.
    - `CFDIUsage.code`: Código del Uso del CFDI. En caso de no tenerlo enviar `CFDIUsage.description`.
    - `CFDIUsage.description`: Descripción del Uso del CFDI. Enviar solo en caso de no tener `CFDIUsage.code`.
  - `additional`: OBJETO Datos adicionales.
    - `additional.salesOrderID`: ID del pedido del proveedor para actualizarlo posteriormente.

Response exitoso:
```json
{
  "success": true,
  "salesOrderID": 1234,
  "message": "Pedido registrado exitosamente"
}
```

Response con error:
```json
{
  "success": false,
  "salesOrderID": null,
  "message": "Falta: (datos faltante o inexistente)"
}
```

</details>

<details>
<summary>Método PUT</summary>
<br>

Este método es similar al Método POST.

* Datos requeridos
  - `ID`: ID del pedido en el DMS (Esta propiedad se obtiene del response del Metodo POST).
  - Además se requieren los mismos _Datos requeridos_ en el Método POST.

</details>

### OBJETO salesOrder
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
