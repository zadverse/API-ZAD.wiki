## Servicio para administrar los Clientes

### REVISIONES
|Fecha|Usuario|Revisión|
|-----|-------|--------|
|03/10/2025|JC|Se quita el parámetro `dealerID` y se agrega al body, objeto `customer`|
|04/10/2025|JC|Las propiedades especificas de `officialDocs` (tales como ID, RFC, CURP, etc...) se cambian todas a `officialDoc1, 2, 3` y etc... en todos los objetos, estos debido a cambios de ley en México, además el objeto `officialDocs` de los objetos `person`, `company` y `beneficialOwner` se pasan a un nivel anterior para reutilizarlos en ambos casos|
|08/10/2025|JC|Se agregan request de ejemplo del Metodo POST|
|09/10/2025|JC|PUT: Se agregan company.legalRepresentative.birthCountryID y company.legalRepresentative.birthCountryName para el pais de nacimiento del representante legal de una empresa|
|08/10/2025|JC|PUT: Se mueve @beneficialOwner_foreignResidentOrVisitor a @person_foreignResidentOrVisitor|
|14/10/2025|JC|POST: Se agrega al response la propiedad `customerNumber` para informar el número de cliente asignado en la BD del DMS, este solo es informativo y para todos los efectos de identificación en ZAD se seguirá usando `customerID`|
|16/10/2025|JC|PUT: Es necesario especificar la nacionalidad del cliente siempre y no solo en caso de empresa: `nationalityID` y `nationalityName`|

URL: `/customers/customers`

