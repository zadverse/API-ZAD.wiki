### Servicio para apartar/Desapartar vehículos.

URL: `http://apps.grupo-premier.com.mx:1100/api/zad/vehicles/reserves`

## Método: `POST`

* Parámetros:
  - `dealerID`: ID de la agencia de donde desea apartar el vehículo

* Requiere autenticación `.../api/zad/login`

Request
```json
{
  "dealerID": 2040,
  "VIN": "3GCPD9EKXPG338092",
  "vendorID": 7,
  "reserve": true
}

```