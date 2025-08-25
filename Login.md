Servicio para autenticar al proveedor que se conecta a la API y deberá regresar un Bearer Token tal y como se hace en el otro servicio Authenticate ya existente ([http://201.116.249.45:1086/api/login/authenticate](http://201.116.249.45:1086/api/login/authenticate)):

Método: `POST`

URL: `.../login`

Estructura requerida
```json
{
  "username": "zad",
  "password": "ejRtdWQxMFA0c3M="
}
```

La propiedad _password_ debe venir codificada en Base64, en este caso es: z4mud10P4ss

Se deberá buscar estos datos en la tabla **Users** de la BD **DigitalWorkshop**, en caso de no existir la información regresar el mismo resultado que el servicio ya existente de Authenticate ([http://201.116.249.45:1086/api/login/authenticate](http://201.116.249.45:1086/api/login/authenticate))

![image](uploads/7919654c76367a9867ca7c27149e6379/image.png)

**Credenciales correctas:**

```json
{
  "username": "zad",
  "password": "ejRtdWQxMFA0c3M="
}
```

Respuesta:

```json
-- en caso de exito
{
  "success": true,
  "message": "",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1bmlxdWVfbmFtZSI6ImthbHlwdGlvX3VzZXIiLCJyb2xlIjoicHJvdmlkZXIiLCJuYmYiOjE2NjI0ODkyMzEsImV4cCI6MTY2MjQ5MTAzMSwiaWF0IjoxNjYyNDg5MjMxLCJpc3MiOiJodHRwOi8vbG9jYWxob3N0OjQ5MjIwIiwiYXVkIjoiaHR0cDovL2xvY2FsaG9zdDo0OTIyMCJ9.CnfrVHW092hPDU0JjtL3MTNItMmq3tFsE9mJzMFFQ_s"
}

-- en caso de no exito
{
  "success": false,
  "message": "Acceso denegado.",
  "token": ""
}
```