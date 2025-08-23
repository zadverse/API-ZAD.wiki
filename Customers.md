## Servicio para registrar nuevos clientes en el DMS "ZAD Automotriz v2.X"

URL: http://apps.grupo-premier.com.mx:1100/api/zad/customers/customer

## Método GET

* Parametros:
  - `dealerID`: Numero entero correspondiente de la agencia
  - `namesOrCompanyName`: Nombre(s) de la persona o Razón Social de la empresa (no debe llevar regimen capital: SA, SA de CV, etc.)
  - `paternalLastName`: Apellido Paterno de la persona
  - `maternalLastName`: Apellido Materno de la persona

## Método POST

* Parametros:
  - `dealerID`: ID correspondiente a la agencia donde se desea registrar el cliente.
    - Este ID está disponible en el servicio `.../api/zad/dealers`

* Datos requeridos:
  - `personType`: 1=Persona Física, 2=Persona Física sin actividad empresarial, 3=Persona Moral

  - EN CASO DE PERSONA FISICA:
    - `person.names`: Nombre(s)
    - `person.paternalLastName`: Apellido paterno
    - `person.maternalLastName`: Apellido materno
    - `person.CURP`: Clave Única de Registro de Población
    - `person.birthDate`: Fecha de nacimiento (AAAA-MM-DD)

  - EN CASO DE PERSONA MORAL (Empresa):
    - `company.name`: Razón Social de la empresa

  - `taxRegime.ID`: ID del Régimen fiscal, en caso de no tenerlo disponible enviar `taxRegime.description`, 
  - `taxRegime.description`: Descripción del régimen fiscal
  - `RFC`: Registro Federal de Contribuyentes
  - `email`: Correo electrónico
  - `addressStreet`: Calle del domicilio
  - `addressExtNumber`: Número Exterior del domicilio
  - `addressIntNumber`: Número Interior del domicilio
  - `postCode`: Código postal
  - `colony.ID`: ID de la colonia, en caso de no contar con este dato, enviar `colony.name`
  - `colony.name`: Nombre de la colonia
  - `municipality`: Nombre del Municipio
  - `city.ID`: ID de la ciudad de residencia en el DMS, en caso de no contar con este dato enviar city.name, city.stateName y city.countryName
  - `city.name`: Nombre de la ciudad
  - `city.stateName`: Nombre del estado
  - `city.countryName`: Nombre del país
  - `phones`: Colección de los télefonos del cliente
    - `phones.type`: Dato fijo: celular,casa,oficina
    - `phones.number`: Número de telefono (9999999999)
  - `vendorVehicles.ID`: ID del asesor en el DMS, en caso de no contar con este dato enviar `vendorVehicles.number`
  - `vendorVehicles.number`: Número de asesor en el DMS, en caso de no contar con este dato ni con `vendorVehicles.ID` enviar `vendorVehicles.names`, `vendorVehicles.paternalLastName` y `vendorVehicles.maternalLastName`.
  - `vendorVehicles.names`: Nombre(s) del asesor
  - `vendorVehicles.paternalLastName`: Apellido Paterno del asesor
  - `vendorVehicles.maternalLastName`: Apellido Materno del asesor

  "priceType": {
    "ID": 1,
    "description": "PUBLICO EN GENERAL"
  },
  "businessLine": {
    "ID": 0,
    "description": ""
  },
  "commercialLine": {
    "ID": "5540014",
    "description": ""
  },
  "nationalityCountryID": "MX",
  "nationalityCountryName": "",
  "observations": "BUEN CLIENTE",



