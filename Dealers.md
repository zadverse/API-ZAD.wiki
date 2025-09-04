## Servicio para obtener la lista de agencias o dealers disponibles.

URL: `/dealers`

## Método: GET

* Requiere Autenticación: `Authorization: Bearer <token>`: [`.../login`](https://github.com/JCZamudio22/API-ZAD/wiki/login)

Response
```json
[
  {
    "dealerID": 1,
    "dealerName": "CHEVROLET",
    "active": true,
    "appointmentDaysMin": null,
    "appointmentDaysMax": null
  },
  {
    "dealerID": 2,
    "dealerName": "BYD",
    "active": true,
    "appointmentDaysMin": null,
    "appointmentDaysMax": null
  }
]
```