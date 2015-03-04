* Buscar super distribuidor (Search super distributor)
```
```
* Crear super distribuidor (Create super distributor)
```
HttpPost
Creates a super distributor.
@param
    A JSON request body:
    {
        "param"         : "Base64EncodeString(xxxxy0z1-0000-zzz0-xyxy-10yy0xxy|1)", A string in Base64 that represents an user session or id related to the user that creates the request.
        "identificador" : "XXXXX",                                                  A string that represents an identifier related to the super distributor that we want to create. This field can be optional.
        "nombre"        : "XXXXX",                                                  A string that represents the name related the super distributor that we want to create.
        "documento"     : "XXXXX",                                                  A string that represents the document identifier related the super distributor that we want to create.
        "tlfOficina"    : "XXXXX",                                                  A string that represents the telephone number related to the super distributor that we want to create. This field can be optional.
        "tlfFax"        : "XXXXX",                                                  A string that represents the fax telephone number related to the super distributor that we want to create. This field can be optional.
        "correo"        : "XXXXX@XXXX.XXX",                                         A string that represents the e-mail related to the super distributor that we want to create. This field can be optional.
        "direccion"     : "XXXXX",                                                  A string that represents the address related to the super distributor that we want to create. This field can be optional.
        "ciudad"        : 0                                                         An integer identifier that represents the city related to the super distributor that we want to create.
    }
@return
    A JSON string:
    {
        "msg" : "OK - Base64EncodeString(super distributor id)"
    }
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
    Or an exception.
```
* Modificar super distribuidor (Update super distributor)
```
HttpPut
Updates a super distributor.
@param
    A request url parameter (an id in Base64 related to the super distributor that we want to update).
@param
    A JSON request body (fields to update should be set with a value):
    {
        "param"         : "Base64EncodeString(xxxxy0z1-0000-zzz0-xyxy-10yy0xxy|1)", A string in Base64 that represents an user session or id related to the user that creates the request.
        "identificador" : "XXXXX",                                                  A string that represents an identifier related to the super distributor that we want to create.
        "nombre"        : "XXXXX",                                                  A string that represents the name related the super distributor that we want to create.
        "documento"     : "XXXXX",                                                  A string that represents the document identifier related the super distributor that we want to create.
        "tlfOficina"    : "XXXXX",                                                  A string that represents the telephone number related to the super distributor that we want to create.
        "tlfFax"        : "XXXXX",                                                  A string that represents the fax telephone number related to the super distributor that we want to create.
        "correo"        : "XXXXX@XXXX.XXX",                                         A string that represents the e-mail related to the super distributor that we want to create.
        "direccion"     : "XXXXX",                                                  A string that represents the address related to the super distributor that we want to create.
        "ciudad"        : 0,                                                        An integer identifier that represents the city related to the super distributor that we want to create.
        "activo"        : 1                                                         An integer that represents the status (1 for active and 0 for inactive) related to the super distributor that we want to create.
    }
@return
    A json string:
    {
        "msg" : "OK - Base64EncodeString(user id)"
    }
@error
    A json string:
    {
        "msg" : "Error description"
    }
    Or an exception.
```
