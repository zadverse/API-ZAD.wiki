## Servicio para apartar/desapartar vehículos

URL: `http://apps.grupo-premier.com.mx:1100/api/zad/vehicles/reserves`

### Método: POST

* Requiere Autenticación: `Authorization: Bearer <token>`: [`.../login`](https://github.com/JCZamudio22/API-ZAD/wiki/login)

* Datos requeridos:
  - `dealerID`: ID de la agencia. [`.../dealers`](https://github.com/zadverse/API-ZAD/wiki/dealers)
  - `vehicleID`: ID del vehículo en el DMS. En caso de no tenerlo enviar `VIN`.
  - `VIN`: Número de serie o VIN del vehículo a 17 caracteres, solo enviar en caso de no tener `vehicleID`.
  - `vendorID`: ID del Asesor en el DMS. En caso de no tenerlo enviar `vendorNumber`.
  - `vendorNumber`: ID del Asesor en el DMS. Enviar solo en caso de no tener `vendorID` .
  - `reserve`: true = Apartar, false = Desapartar.

Request:
```json
{
  "dealerID": 2040,
  "vehicleID": 20,
  "VIN": "3GCPD9EKXPG338092",
  "vendorID": 7,
  "vendorNumber": 1,
  "reserve": true
}
```

Response con éxito:
```json
{
  "success": true,
  "message": "Vehículo Apartado/Desapartado exitosamente"
}
```

Response sin éxito:
```json
{
  "success": false,
  "message": "El Vehículo ya fue apartado"
}
```