* Requiere Autenticación: `Authorization: Bearer <token>`: [`.../login`](https://github.com/zadverse/API-ZAD/wiki/login)

<details>
<summary>Método GET</summary>
<br>

* Parámetros:
  - `dealerID`: ID de la agencia. [`.../dealers`](https://github.com/zadverse/API-ZAD/wiki/dealers)
  - `firstNameOrCompanyName`: Nombre(s) del cliente o Razón Social de la empresa (no debe llevar Régimen Capital: SA, SA de CV, etc.)
  - `paternalLastName`: Apellido Paterno del cliente, no es requerido en caso de Empresa o Persona Moral
  - `maternalLastName`: Apellido Materno del cliente, no es requerido en caso de Empresa o Persona Moral

Response:

En caso de encontrar coincidencias el método regresa una colección `data` del objeto [customer](https://github.com/zadverse/API-ZAD/wiki/Customers#objeto-customer)
```json
{
  "success": true/false,
  "message": "Consulta exitosa / No existen coincidencias",
  "data": []
}
```

</details>

<details>
<summary>Método POST</summary>
<br>

* Request:
  - Enviar en el body el objeto [customer](https://github.com/zadverse/API-ZAD/wiki/Customers#objeto-customer), con los datos requeridos.

* Datos requeridos:

  - `dealerID`: ID de la agencia. [`.../dealers`](https://github.com/zadverse/API-ZAD/wiki/dealers)
  - `personType`: 1=Persona Física, 2=Persona Física con actividad empresarial, 3=Persona Moral

  EN CASO DE PERSONA FISICA:

  - `person`: OBJETO Cliente Persona Física
    - `person.firstName`: Nombre(s)
    - `person.paternalLastName`: Apellido paterno
    - `person.maternalLastName`: Apellido materno
    - `person.gender` (Opcional): Género, ej. "1" = Femenino, "2" = Masculino
    - `person.title` (Opcional): Título, ej. "Sr."
    - `person.CURP`: Clave Única de Registro de Población
    - `person.birthDate`: Fecha de nacimiento (Formato: AAAA-MM-DD)

  EN CASO DE PERSONA MORAL (Empresa):

  - `company`: OBJETO Cliente Persona Moral
    - `company.name`: Razón Social
    - `company.capitalRegimeID`: ID del Régimen capital en el DMS, en caso de no tenerlo enviar _`company.capitalRegimeDescription`_
    - `company.capitalRegimeDescription`: Descripción del Régimen capital, ej. "SA DE CV"
    - `company.contact`: OBJETO del contacto de la empresa
      - `company.contact.personType`: 1=Persona Física, 2=Persona Física con actividad empresarial
      - `company.contact.firstName`: Nombre(s) del contacto
      - `company.contact.paternalLastName`: Apellido Paterno del contacto
      - `company.contact.maternalLastName`: Apellido Materno del contacto
      - `company.contact.gender` (Opcional): Género del contacto, ej. "1" = Femenino, "2" = Masculino
      - `company.contact.title` (Opcional): Título del contacto, ej. "Sr."
      - `company.contact.birthDate`: Fecha de nacimiento del contacto. Formato: AAAA-MM-DD
      - `company.contact.CURP`: CURP del contacto
      - `company.contact.taxRegime`: OBJETO del Régimen Fiscal del contacto
        - `company.contact.taxRegime.ID`: ID del Régimen Fiscal del contacto. En caso de no tenerlo enviar _`company.contact.taxRegime.description`_, 
        - `company.contact.taxRegime.description`: Descripción del régimen fiscal del contacto. Solo en caso de no tener _`company.contact.taxRegime.ID`_
      - `company.contact.RFC`: RFC del contacto
      - `company.contact.email`: Correo electrónico del contacto
      - `company.contact.addressStreet`: Calle del domicilio del contacto
      - `company.contact.addressExtNumber`: Número Exterior del domicilio del contacto
      - `company.contact.addressIntNumber`: Número Interior del domicilio del contacto
      - `company.contact.postCode`: Código postal del contacto
      - `company.contact.colony`: OBJETO Colonia
        - `company.contact.colony.ID`: ID de la colonia del contacto en el DMS. En caso de no tenerlo enviar _`company.contact.colony.name`_
        - `company.contact.colony.name`: Nombre de la colonia del contacto
      - `company.contact.municipality`: Nombre del Municipio del contacto
      - `company.contact.city`: OBJETO Ciudad del contacto
        - `company.contact.city.ID`: ID de la ciudad del contacto en el DMS. En caso de no tenerlo enviar los siguientes 3 datos: _`company.contact.city.name`_, _`company.contact.city.stateName`_ y _`company.contact.city.countryName`_
        - `company.contact.city.name`: Nombre de la ciudad del contacto. Enviar en caso de no tener _`company.contact.city.ID`_
        - `company.contact.city.stateName`: Nombre del estado del contacto. Enviar en caso de no tener _`company.contact.city.ID`_
        - `company.contact.city.countryName`: Nombre del país del contacto. Enviar en caso de no tener _`company.contact.city.ID`_
      - `company.contact.phones`: Colección de los télefonos del contacto, enviar un objeto por cada teléfono del cliente
        - `company.contact.phones.type`: Solo se aceptan "celular", "casa" u "oficina"
        - `company.contact.phones.number`: Número de telefono a 10 dígitos (9999999999)
  - `taxRegime`: OBJETO del Régimen fiscal del cliente
    - `taxRegime.ID`: ID del Régimen fiscal del cliente. En caso de no tenerlo enviar _`taxRegime.description`_, 
    - `taxRegime.description`: Descripción del régimen fiscal del cliente. Enviar en caso de no tener disponible _`taxRegime.ID`_
  - `RFC`: RFC del cliente
  - `email`: Correo electrónico del cliente
  - `addressStreet`: Calle del domicilio del cliente
  - `addressExtNumber`: Número Exterior del domicilio del cliente
  - `addressIntNumber`: Número Interior del domicilio del cliente
  - `postCode`: Código postal del cliente
  - `colony`: OBJETO de la colonia
    - `colony.ID`: ID de la colonia del cliente. En caso de no tenerlo enviar _`colony.name`_
    - `colony.name`: Nombre de la colonia del cliente (Solo en caso de no contar con _`colony.ID`_).
  - `municipality`: Nombre del Municipio del cliente
  - `city`: OBJETO de la ciudad del cliente
    - `city.ID`: ID de la ciudad del cliente en el DMS. En caso de no tenerlo enviar estos 3 datos: _`city.name`_, _`city.stateName`_ y _`city.countryName`_
    - `city.name`: Nombre de la ciudad del cliente. Enviar en caso de no tener _`city.ID`_
    - `city.stateName`: Nombre del estado del cliente. Enviar en caso de no tener _`city.ID`_
    - `city.countryName`: Nombre del país del cliente. Enviar en caso de no tener _`city.ID`_
  - `phones`: COLECCION de los télefonos del cliente, enviar un objeto por cada teléfono del cliente
    - `phones.type`: Solo se aceptan "celular", "casa" y "oficina"
    - `phones.number`: Número de telefono a 10 dígitos (9999999999)
  - `vendorVehicles`: OBJETO del Asesor
    - `vendorVehicles.ID`: ID del asesor en el DMS. En caso de no tenerlo enviar _`vendorVehicles.number`_
    - `vendorVehicles.number`: Número de asesor en el DMS, en caso de no tenerlo ni _`vendorVehicles.ID`_ enviar estos 3 datos _`vendorVehicles.firstName`_, _`vendorVehicles.paternalLastName`_ y _`vendorVehicles.maternalLastName`_.
    - `vendorVehicles.firstName`: Nombre(s) del asesor. Enviar en caso de no tener _`vendorVehicles.ID`_ o _`vendorVehicles.number`_
    - `vendorVehicles.paternalLastName`: Apellido Paterno del asesor (Obligatorio al menos un apellido). Enviar en caso de no tener _`vendorVehicles.ID`_ o _`vendorVehicles.number`_
    - `vendorVehicles.maternalLastName`: Apellido Materno del asesor (Obligatorio al menos un apellido). Enviar en caso de no tener _`vendorVehicles.ID`_ o _`vendorVehicles.number`_

Request Persona Física
```json
{
  "dealerID": 2040,
  "personType": 1,
  "person": {
    "firstName": "NOMBRE3",
    "paternalLastName": "PATERNO",
    "maternalLastName": "MATERNO",
    "gender": null,
    "title": null,
    "CURP": "XAXX010101HSLMRN05",
    "birthDate": "1980-01-01"
  },
  "taxRegime": {
    "ID": null,
    "description": null
  },
  "RFC": "XAXX010101000",
  "email": "correo@dominio.com",
  "addressStreet": "CALLE",
  "addressExtNumber": "EXT",
  "addressIntNumber": "INT",
  "postCode": "80000",
  "colony": {
    "ID": null,
    "name": "COLONIA"
  },
  "municipality": "MUNICIPIO",
  "city": {
    "ID": null,
    "name": "LOS MOCHIS",
    "stateName": "SINALOA",
    "countryName": "MEXICO"
  },
  "phones": [
    {
      "type": "casa",
      "number": "6688010203"
    },
    {
      "type": "celular",
      "number": "6681010203"
    }
  ],
  "vendorVehicles": {
    "ID": null,
    "number": 1,
    "firstName": null,
    "paternalLastName": null,
    "maternalLastName": null
  }
}
```
Request Persona Moral
```json
{
  "dealerID": 2040,
  "personType": 3,
  "company": {
    "name": "EMPRESA PRUEBA",
    "capitalRegimeID": null,
    "capitalRegimeDescription": "SA DE CV",
    "contact": {
      "personType": 1,
      "firstName": "CONTACTO NOMBRE1",
      "paternalLastName": "PATERNO",
      "maternalLastName": "MATERNO",
      "gender": null,
      "title": null,
      "CURP": "XAXX010101HSLMRN07",
	    "birthDate": "1980-01-01",
      "taxRegime": {
        "ID": null,
        "description": null
      },
      "RFC": "XAXX010101000",
      "email": "correo@dominio.com",
      "addressStreet": "CALLE",
      "addressExtNumber": "EXT",
      "addressIntNumber": "INT",
      "postCode": "81200",
      "colony": {
        "ID": null,
        "name": "CENTRO"
      },
      "municipality": "MUNICIPIO",
      "city": {
        "ID": null,
        "name": "LOS MOCHIS",
        "stateName": "SINALOA",
        "countryName": "MEXICO"
      },
      "phones": [
        {
          "type": "celular",
          "number": "6681010101"
        },
        {
          "type": "oficina",
          "number": "6688123317"
        }
      ]
    }
  },
  "taxRegime": {
    "ID": 626,
    "description": null
  },
  "RFC": "XXX010101000",
  "email": "correo@dominio.com",
  "addressStreet": "CALLE",
  "addressExtNumber": "EXT",
  "addressIntNumber": "INT",
  "postCode": "80000",
  "colony": {
    "ID": null,
    "name": "CENTRO"
  },
  "municipality": "MUNICIPIO",
  "city": {
    "ID": null,
    "name": "LOS MOCHIS",
    "stateName": "SINALOA",
    "countryName": "MEXICO"
  },
  "phones": [
    {
      "type": "oficina",
      "number": "6688123317"
    }
  ],
  "vendorVehicles": {
    "ID": null,
    "number": 1,
    "firstName": null,
    "paternalLastName": null,
    "maternalLastName": null
  }
}
```

Response:
```json
{
  "success": true/false,
  "customerID": 123/null,
  "customerNumber": 22/null,
  "message": "Cliente registrado exitosamente / Falta algún dato requerido"
}
```

</details>

<details>
<summary>Método PUT</summary>
<br>

* URL: `/customers/customers/:customerID`
  - donde customerID es la propiedad obtenida en el POST de este mismo servicio.

* Request:
  - Enviar en el body el objeto [customer](https://github.com/zadverse/API-ZAD/wiki/Customers#objeto-customer), con los datos requeridos.

* Consideraciones:
  - La mayoría de los datos a actualizar están condicionados por los tipos de persona, favor de verificarlo en la documentación proporcionada.

* Datos requeridos:

  - `dealerID`: ID de la agencia. [`.../dealers`](https://github.com/zadverse/API-ZAD/wiki/dealers)
  - `nationalityID`: ID de la Nacionalidad, 1=Mexicana, 2=Extranjera. En caso de no tenerlo enviar _`nationalityName`_
  - `nationalityName`: Nombre de la Nacionalidad (Mexicana o Extranjera). Enviar en caso de no tener _`nationalityID`_
  - `nationalityCountryID`: Clave del pais de nacionalidad, ej. "MX". En caso de no tenerla enviar _`nationalityCountryName`_
  - `nationalityCountryName`: Nombre del pais de nacionalidad. Solo en caso de no tener _`nationalityCountryID`_
  - `commercialLine`: OBJETO de la Actividad Económica del cliente
    - `commercialLine.ID`: Clave de la Actividad Económica del cliente. En caso de no tenerlo enviar _`commercialLine.description`_
    - `commercialLine.description`: Descripción de la Actividad Económica del cliente. Solo en caso de no tener _`commercialLine.ID`_

  EN CASO DE PERSONA FISICA:

  - `colony`: OBJETO de la colonia
    - `colony.ID`: ID de la colonia del cliente. En caso de no tenerlo enviar _`colony.name`_
    - `colony.name`: Nombre de la colonia del cliente (Solo en caso de no contar con _`colony.ID`_).
  - `postCode`: Código postal
  - `addressExtNumber`: Número Exterior del domicilio
  - `foreignResidentOrVisitor`: Se trata de Extranjero 1=Residente Temporal/Permanente o 2=Visitante
  - `identification`: OBJETO Tipo de identificación
    - `identification.ID`: ID del tipo de identificación. En caso de no tenerlo enviar _`identification.name`_
    - `identification.name`: Nombre del tipo de identificación
    - `identification.number`: Número de identificación
    - `identification.other`: Otro tipo de identificación, en caso de no estar en la lista de _`identification.name`_
    - `identification.authority`: Autordad emisora del tipo de identificación
  - `person`: OBJETO Persona Física
    - `person.CURP`: CURP
    - `person.birthDate`: Fecha de nacimiento del cliente (Formato: AAAA-MM-DD)
    - `person.birthCountryID`: ID del pais de nacimiento del cliente, ej: "MX". El caso de no tenerlo enviar _`person.birthCountryName`_
    - `person.birthCountryName`: Nombre del pais de nacimiento. Solo en caso de no tener _`person.birthCountryID`_
    - `person.references`: OBJETO Referencias Comerciales y/o Personales
      - `person.references.comm1FullName`: Nombre completo Referencia Comercial #1
      - `person.references.comm1FullAddress`: Domicilio completo Referencia Comercial #1
      - `person.references.comm1Phone`: Teléfono a 10 digitos Referencia Comercial #1
      - `person.references.comm2FullName`: Nombre completo Referencia Comercial #2
      - `person.references.comm2FullAddress`: Domicilio completo Referencia Comercial #2
      - `person.references.comm2Phone`: Teléfono a 10 digitos Referencia Comercial #2
      - `person.references.pers1FullName`: Nombre completo Referencia Personal #1
      - `person.references.pers1FullAddress`: Domicilio completo Referencia Personal  #1
      - `person.references.pers1Phone`: Teléfono a 10 digitos Referencia Personal  #1
      - `person.references.pers2FullName`: Nombre completo Referencia Personal  #2
      - `person.references.pers2FullAddress`: Domicilio completo Referencia Personal  #2
      - `person.references.pers2Phone`: Teléfono a 10 digitos Referencia Personal  #2

  EN CASO DE PERSONA MORAL (Empresa):

  - `company`: OBJETO Persona Moral
    - `company.typeID`: ID del Tipo de empresa. En caso de no tenerlo enviar _`company.typeDescription`_
    - `company.typeDescription`: Descripción del Tipo de empresa, ej "Sociedad Mercantiles o Civiles". Solo en caso de no tener _`company.typeID`_
    - `company.subTypeID`: ID del Sub Tipo de empresa. En caso de no tenerlo enviar _`company.subTypeDescription`_
    - `company.subTypeDescription`: Descripción del Sub Tipo de empresa, en caso de ser Tipo de empresa del _Sistema Finaciero_ o del _Derecho Público_, ej. "Casas de Bolsa o Secretaría de Gobernación". Solo en caso de no tener _`company.subTypeID`_
    - `company.establishmentDate`: Fecha de constitución
    - `company.publicPropRegDate`: Fecha del Registro Público de la Propiedad
    - `company.foreignEstablishmentDate`: Fecha de establecimiento de la empresa extranjera
    - `company.legalRepresentative`: OBJETO Representante Legal de la empresa
      - `company.legalRepresentative.firstName`: Nombre(s) del Representante Legal
      - `company.legalRepresentative.paternalLastName`: Apellido Paterno del Representante Legal
      - `company.legalRepresentative.maternalLastName`: Apellido Materno del Representante Legal
      - `company.legalRepresentative.addressStreet`: Calle del domicilio del Representante Legal
      - `company.legalRepresentative.addressExtNumber` (Opcional): Número exterior del domicilio del Representante Legal
      - `company.legalRepresentative.addressIntNumber` (Opcional): Número interior del domicilio del Representante Legal
      - `company.legalRepresentative.city` (Opcional): OBJETO de la ciudad del Representante Legal
        - `company.legalRepresentative.city.ID` (Opcional): ID de la ciudad en el DMS del Representante Legal. En caso de no tenerlo enviar _`company.legalRepresentative.city.name`_, _`company.legalRepresentative.city.stateName`_ y _`company.legalRepresentative.city.countryName`_
        - `company.legalRepresentative.city.name` (Opcional): Nombre de la ciudad del Representante Legal (Solo en caso de no tener _`company.legalRepresentative.city.ID`_)
        - `company.legalRepresentative.city.stateName` (Opcional): Nombre del estado del Representante Legal (Solo en caso de no tener _`company.legalRepresentative.city.ID`_)
        - `company.legalRepresentative.city.countryName` (Opcional): Nombre del pais del Representante Legal (Solo en caso de no tener _`company.legalRepresentative.city.ID`_)
      - `company.legalRepresentative.colonyName` (Opcional): Nombre de la colonia del Representante Legal
      - `company.legalRepresentative.municipality` (Opcional): Municipio del Representante Legal
      - `company.legalRepresentative.postCode` (Opcional): Código postal del Representante Legal
      - `company.legalRepresentative.RFC` (Opcional): RFC del Representante Legal
      - `company.legalRepresentative.CURP` (Opcional): CURP del Representante Legal
      - `company.legalRepresentative.powerDate` (Opcional): Fecha Poder del Representante Legal
      - `company.legalRepresentative.birthDate`: Fecha de nacimiento del Representante Legal
      - `company.legalRepresentative.identification`: OBJETO Identificación del Representante Legal
        - `company.legalRepresentative.identification.ID`: ID del tipo de identificación
        - `company.legalRepresentative.identification.name`: Nombre del tipo de identificación
        - `company.legalRepresentative.identification.number`: Número de identificación
        - `company.legalRepresentative.identification.other`: Otra tipo de identificación, en caso de no estar en la lista de _`company.legalRepresentative.identification.name`_
        - `company.legalRepresentative.identification.authority`: Autoridad emisora del tipo de identificación del Representante Legal
        - `company.legalRepresentative.officialDocs`: OBJETO Documentos oficiales del Representante Legal (Acta constitutiva, Cédula de indentificación fiscal, Comprobante de domicilio, Constancia de inscripción en el RFC, etc...)
          - `company.legalRepresentative.officialDocs.officialDoc1`
          - `company.legalRepresentative.officialDocs.officialDoc2` 
          - `company.legalRepresentative.officialDocs.officialDoc3` 
          - `company.legalRepresentative.officialDocs.officialDoc4` 
    - `company.notary`: OBJETO Datos Notariales de la empresa
      - `company.notary.number`: Número del notario
      - `company.notary.fullName`: Nombre del notario
      - `company.notary.registryNumber`: Número de Registro del notario
      - `company.notary.registryDate`: Fecha del Registro del notario
      - `company.notary.deedNumber`: Número de Escritura del notario
      - `company.notary.deedDate`: Fecha de Escritura del notario
      - `company.notary.cityName`: Ciudad del notario
      - `company.notary.stateName`: Estado del notario
      - `company.notary.representative`: OBJETO Representante del notario
        - `company.notary.representative.number`: Número del representante del notario
        - `company.notary.representative.fullName`: Nombre completo del representante del notario
        - `company.notary.representative.stateName`: Estado del representante del notario
        - `company.notary.representative.testimonyNumber`: Testimonio Notarial del representante del notario
    - `company.publicServant`: OBJETO Funcionario o Servidor público del sistema financiero
      - `company.publicServant.firstName`: Nombre(s)
      - `company.publicServant.paternalLastName`: Apellido Paterno
      - `company.publicServant.maternalLastName`: Apellido Materno
      - `company.publicServant.RFC`: RFC
      - `company.publicServant.CURP` (Opcional): Clave Única de Registro de Población
      - `company.publicServant.birthDate`: Fecha de nacimiento
      - `company.publicServant.identification`: OBJETO Identificación del Funcionario o Servidor público del sistema financiero
        - `company.publicServant.identification.ID`: ID del tipo de identificación
        - `company.publicServant.identification.name`: Nombre del tipo de identificación
        - `company.publicServant.identification.number`: Número de identificación
        - `company.publicServant.identification.other`: Otra tipo de identificación
        - `company.publicServant.identification.authority`: Autoridad emisora del tipo de identificación
      - `company.publicServant.officialDocs`: OBJETO Documentos oficiales del Funcionario o Servidor público (Identificación oficial, CURP, Comprobante de domicilio, RFC, Carta poder, etc...)
        - `company.publicServant.officialDocs.officialDoc1`: 
        - `company.publicServant.officialDocs.officialDoc2`: 
        - `company.publicServant.officialDocs.officialDoc3`: 
        - `company.publicServant.officialDocs.officialDoc4`: 
        - `company.publicServant.officialDocs.officialDoc5`: 
  - `officialDocs`: OBJETO Documentos oficiales (Persona Física: ID, CURP,Comprobante de domicilio, RFC, etc... segun el orden capturado)
    - `officialDocs.officialDoc1`
    - `officialDocs.officialDoc2`
    - `officialDocs.officialDoc3`
    - `officialDocs.officialDoc4`
  - `references`: OBJETO para Referencias Comerciales y/o Personales
    - `references.comm1FullName`: Nombre completo Referencia Comercial #1
    - `references.comm1FullAddress`: Nombre completo Referencia Comercial #1
    - `references.comm1Phone`: Nombre completo Referencia Comercial #1
    - `references.comm2FullName`: Nombre completo Referencia Comercial #2
    - `references.comm2FullAddress`: Nombre completo Referencia Comercial #2
    - `references.comm2Phone`: Nombre completo Referencia Comercial #2
    - `references.pers1FullName`: Nombre completo Referencia Personal #1
    - `references.pers1FullAddress`: Nombre completo Referencia Personal  #1
    - `references.pers1Phone`: Nombre completo Referencia Personal  #1
    - `references.pers2FullName`: Nombre completo Referencia Personal  #2
    - `references.pers2FullAddress`: Nombre completo Referencia Personal  #2
    - `references.pers2Phone`: Nombre completo Referencia Personal  #2
  - `beneficialOwner`: OBJETO Dueño Beneficiario
    - `beneficialOwner.personType`: 1=Persona Física, 2=Persona Física con actividad empresarial, 3=Persona Moral
    - `beneficialOwner.firstNameOrCompanyName`: Nombre(s) o Razón Social
    - `beneficialOwner.paternalLastName`: Apellido Paterno
    - `beneficialOwner.maternalLastName`: Apellido Materno
    - `beneficialOwner.RFC`: RFC
    - `beneficialOwner.CURP`: CURP
    - `beneficialOwner.birthDate`: Fecha de nacimiento
    - `beneficialOwner.birthCountryID`: ID del País de nacimiento
    - `beneficialOwner.birthCountryName`: Nombre del País de nacimiento
    - `beneficialOwner.nationalityCountryID`: ID del País de nacionalidad
    - `beneficialOwner.nationalityCountryName`: Nombre del País de nacionalidad
    - `beneficialOwner.addressStreet`: Calle y número exterior del domicilio
    - `beneficialOwner.addressIntNumber`: Número interior del domicilio
    - `beneficialOwner.colonyName`: Nombre de la colonia
    - `beneficialOwner.municipality`: Nombre del municipio
    - `beneficialOwner.cityName`: Nombre de la ciudad
    - `beneficialOwner.stateName`: Nombre del Estado
    - `beneficialOwner.countryName`: NOmbre del País
    - `beneficialOwner.postCode`: Código Postal
    - `beneficialOwner.phone1`: Telefono #1
    - `beneficialOwner.phone2`: Telefono #2
    - `beneficialOwner.email`: Correo electrónico
    - `beneficialOwner.commercialLine`: OBJETO Actividad económica (Persona Física) o Giro Mercantíl (Persona Moral)
      - `beneficialOwner.commercialLine.ID`: ID de la Actividad económica o Giro Mercantíl. En caso de no tenerlo enviar _`beneficialOwner.commercialLine.description`_
      - `beneficialOwner.commercialLine.description`: Descripción de la Actividad económica o Giro Mercantíl. Enviar solo si no se tiene _`beneficialOwner.commercialLine.ID`_
    - `beneficialOwner.identification`: OBJETO Tipo de identificación
      - `beneficialOwner.identification.ID`: ID del tipo de identificación. Enviar en caso de no tenerlo enviar _`beneficialOwner.identification.name`_
      - `beneficialOwner.identification.name`: Nombre del tipo de identificación. Solo enviar en caso de no tener _`beneficialOwner.identification.ID`_
      - `beneficialOwner.identification.number`: Número del tipo de identificación
      - `beneficialOwner.identification.other`: Otro tipo de identificación, en caso de que no esté en la lista de _`beneficialOwner.identification.name`_
      - `beneficialOwner.identification.authority`: Autoridad emisora del tipo de identificación
    - `beneficialOwner.officialDocs`: OBJETO Documentos oficiales (Identificación oficial, CURP, Comprobante de domicilio, RFC, etc...)
      - `beneficialOwner.officialDocs.officialDoc1`
      - `beneficialOwner.officialDocs.officialDoc2` 
      - `beneficialOwner.officialDocs.officialDoc3` 
      - `beneficialOwner.officialDocs.officialDoc4` 
      - `beneficialOwner.officialDocs.officialDoc5` 
    - `beneficialOwner.company`: OBJETO Persona Moral (Empresa)
      - `beneficialOwner.company.type`: Tipo de persona Moral, institución u Organismo
      - `beneficialOwner.company.establishmentDate`: Fecha de constitución
      - `beneficialOwner.company.publicPropRegDate`: Fecha Registro público de la propiedad
      - `beneficialOwner.company.officialDocs`: OBJETO Documentos oficiales (Acta constitutiva, Cédula de indentificación fiscal, Comprobante de domicilio, Constancia de inscricpción al RFC, etc...)
        - `beneficialOwner.company.officialDocs.officialDoc1`
        - `beneficialOwner.company.officialDocs.officialDoc2`
        - `beneficialOwner.company.officialDocs.officialDoc3` 
        - `beneficialOwner.company.officialDocs.officialDoc4` 
      - `beneficialOwner.company.legalRepresentative`: OBJETO Representante legal de la empresa Dueño beneficiario
        - `beneficialOwner.company.legalRepresentative.firstName`: Nombre(s)
        - `beneficialOwner.company.legalRepresentative.paternalLastName`: Apellido Paterno
        - `beneficialOwner.company.legalRepresentative.maternalLastName`: Apellido Materno
        - `beneficialOwner.company.legalRepresentative.addressStreet`: Calle del domicilio
        - `beneficialOwner.company.legalRepresentative.addressExtNumber`: Número exterior del domicilio
        - `beneficialOwner.company.legalRepresentative.addressIntNumber`: Número interior del domicilio
        - `beneficialOwner.company.legalRepresentative.city`: OBJETO Ciudad del Representante Legal
          - `beneficialOwner.company.legalRepresentative.city.ID`: ID de la ciudad. En caso de no tenerlo enviar _`beneficialOwner.company.legalRepresentative.city.name`_, _`beneficialOwner.company.legalRepresentative.city.stateName`_ y _`beneficialOwner.company.legalRepresentative.city.countryName`_
          - `beneficialOwner.company.legalRepresentative.city.name`: Nombre de la ciudad
          - `beneficialOwner.company.legalRepresentative.city.stateName`: Nombre del Estado
          - `beneficialOwner.company.legalRepresentative.city.countryName`: Nombre del país
        - `beneficialOwner.company.legalRepresentative.colonyName`: Nombre de la colonia
        - `beneficialOwner.company.legalRepresentative.municipality`: Nombre del municipio
        - `beneficialOwner.company.legalRepresentative.postCode`: Código postal
        - `beneficialOwner.company.legalRepresentative.RFC`: RFC
        - `beneficialOwner.company.legalRepresentative.CURP`: CURP
        - `beneficialOwner.company.legalRepresentative.powerDate`: Fecha de la carta poder
        - `beneficialOwner.company.legalRepresentative.birthDate`: Fecha de nacimiento
        - `beneficialOwner.company.legalRepresentative.phone1`: Teléfono #1
        - `beneficialOwner.company.legalRepresentative.phone2`: Teléfono #2
        - `beneficialOwner.company.legalRepresentative.identification`: OBJETO Identificación
          - `beneficialOwner.company.legalRepresentative.identification.ID`: ID del tipo de identificación. En caso de no tenerlo enviar _`beneficialOwner.company.legalRepresentative.identification.name`_
          - `beneficialOwner.company.legalRepresentative.identification.name`: Nombre del tipo de identificación
          - `beneficialOwner.company.legalRepresentative.identification.number`: Número del tipo de identificación
          - `beneficialOwner.company.legalRepresentative.identification.other`: Otro tipo de identificación, en caso de que no esté en la lista de _`beneficialOwner.company.legalRepresentative.identification.name`_
          - `beneficialOwner.company.legalRepresentative.identification.authority`: Autoridad emisora del tipo de identificación
        - `beneficialOwner.company.legalRepresentative.officialDocs`: OBJETO Documentos oficiales (Identificación oficial, CURP, Comprobante de domicilio, RFC,  Carta poder, etc...)
          - `beneficialOwner.company.legalRepresentative.officialDocs.officialDoc1`
          - `beneficialOwner.company.legalRepresentative.officialDocs.officialDoc2` 
          - `beneficialOwner.company.legalRepresentative.officialDocs.officialDoc3`
          - `beneficialOwner.company.legalRepresentative.officialDocs.officialDoc4`
          - `beneficialOwner.company.legalRepresentative.officialDocs.officialDoc4`
      - `beneficialOwner.company.notary`: OBJETO Datos notariales del Dueño beneficiario
        - `beneficialOwner.company.notary.number`: Número del notario
        - `beneficialOwner.company.notary.fullName`: Nombre del notario
        - `beneficialOwner.company.notary.registryNumber`: Número de Registro del notario
        - `beneficialOwner.company.notary.registryDate`: Fecha del Registro del notario
        - `beneficialOwner.company.notary.deedNumber`: Número de Escritura del notario
        - `beneficialOwner.company.notary.deedDate`: Fecha de Escritura del notario
        - `beneficialOwner.company.notary.cityName`: Ciudad del notario
        - `beneficialOwner.company.notary.stateName`: Estado del notario
        - `beneficialOwner.company.notary.representative`: OBJETO del representante del notario
          - `beneficialOwner.company.notary.representative.number`: Número del representante del notario
          - `beneficialOwner.company.notary.representative.fullName`: Nombre completo del representante del notario
          - `beneficialOwner.company.notary.representative.stateName`: Estado del representante del notario
          - `beneficialOwner.company.notary.representative.testimonyNumber`: Testimonio Notarial del representante del notario
    - `beneficialOwner.references`: OBJETO para Referencias Comerciales y/o Personales del Dueño beneficiario
      - `beneficialOwner.references.comm1FullName`: Nombre completo Referencia Comercial #1
      - `beneficialOwner.references.comm1FullAddress`: Nombre completo Referencia Comercial #1
      - `beneficialOwner.references.comm1Phone`: Nombre completo Referencia Comercial #1
      - `beneficialOwner.references.comm2FullName`: Nombre completo Referencia Comercial #2
      - `beneficialOwner.references.comm2FullAddress`: Nombre completo Referencia Comercial #2
      - `beneficialOwner.references.comm2Phone`: Nombre completo Referencia Comercial #2
      - `beneficialOwner.references.pers1FullName`: Nombre completo Referencia Personal #1
      - `beneficialOwner.references.pers1FullAddress`: Nombre completo Referencia Personal  #1
      - `beneficialOwner.references.pers1Phone`: Nombre completo Referencia Personal  #1
      - `beneficialOwner.references.pers2FullName`: Nombre completo Referencia Personal  #2
      - `beneficialOwner.references.pers2FullAddress`: Nombre completo Referencia Personal  #2
      - `beneficialOwner.references.pers2Phone`: Nombre completo Referencia Personal  #2

Response:
```json
{
  "success": true/false,
  "customerID": 123,
  "message": "Cliente Actualizado exitosamente/Falta algún dato requerido"
}
```

</details>

### Objeto customer
```json
{
  "dealerID": 2040,
  "ID": 94500,
  "number": "011228",
  "personType": 2,
  "person": {
    "firstName": "JUAN CARLOS",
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
    }
  },
  "company": {
    "name": null,
    "typeID": null,
    "typeDescription": null,
    "subTypeID": null,
    "subTypeDescription": null,
    "capitalRegimeID": null,
    "capitalRegimeDescription": null,
    "establishmentDate": null,
    "publicPropRegDate": null,
    "foreignEstablishmentDate": null,
    "contact": {
      "ID": null,
      "number": "011228",
      "personType": 1,
      "firstName": "JUAN CARLOS",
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
      "firstName": null,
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
      "birthCountryID": null,
      "birthCountryName": null,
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
        "officialDoc1": true,
        "officialDoc2": false,
        "officialDoc3": false,
        "officialDoc4": true,
        "officialDoc5": false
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
      "firstName": null,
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
    "firstName": "GABRIEL",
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
  "nationalityID": null,
  "nationalityName": null,
  "nationalityCountryID": "MX",
  "nationalityCountryName": "",
  "observations": "BUEN CLIENTE",
  "officialDocs": {
    "officialDoc1": false,
    "officialDoc2": false,
    "officialDoc3": false,
    "officialDoc4": false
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
  },
  "beneficialOwner": {
    "personType": 0,
    "firstNameOrCompanyName": "",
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
      "officialDoc1": true,
      "officialDoc2": false,
      "officialDoc3": false,
      "officialDoc4": true,
      "officialDoc5": false
    },
    "company": {
      "type": null,
      "establishmentDate": null,
      "publicPropRegDate": null,
      "legalRepresentative": {
        "firstName": null,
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
          "officialDoc1": true,
          "officialDoc2": false,
          "officialDoc3": false,
          "officialDoc4": true,
          "officialDoc5": true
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