* Request:
```json
{
  "ID": null,
  "number": null,
  "personType": 2,
  "person": {
    "names": "JUAN CARLOS",
    "paternalLastName": "ZAMUDIO",
    "maternalLastName": "CORONEL",
    "gender": "MASCULINO",
    "title": "MR.",
    "CURP": "ZACJ791104HSLMRN05",
    "birthDate": "1979-11-04",
    "birthCountryID": "MX",
    "birthCountryName": "",
    "foreignResidentOrVisitor": 1,
    "identification": {
      "ID": 4,
      "name": "Credencial para votar",
      "number": "1234567890",
      "other": "",
      "authority": "Instituto Nacional Electoral"
    },
    "officialDocs": {
      "ID": false,
      "CURP": false,
      "addreess": false,
      "RFC": false
    },
    "references": {
      "comm1FullName": null,
      "comm1FullAddress": null,
      "comm1Phone": null,
      "comm2FullName": null,
      "comm2FullAddress": null,
      "comm2Phone": null,
      "pers1FullName": null,
      "pers1FullAddress": null,
      "pers1Phone": null,
      "pers2FullName": null,
      "pers2FullAddress": null,
      "pers2Phone": null
    }
  },
  "company": {
    "name": null,
    "nationalityID": null,
    "nationalityName": null,
    "typeID": null,
    "typeDescription": null,
    "capitalRegimeID": null,
    "capitalRegimeDescription": null,
    "establishmentDate": null,
    "publicPropRegDate": null,
    "foreignEstablishmentDate": null,
    "officialDocs": {
      "incorpAct": false,
      "taxPayerID": false,
      "addreess": false,
      "RFC": false
    },
    "contact": {
      "ID": null,
      "number": "011228",
      "personType": 1,
      "names": "JUAN CARLOS",
      "paternalLastName": "ZAMUDIO",
      "maternalLastName": "CORONEL",
      "gender": "MASCULINO",
      "title": "MR.",
      "birthDate": "1979-11-04",
      "CURP": "ZACJ791104HSLMRN05",
      "taxRegime": {
        "ID": "626",
        "description": "REGIMEN SIMPLIFICADO DE CONFIANZA"
      },
      "RFC": "ZACJ791104GE5",
      "email": "jczc22@hotmail.com",
      "addressStreet": "FRANCISCO VILLA",
      "addressExtNumber": "1222",
      "addressIntNumber": "",
      "postCode": "81271",
      "colony": {
        "ID": 1,
        "name": "12 DE OCTUBRE"
      },
      "municipality": "AHOME",
      "city": {
        "ID": 38,
        "name": "Los Mochis",
        "stateName": "Sinaloa",
        "countryName": "México"
      },
      "phones": [
        {
          "type": "celular",
          "number": "6681110162"
        },
        {
          "type": "casa",
          "number": "6688"
        },
        {
          "type": "oficina",
          "number": "6688123317"
        }
      ]
    },
    "legalRepresentative": {
      "names": null,
      "paternalLastName": null,
      "maternalLastName": null,
      "addressStreet": null,
      "addressExtNumber": null,
      "addressIntNumber": null,
      "city": {
        "ID": 38,
        "name": "Los Mochis",
        "stateName": "Sinaloa",
        "countryName": "México"
      },
      "colonyName": null,
      "municipality": null,
      "postCode": null,
      "RFC": null,
      "CURP": null,
      "powerDate": null,
      "birthDate": null,
      "identification": {
        "ID": 4,
        "name": "Credencial para votar",
        "number": "1234567890",
        "other": "",
        "authority": "Instituto Nacional Electoral"
      },
      "officialDocs": {
        "ID": true,
        "CURP": false,
        "addreess": false,
        "RFC": true,
        "power": false
      }
    },
    "notary": {
      "number": null,
      "fullName": null,
      "registryNumber": null,
      "registryDate": null,
      "deedNumber": null,
      "deedDate": null,
      "cityName": null,
      "stateName": null,
      "representative": {
        "number": null,
        "fullName": null,
        "stateName": null,
        "testimonyNumber": null
      }
    },
    "publicServant": {
      "names": null,
      "paternalLastName": null,
      "maternalLastName": null,
      "RFC": null,
      "CURP": null,
      "birthDate": null,
      "identification": {
        "ID": 4,
        "name": "Credencial para votar",
        "number": "1234567890",
        "other": "",
        "authority": "Instituto Nacional Electoral"
      }
    }
  },
  "taxRegime": {
    "ID": "626",
    "description": "REGIMEN SIMPLIFICADO DE CONFIANZA"
  },
  "RFC": "ZACJ791104GE5",
  "email": "jczc22@hotmail.com",
  "addressStreet": "FRANCISCO VILLA",
  "addressExtNumber": "1222",
  "addressIntNumber": "",
  "postCode": "81271",
  "colony": {
    "ID": 1,
    "name": "12 DE OCTUBRE"
  },
  "municipality": "AHOME",
  "city": {
    "ID": 38,
    "name": "Los Mochis",
    "stateName": "Sinaloa",
    "countryName": "México"
  },
  "phones": [
    {
      "type": "celular",
      "number": "6681110162"
    },
    {
      "type": "casa",
      "number": "6688"
    },
    {
      "type": "oficina",
      "number": "6688123317"
    }
  ],
  "classification": {
    "ID": 1,
    "description": "PUBLICO EN GENERAL"
  },
  "vendorVehicles": {
    "ID": 1,
    "number": "1",
    "names": "GABRIEL",
    "paternalLastName": "CAMARGO",
    "maternalLastName": "CRUZ"
  },
  "priceType": {
    "ID": 1,
    "description": "PUBLICO EN GENERAL"
  },
  "businessLine": {
    "ID": 0,
    "description": ""
  },
  "commercialLine": {
    "ID": "5540014",
    "description": ""
  },
  "nationalityCountryID": "MX",
  "nationalityCountryName": "",
  "observations": "BUEN CLIENTE",
  "beneficialOwner": {
    "personType": 0,
    "namesOrCompanyName": "",
    "paternalLastName": "",
    "maternalLastName": "",
    "RFC": "",
    "CURP": "",
    "birthDate": "1979-11-04",
    "birthCountryID": "MX",
    "birthCountryName": "",
    "nationalityCountryID": "MX",
    "nationalityCountryName": "",
    "addressStreet": "",
    "addressIntNumber": "",
    "colonyName": "",
    "municipality": "",
    "cityName": "",
    "stateName": "",
    "countryName": "",
    "postCode": "",
    "phone1": "",
    "phone2": "",
    "email": "",
    "commercialLine": {
      "ID": "5540014",
      "description": ""
    },
    "identification": {
      "ID": 4,
      "name": "Credencial para votar",
      "number": "1234567890",
      "other": "",
      "authority": "Instituto Nacional Electoral"
    },
    "officialDocs": {
      "ID": null,
      "CURP": null,
      "addreess": null,
      "RFC": null
    },
    "company": {
      "type": null,
      "establishmentDate": null,
      "publicPropRegDate": null,
      "officialDocs": {
        "incorpAct": false,
        "taxPayerID": false,
        "addreess": false,
        "RFC": false
      },
      "legalRepresentative": {
        "names": null,
        "paternalLastName": null,
        "maternalLastName": null,
        "addressStreet": null,
        "addressExtNumber": null,
        "addressIntNumber": null,
        "city": {
          "ID": 38,
          "name": "Los Mochis",
          "stateName": "Sinaloa",
          "countryName": "México"
        },
        "colonyName": null,
        "municipality": null,
        "postCode": null,
        "RFC": null,
        "CURP": null,
        "powerDate": null,
        "birthDate": null,
        "phone1": null,
        "phone2": null,
        "identification": {
          "ID": 4,
          "name": "Credencial para votar",
          "number": "1234567890",
          "other": "",
          "authority": "Instituto Nacional Electoral"
        },
        "officialDocs": {
          "ID": false,
          "CURP": false,
          "addreess": false,
          "RFC": false,
          "power": false
        }
      },
      "notary": {
        "number": null,
        "fullName": null,
        "registryNumber": null,
        "registryDate": null,
        "deedNumber": null,
        "deedDate": null,
        "cityName": null,
        "stateName": null,
        "representative": {
          "number": null,
          "fullName": null,
          "stateName": null,
          "testimonyNumber": null
        }
      }
    },
    "references": {
      "comm1FullName": "",
      "comm1FullAddress": "",
      "comm1Phone": "",
      "comm2FullName": "",
      "comm2FullAddress": "",
      "comm2Phone": "",
      "pers1FullName": "",
      "pers1FullAddress": "",
      "pers1Phone": "",
      "pers2FullName": "",
      "pers2FullAddress": "",
      "pers2Phone": ""
    }
  }
}

```