## Servicio para obtener la lista de agencias o dealers disponibles.

URL: `http://apps.grupo-premier.com.mx:1100/api/zad/dealers`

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
    "dealerName": "KIA",
    "active": true,
    "appointmentDaysMin": null,
    "appointmentDaysMax": null
  }
]
```