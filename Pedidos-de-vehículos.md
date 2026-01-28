## Servicio para administrar pedidos de vehículos

|Fecha|Usuario|Revisión|
|-----|-------|--------|
|01/10/2025|JC|Se agrega a la documentación el objeto `promissoryNotes` que se omitió por error|
|01/10/2025|JC|En caso de no contar con alguna propiedad de los objetos `upsellConcepts` y `promissoryNotes` enviarlas con valor _null_|
|10/11/2025|JC|Se modifican las propiedades del objeto `salesOrders`:  participationAmmount -> participationAmount y bonusAmmount -> bonusAmount|
|19/11/2025|JC|Se agrega la propiedad salesOrderNumber (Número de pedido en el ZAD) al response|
|28/01/2026|JC|Se quita del JSON `salesOrder` el objeto `CFDIUsage` y se agrega el objeto `cfdi`|

URL: `/vehicles/salesOrders`

<details>
<summary>Método POST</summary>
<br>

* Parámetros:
  - `dealerID`: ID de la agencia. [`.../dealers`](https://github.com/zadverse/API-ZAD/wiki/dealers)

* Requiere Autenticación: `Authorization: Bearer <token>`: [`.../login`](https://github.com/zadverse/API-ZAD/wiki/login)

* Request:
  - Se espera recibir body del objeto [`salesOrder`](https://github.com/zadverse/API-ZAD/wiki/Pedidos-de-veh%C3%ADculos#objeto-salesorder) para registrar el pedido.

* Datos requeridos:

  - `vehicle`: OBJETO Vehículo.
    - `vehicle.ID`: ID del vehículo en el DMS. En caso de no tenerlo enviar _`vehicle.inventoryNumber`_.
    - `vehicle.inventoryNumber`: Número de inventario del vehículo en el DMS. En caso de no tenerlo enviar _`vehicle.VIN`_ y solo en caso de no tener _`vehicle.ID`_.
    - `vehicle.VIN`: Número de serie o VIN del vehículo. Solo en caso de no tener _`vehicle.ID`_ y _`vehicle.inventoryNumber`_.
  - `vendor`: OBJETO Asesor de ventas que realiza el pedido.
    - `vendor.ID`: ID del asesor en el DMS. En caso de no tenerlo enviar _`vendor.number`_.
    - `vendor.number`: Número del asesor en el DMS. En caso de no tenerlo y no tener `vendor.ID` enviar lo siguiente: _`vendor.firstName`_, _`vendor.paternalLastName`_ y _`vendor.maternalLastName`_.
    - `vendor.firstName`: Nombre(s) del asesor, solo en caso de no tener _`vendor.ID`_ y _`vendor.number`_.
    - `vendor.paternalLastName`: Apellido Paterno del asesor, solo en caso de no tener _`vendor.ID`_ y _`vendor.number`_.
    - `vendor.maternalLastName`: Apellido Materno del asesor, solo en caso de no tener _`vendor.ID`_ y _`vendor.number`_.
  - `customerID`: ID del cliente en el DMS.
  - `salesType`: OBJETO Tipo de venta.
    - `salesType.ID`: ID del Tipo de venta en el DMS. En caso de no tenerlo enviar _`salesType.description`_.
    - `salesType.description`: Descripción del Tipo de venta en el DMS. Enviar solo en caso de no contar con _`salesType.ID`_.
  - `totalAmount`: Importe total de venta del vehículo.
  - `financialAttempt`: Si el asesor intentó vender primero por financiera.
  - `financialAmount`: Importe Financiado.
  - `taxPercentage`: Porcentaje de IVA. En caso de no enviar se tomará el predeterminado del DMS.
  - `depositAmount`: Importe del Enganche.
  - `participationAmount`: Importe de Participación.
  - `bonusAmount`: Importe de Bonificación.
  - `usedVehicle`: OBJETO Vehículo Usado a cuenta.
    - `usedVehicle.ID`: ID del vehículo usado en el DMS. En caso de no tenerlo mandarlo null y enviar la propiedad _`usedVehicle.inventoryNumber`_.
    - `usedVehicle.inventoryNumber`: Número de inventario del vehículo usado en el DMS. Solo en caso de no tener _`usedVehicle.ID`_.
    - `usedVehicle.VIN`: Número de serie o VIN del vehículo usado en el DMS. Solo en caso de no tener _`usedVehicle.ID`_ y _`usedVehicle.inventoryNumber`_.
    - `usedVehicle.amount`: Importe del valor del vehículo usado.
  - `upsellConcepts`: COLECCION DE OBJETOS Otros Conceptos adicionales de venta.
    - `upsellConcepts.ID`: ID del concepto. En caso de no tenerlo mandar _null_ y enviar la propiedad _`upsellConcepts.description`_.
    - `upsellConcepts.description`: Descripción del concepto. Enviar solo en caso de no tener _`upsellConcepts.ID`_.
    - `upsellConcepts.amount`: Importe del concepto.
    - `upsellConcepts.reference`: Referencia del concepto (en caso de aplicar).
    - `upsellConcepts.expirationDate`: Fecha de vencimiento del concepto (en caso de aplicar).
  - `promissoryNotes`: COLECCION DE OBJETOS Documentos o Pagarés.
    - `promissoryNotes.reference`: Número o referencia del pagaré.
    - `promissoryNotes.expirationDate`: Fecha de vencimiento del pagaré.
    - `promissoryNotes.amount`: Importe del pagaré.
  - `cfdi`: OBJETO con información para el CFDI.
    - `cfdi.usageCode`: Código del Uso del CFDI.
    - `cfdi.prodSerCode`: CLave de producto y/o servicio del SAT para el concepto del CFDI.
    - `cfdi.unitCode`: Clave de Unidad de medida del SAT para el concepto del CFDI.
    - `cfdi.paymentMethod`: Clave de la Forma de pago del CFDI.
  - `additional`: OBJETO Datos adicionales.
    - `additional.salesOrderID`: ID del pedido del proveedor externo para actualizarlo posteriormente.

Response:
```json
{
  "success": true / false,
  "salesOrderID": 1234 / null,
  "salesOrderNumber": "2470" / null,
  "message": "Pedido registrado exitosamente / Falta: (dato faltante o inexistente)"
}
```

</details>

<details>
<summary>Método PUT</summary>
<br>

Este método es similar al Método POST.

* Datos requeridos:
  - Los mismos _Datos requeridos_ del Método POST.
  - `ID`: ID del pedido en el DMS (Esta propiedad se obtiene en el response del Metodo POST).

</details>

### Objeto salesOrder
```json
{
  "ID": null,
  "number": "011228",
  "date": "2025-08-18",
  "vehicle": {
    "ID": 58956,
    "inventoryNumber": 58956,
    "VIN": "LK6SMAE38TB073706"
  },
  "vendor": {
    "ID": 1,
    "number": 205,
    "firstName": "GABRIEL",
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
  "participationAmount": 0,
  "bonusAmount": 0,
  "usedVehicle": {
    "ID": 58951,
    "inventoryNumber": 58951,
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
  "cfdi": {
    "usageCode": "G03",
    "description": "Gastos en general"
  },
  "cfdi": {
    "usageCode": "S01",
    "prodSerCode": "25101500",
    "unitCode": "XVN",
    "paymentMethod": "99"
  },  
  "additional": {
    "salesOrderID": "6978ed916952b55f9ded61ce"
  }
}

```
