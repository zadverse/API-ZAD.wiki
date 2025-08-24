## Servicio para consultar/registrar/modificar clientes en el DMS "ZAD Automotriz v2.X"

URL: `http://apps.grupo-premier.com.mx:1100/api/zad/customers/customer`

## Método GET

El método regresa una colección del objeto [customer](https://github.com/JCZamudio22/API-ZAD/wiki/Customers#objeto-customer)

* Parametros:
  - `dealerID`: ID de la agencia (Este ID está disponible en el servicio `.../api/zad/dealers`)
  - `firstNameOrCompanyName`: Nombre(s) del cliente o Razón Social de la empresa (no debe llevar regimen capital: SA, SA de CV, etc.)
  - `paternalLastName`: Apellido Paterno del cliente
  - `maternalLastName`: Apellido Materno del cliente

## Método POST

Se requiere un body del objeto [customer](https://github.com/JCZamudio22/API-ZAD/wiki/Customers#objeto-customer), solo con los datos requeridos.

* Parametros:
  - `dealerID`: ID de la agencia donde se desea registrar el cliente. (Este ID está disponible en el servicio `.../api/zad/dealers`)

* Datos requeridos:

  - `personType`: 1=Persona Física, 2=Persona Física con actividad empresarial, 3=Persona Moral

  - EN CASO DE PERSONA FISICA:
    - `person.firstName`: Nombre(s) del cliente
    - `person.paternalLastName`: Apellido paterno del cliente
    - `person.maternalLastName`: Apellido materno del cliente
    - `person.gender` (Opcional): Género del cliente, ej. "1" = Femenino, "2" = Masculino
    - `person.title` (Opcional): Título del cliente, ej. "Sr."
    - `person.CURP`: Clave Única de Registro de Población del cliente
    - `person.birthDate`: Fecha de nacimiento del cliente (Formato: AAAA-MM-DD)

  - EN CASO DE PERSONA MORAL (Empresa):
    - `company.name`: Razón Social de la empresa
    - `company.capitalRegimeID`: ID del Régimen capital de la empresa en el DMS, en caso de no tenerlo enviar `company.capitalRegimeDescription`
    - `company.capitalRegimeDescription`: Descripción del Régimen capital de la empresa, ej. "SA DE CV"
    - `company.contact`: OBJETO del contacto de la empresa
      - `company.contact.personType`: 1=Persona Física, 2=Persona Física con actividad empresarial
      - `company.contact.firstName`: Nombre(s) del contacto
      - `company.contact.paternalLastName`: Apellido Paterno del contacto
      - `company.contact.maternalLastName`: Apellido Materno del contacto
      - `company.contact.gender` (Opcional): Género del contacto, ej. "1" = Femenino, "2" = Masculino
      - `company.contact.title` (Opcional): Título del contacto, ej. "Sr."
      - `company.contact.birthDate`: Fecha de nacimiento del contacto. Formato: AAAA-MM-DD
      - `company.contact.CURP`: Clave Única de Registro de Población del contacto
      - `company.contact.taxRegime`: OBJETO del Régimen fiscal del contacto
        - `company.contact.taxRegime.ID`: ID del Régimen fiscal del contacto. En caso de no tenerlo disponible enviar `company.contact.taxRegime.description`, 
        - `company.contact.taxRegime.description`: Descripción del régimen fiscal del contacto. Enviar en caso de no tener disponible `company.contact.taxRegime.ID`
      - `company.contact.RFC`: Registro Federal de Contribuyentes del contacto
      - `company.contact.email`: Correo electrónico del contacto
      - `company.contact.addressStreet`: Calle del domicilio del contacto
      - `company.contact.addressExtNumber`: Número Exterior del domicilio del contacto
      - `company.contact.addressIntNumber`: Número Interior del domicilio del contacto
      - `company.contact.postCode`: Código postal del contacto
      - `company.contact.colony.ID`: ID de la colonia del contacto en el DMS. En caso de no contar con este dato, enviar `company.contact.colony.name`
      - `company.contact.colony.name`: Nombre de la colonia del contacto
      - `company.contact.municipality`: Nombre del Municipio del contacto
      - `company.contact.city`: OBJETO Ciudad del contacto
        - `company.contact.city.ID`: ID de la ciudad de residencia del contacto en el DMS. En caso de no contar con este dato enviar los siguientes 3 datos: `company.contact.city.name`, `company.contact.city.stateName` y `company.contact.city.countryName`
        - `company.contact.city.name`: Nombre de la ciudad del contacto. Enviar en caso de no tener disponible `company.contact.city.ID`
        - `company.contact.city.stateName`: Nombre del estado del contacto. Enviar en caso de no tener disponible `company.contact.city.ID`
        - `company.contact.city.countryName`: Nombre del país del contacto. Enviar en caso de no tener disponible `company.contact.city.ID`
      - `company.contact.phones`: Colección de los télefonos del contacto, enviar un objeto por cada teléfono del cliente
        - `company.contact.phones.type`: Solo se aceptan "celular", "casa" u "oficina"
        - `company.contact.phones.number`: Número de telefono a 10 dígitos (9999999999)

  - `taxRegime`: OBJETO del Régimen fiscal del cliente
    - `taxRegime.ID`: ID del Régimen fiscal del cliente. En caso de no tenerlo disponible enviar `taxRegime.description`, 
    - `taxRegime.description`: Descripción del régimen fiscal del cliente. Enviar en caso de no tener disponible `taxRegime.ID`
  - `RFC`: Registro Federal de Contribuyentes del cliente
  - `email`: Correo electrónico del cliente
  - `addressStreet`: Calle del domicilio del cliente
  - `addressExtNumber`: Número Exterior del domicilio del cliente
  - `addressIntNumber`: Número Interior del domicilio del cliente
  - `postCode`: Código postal del cliente
  - `colony.ID`: ID de la colonia del cliente. En caso de no contar con este dato, enviar `colony.name`
  - `colony.name`: Nombre de la colonia del cliente (Solo en caso de no contar con `colony.ID`).
  - `municipality`: Nombre del Municipio del cliente
  - `city`: OBJETO de la ciudad del cliente
    - `city.ID`: ID de la ciudad de residencia del cliente en el DMS. En caso de no contar con este dato enviar los siguientes 3 datos: `city.name`, `city.stateName` y `city.countryName`
    - `city.name`: Nombre de la ciudad del cliente. Enviar en caso de no tener disponible `city.ID`
    - `city.stateName`: Nombre del estado del cliente. Enviar en caso de no tener disponible `city.ID`
    - `city.countryName`: Nombre del país del cliente. Enviar en caso de no tener disponible `city.ID`
  - `phones`: Colección de los télefonos del cliente, enviar un objeto por cada teléfono del cliente
    - `phones.type`: Solo se aceptan "celular", "casa" y "oficina"
    - `phones.number`: Número de telefono a 10 dígitos (9999999999)
  - `vendorVehicles`: OBJETO del Asesor
    - `vendorVehicles.ID`: ID del asesor en el DMS. En caso de no tenerlo enviar `vendorVehicles.number`
    - `vendorVehicles.number`: Número de asesor en el DMS, en caso de no tenerlo ni `vendorVehicles.ID` enviar `vendorVehicles.firstName`, `vendorVehicles.paternalLastName` y `vendorVehicles.maternalLastName`.
    - `vendorVehicles.firstName`: Nombre(s) del asesor. Enviar en caso de no tener `vendorVehicles.ID` o `vendorVehicles.number`
    - `vendorVehicles.paternalLastName`: Apellido Paterno del asesor (Obligatorio al menos un apellido). Enviar en caso de no tener `vendorVehicles.ID` o `vendorVehicles.number`
    - `vendorVehicles.maternalLastName`: Apellido Materno del asesor (Obligatorio al menos un apellido). Enviar en caso de no tener `vendorVehicles.ID` o `vendorVehicles.number`

## Método PUT

Se requiere un body del objeto [customer](https://github.com/JCZamudio22/API-ZAD/wiki/Customers#objeto-customer), solo con los datos requeridos.

* Parametros:
  - `dealerID`: ID de la agencia donde se desea actualizar el cliente. (Este ID está disponible en el servicio `.../api/zad/dealers`)

La mayoría de los datos a actualizar están condicionados por los tipos de persona, favor de verificarlo en la documentación proporcionada por el Cliente.

* Datos requeridos:

  - `ID`: ID del cliente en el DMS a actualizar
  - `nationalityCountryID`: Clave del pais de nacionalidad, ej. "MX". En caso de no tenerla enviar `nationalityCountryName`
  - `nationalityCountryName`: Nombre del pais de nacionalidad. Solo en caso de no tener `nationalityCountryID`
  - `commercialLine`: OBJETO de la Actividad Económica del cliente
    - `commercialLine.ID`: Clave de la Actividad Económica del cliente. En caso de no tenerlo enviar `commercialLine.description`
    - `commercialLine.description`: Descripción de la Actividad Económica del cliente. Solo en caso de no tener `commercialLine.ID`

  - EN CASO DE PERSONA FISICA:

    - `postCode`: Código postal del cliente
    - `addressExtNumber`: Número Exterior del domicilio del cliente
    - `foreignResidentOrVisitor`: Se trata de Extranjero 1=Residente Temporal/Permanente o 2=Visitante
    - `identification`: OBJETO del tipo de identificación del cliente
      - `identification.ID`: ID del tipo de identificación del cliente
      - `identification.name`: Nombre del tipo de identificación del cliente
      - `identification.number`: Número de identificación del cliente
      - `identification.other`: Otro tipo de identificación del cliente, en caso de no estar en la lista de `identification.name`
      - `identification.authority`: Autordad emisora del tipo de identificación del cliente
    - `person`: OBJETO Persona Física
      - `person.CURP`: Clave Única de Registro de Población del cliente
      - `person.birthDate`: Fecha de nacimiento del cliente (Formato: AAAA-MM-DD)
      - `person.birthCountryID`: ID del pais de nacimiento del cliente, ej: "MX". El caso de no tenerlo enviar `person.birthCountryName`
      - `person.birthCountryName`: Nombre del pais de nacimiento. Solo en caso de no tener `person.birthCountryID`
      - `person.officialDocs`: OBJETO Documentos oficiales persona física
        - `person.officialDocs.ID`: Identificación Oficial
        - `person.officialDocs.CURP`: CURP
        - `person.officialDocs.addreess`: Comprobante de domicilio
        - `person.officialDocs.RFC`: RFC
      - `person.references`: OBJETO para Referencias Comerciales y/o Personales
        - `person.references.comm1FullName`: Nombre completo Referencia Comercial #1
        - `person.references.comm1FullAddress`: Nombre completo Referencia Comercial #1
        - `person.references.comm1Phone`: Nombre completo Referencia Comercial #1
        - `person.references.comm2FullName`: Nombre completo Referencia Comercial #2
        - `person.references.comm2FullAddress`: Nombre completo Referencia Comercial #2
        - `person.references.comm2Phone`: Nombre completo Referencia Comercial #2
        - `person.references.pers1FullName`: Nombre completo Referencia Personal #1
        - `person.references.pers1FullAddress`: Nombre completo Referencia Personal  #1
        - `person.references.pers1Phone`: Nombre completo Referencia Personal  #1
        - `person.references.pers2FullName`: Nombre completo Referencia Personal  #2
        - `person.references.pers2FullAddress`: Nombre completo Referencia Personal  #2
        - `person.references.pers2Phone`: Nombre completo Referencia Personal  #2

  - EN CASO DE PERSONA MORAL (Empresa):

    - `nationalityID`: Nacionalidad de la empresa, 1=Mexicana, 2=Extranjera. En caso de no tenerlo enviar `nationalityName`
    - `nationalityName`: Nombre de la Nacionalidad de la empresa, Mexicana o Extranjera
    - `company`: OBJETO Persona Moral
      - `company.typeID`: ID del Tipo de empresa. En caso de no tenerlo enviar `company.typeDescription`
      - `company.typeDescription`: Descripción del Tipo de empresa, ej "Sociedad Mercantiles o Civiles". Solo en caso de no tener `company.typeID`
      - `company.establishmentDate`: Fecha de constitución o establecimiento de la empresa
      - `company.publicPropRegDate`: Fecha del Registro público de la propiedad de la empresa
      - `company.foreignEstablishmentDate`: Fecha de establecimiento de la empresa extranjera
      - `company.legalRepresentative`: OBJETO para el Representante Legal de la empresa    
        - `company.legalRepresentative.firstName`: Nombre(s) del Representante Legal
        - `company.legalRepresentative.paternalLastName`: Apellido Paterno del Representante Legal
        - `company.legalRepresentative.maternalLastName`: Apellido Materno del Representante Legal
        - `company.legalRepresentative.addressStreet`: Calle del domicilio del Representante Legal
        - `company.legalRepresentative.addressExtNumber` (Opcional): Número exterior del domicilio del Representante Legal
        - `company.legalRepresentative.addressIntNumber` (Opcional): Número interior del domicilio del Representante Legal
        - `company.legalRepresentative.city` (Opcional): OBJETO de la ciudad del Representante Legal
          - `company.legalRepresentative.city.ID` (Opcional): ID de la ciudad en el DMS del Representante Legal. En caso de no tenerlo enviar `company.legalRepresentative.city.name`, `company.legalRepresentative.city.stateName` y `company.legalRepresentative.city.countryName`
          - `company.legalRepresentative.city.name` (Opcional): Nombre de la ciudad del Representante Legal (Solo en caso de no tener `company.legalRepresentative.city.ID`)
          - `company.legalRepresentative.city.stateName` (Opcional): Nombre del estado del Representante Legal (Solo en caso de no tener `company.legalRepresentative.city.ID`)
          - `company.legalRepresentative.city.countryName` (Opcional): Nombre del pais del Representante Legal (Solo en caso de no tener `company.legalRepresentative.city.ID`)
        - `company.legalRepresentative.colonyName` (Opcional): Nombre de la colonia del Representante Legal
        - `company.legalRepresentative.municipality` (Opcional): Municipio del Representante Legal
        - `company.legalRepresentative.postCode` (Opcional): Código postal del Representante Legal
        - `company.legalRepresentative.RFC` (Opcional): RFC del Representante Legal
        - `company.legalRepresentative.CURP` (Opcional): CURP del Representante Legal
        - `company.legalRepresentative.powerDate` (Opcional): Fecha Poder del Representante Legal
        - `company.legalRepresentative.birthDate`: Fecha de nacimiento del Representante Legal
        - `company.legalRepresentative.identification`: OBJETO identificación del Representante Legal
          - `company.legalRepresentative.identification.ID`: ID del tipo de identificación
          - `company.legalRepresentative.identification.name`: Nombre del tipo de identificación
          - `company.legalRepresentative.identification.number`: Número de identificación
          - `company.legalRepresentative.identification.other`: Otra tipo de identificación, en caso de no estar en la lista de `company.legalRepresentative.identification.name`
          - `company.legalRepresentative.identification.authority`: Autordad emisora del tipo de identificación del Representante Legal
        - `company.legalRepresentative.officialDocs`: OBJETO para Documentos oficiales del Representante Legal
          - `company.legalRepresentative.officialDocs.incorpAct`: Acta constitutiva
          - `company.legalRepresentative.officialDocs.taxPayerID`: Cédula de indentificación fiscal
          - `company.legalRepresentative.officialDocs.addreess`: Comprobante de domicilio
          - `company.legalRepresentative.officialDocs.RFC`: Constancia de inscripción en el Registro Federal de Contribuyentes
      - `company.notary`: OBJETO para los Datos Notariales de la empresa
        - `company.notary.number`: Número del notario
        - `company.notary.fullName`: Nombre del notario
        - `company.notary.registryNumber`: Número de Registro del notario
        - `company.notary.registryDate`: Fecha del Registro del notario
        - `company.notary.deedNumber`: Número de Escritura del notario
        - `company.notary.deedDate`: Fecha de Escritura del notario
        - `company.notary.cityName`: Ciudad del notario
        - `company.notary.stateName`: Estado del notario
        - `company.notary.representative`: OBJETO del representante del notario
          - `company.notary.representative.number`: Número del representante del notario
          - `company.notary.representative.fullName`: Nombre completo del representante del notario
          - `company.notary.representative.stateName`: Estado del representante del notario
          - `company.notary.representative.testimonyNumber`: Testimonio Notarial del representante del notario
      - `company.publicServant`: OBJETO para el Funcionario o Servidor público del sistema financiero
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
          - `company.publicServant.identification.authority`: Autordad emisora del tipo de identificación
        - `company.publicServant.officialDocs`: OBJETO para Documentos oficiales del Funcionario o Servidor público
          - `company.publicServant.officialDocs.ID`: Identificación oficial
          - `company.publicServant.officialDocs.CURP`: CURP
          - `company.publicServant.officialDocs.addreess`: Comprobante de domicilio
          - `company.publicServant.officialDocs.RFC`: RFC
          - `company.publicServant.officialDocs.power`: Carta poder
      - `company.references`: OBJETO para Referencias Comerciales y/o Personales
        - `company.references.comm1FullName`: Nombre completo Referencia Comercial #1
        - `company.references.comm1FullAddress`: Nombre completo Referencia Comercial #1
        - `company.references.comm1Phone`: Nombre completo Referencia Comercial #1
        - `company.references.comm2FullName`: Nombre completo Referencia Comercial #2
        - `company.references.comm2FullAddress`: Nombre completo Referencia Comercial #2
        - `company.references.comm2Phone`: Nombre completo Referencia Comercial #2
        - `company.references.pers1FullName`: Nombre completo Referencia Personal #1
        - `company.references.pers1FullAddress`: Nombre completo Referencia Personal  #1
        - `company.references.pers1Phone`: Nombre completo Referencia Personal  #1
        - `company.references.pers2FullName`: Nombre completo Referencia Personal  #2
        - `company.references.pers2FullAddress`: Nombre completo Referencia Personal  #2
        - `company.references.pers2Phone`: Nombre completo Referencia Personal  #2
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
      - `beneficialOwner.commercialLine.ID`: ID de la Actividad económica o Giro Mercantíl
      - `beneficialOwner.commercialLine.description`: Descripción de la Actividad económica o Giro Mercantíl
    - `beneficialOwner.identification`: OBJETO Tipo de identificación
      - `beneficialOwner.identification.ID`: ID del tipo de identificación
      - `beneficialOwner.identification.name`: Nombre del tipo de identificación
      - `beneficialOwner.identification.number`: Número del tipo de identificación
      - `beneficialOwner.identification.other`: Otro tipo de identificación, en caso de que no esté en la lista de `beneficialOwner.identification.name`
      - `beneficialOwner.identification.authority`: ID del tipo de identificación
    - `beneficialOwner.officialDocs`: OBJETO Documentos oficiales
      - `beneficialOwner.officialDocs.ID`: Identificación oficial
      - `beneficialOwner.officialDocs.CURP`: CURP
      - `beneficialOwner.officialDocs.addreess`: Comprobante de domicilio
      - `beneficialOwner.officialDocs.RFC`: RFC
    - `beneficialOwner.company`: OBJETO Persona Moral (Empresa)
      - `beneficialOwner.company.type`: Tipo de persona Moral, institución u Organismo
      - `beneficialOwner.company.establishmentDate`: Fecha de constitución
      - `beneficialOwner.company.publicPropRegDate`: Fecha Registro público de la propiedad
      - `beneficialOwner.company.officialDocs`: OBJETO Documentos oficiales
        - `beneficialOwner.company.officialDocs.incorpAct`: Acta constitutiva
        - `beneficialOwner.company.officialDocs.taxPayerID`: Cédula de indentificación fiscal
        - `beneficialOwner.company.officialDocs.addreess`: Comprobante de domicilio
        - `beneficialOwner.company.officialDocs.RFC`: Constancia de inscricpción al RFC
      - `beneficialOwner.company.legalRepresentative`: OBJETO del Representante legal
        - `beneficialOwner.company.legalRepresentative.firstName`: Nombre(s)
        - `beneficialOwner.company.legalRepresentative.paternalLastName`: Apellido Paterno
        - `beneficialOwner.company.legalRepresentative.maternalLastName`: Apellido Materno
        - `beneficialOwner.company.legalRepresentative.addressStreet`: Calle del domicilio
        - `beneficialOwner.company.legalRepresentative.addressExtNumber`: Número exterior del domicilio
        - `beneficialOwner.company.legalRepresentative.addressIntNumber`: Número interior del domicilio
        - `beneficialOwner.company.legalRepresentative.city`: OBJETO de la ciudad del Representante Legal
          - `beneficialOwner.company.legalRepresentative.ID`: ID de la ciudad. En caso de no tenerlo enviar `beneficialOwner.company.legalRepresentative.city.name`, `beneficialOwner.company.legalRepresentative.city.stateName` y `beneficialOwner.company.legalRepresentative.city.countryName`
          - `beneficialOwner.company.legalRepresentative.name`: Nombre de la ciudad
          - `beneficialOwner.company.legalRepresentative.stateName`: Nombre del Estado
          - `beneficialOwner.company.legalRepresentative.countryName`: Nombre del país
        - `beneficialOwner.company.legalRepresentative.colonyName`: Nombre de la colonia
        - `beneficialOwner.company.legalRepresentative.municipality`: Nombre del municipio
        - `beneficialOwner.company.legalRepresentative.postCode`: Código postal
        - `beneficialOwner.company.legalRepresentative.RFC`: RFC
        - `beneficialOwner.company.legalRepresentative.CURP`: CURP
        - `beneficialOwner.company.legalRepresentative.powerDate`: Fecha de la carta poder
        - `beneficialOwner.company.legalRepresentative.birthDate`: Fecha de nacimiento
        - `beneficialOwner.company.legalRepresentative.phone1`: Teléfono #1
        - `beneficialOwner.company.legalRepresentative.phone2`: Teléfono #2
        - `beneficialOwner.company.legalRepresentative.identification`: OBJETO de Identificación
          - `beneficialOwner.company.legalRepresentative.identification.ID`: ID del tipo de identificación
          - `beneficialOwner.company.legalRepresentative.identification.name`: Nombre del tipo de identificación
          - `beneficialOwner.company.legalRepresentative.identification.number`: Número del tipo de identificación
          - `beneficialOwner.company.legalRepresentative.identification.other`: Otro tipo de identificación, en caso de que no esté en la lista de `beneficialOwner.company.legalRepresentative.identification.name`
          - `beneficialOwner.company.legalRepresentative.identification.authority`: ID del tipo de identificación
        - `beneficialOwner.company.legalRepresentative.officialDocs`: OBJETO Documentos oficiales
          - `beneficialOwner.company.legalRepresentative.officialDocs.ID`: Identificación oficial
          - `beneficialOwner.company.legalRepresentative.officialDocs.CURP`: CURP
          - `beneficialOwner.company.legalRepresentative.officialDocs.addreess`: Comprobante de domicilio
          - `beneficialOwner.company.legalRepresentative.officialDocs.RFC`: RFC
          - `beneficialOwner.company.legalRepresentative.officialDocs.power`: Carta poder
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

## Objeto customer
```json
{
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
  "nationalityCountryID": "MX",
  "nationalityCountryName": "",
  "observations": "BUEN CLIENTE",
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
