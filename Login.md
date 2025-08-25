Servicio de autenticación de la API Rest de ZAD. Este regresa un token de acceso para los demas servicios de la API

URL: `http://apps.grupo-premier.com.mx:1100/api/zad/dealers`

Método: `POST`

* La propiedad _password_ debe estar codificada en Base64.

Request:
```json
{
  "username": "zad",
  "password": "ejRtdWQxMFA0c3M="
}
```

Response exitoso:
```json
-- en caso de exito
{
  "success": true,
  "message": "",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1bmlxdWVfbmFtZSI6ImthbHlwdGlvX3VzZXIiLCJyb2xlIjoicHJvdmlkZXIiLCJuYmYiOjE2NjI0ODkyMzEsImV4cCI6MTY2MjQ5MTAzMSwiaWF0IjoxNjYyNDg5MjMxLCJpc3MiOiJodHRwOi8vbG9jYWxob3N0OjQ5MjIwIiwiYXVkIjoiaHR0cDovL2xvY2FsaG9zdDo0OTIyMCJ9.CnfrVHW092hPDU0JjtL3MTNItMmq3tFsE9mJzMFFQ_s"
}
```

Response con errores:
Response exitoso:
```json
{
  "success": false,
  "message": "Acceso denegado.",
  "token": ""
}
```
