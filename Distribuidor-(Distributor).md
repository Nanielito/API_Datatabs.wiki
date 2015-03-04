* Buscar distribuidor (Search distributor)
```

```
* Crear distribuidor (Create distributor)
```
HttpPost
Creates a distributor.
@param
    A JSON request body:
    {
        "param"             : "Base64EncodeString(xxxxy0z1-0000-zzz0-xyxy-10yy0xxy|1)", A string in Base64 that represents an user session or id related to the user that creates the request.
        "identificador"     : "XXXXX",                                                  A string that represents an identifier related to the distributor that we want to create. This field can be optional.
        "nombre"            : "XXXXX",                                                  A string that represents the name related the distributor that we want to create.
        "documento"         : "XXXXX",                                                  A string that represents the document identifier related the distributor that we want to create.
        "tlfOficina"        : "XXXXX",                                                  A string that represents the telephone number related to the distributor that we want to create. This field can be optional.
        "tlfFax"            : "XXXXX",                                                  A string that represents the fax telephone number related to the distributor that we want to create. This field can be optional.
        "correo"            : "XXXXX@XXXX.XXX",                                         A string that represents the e-mail related to the distributor that we want to create. This field can be optional.
        "direccion"         : "XXXXX",                                                  A string that represents the address related to the distributor that we want to create. This field can be optional.
        "ciudad"            : 0,                                                        An integer identifier that represents the city related to the distributor that we want to create.
        "superDistribuidor" : 0                                                         An integer that represents the super distributor related to the distributor that we want to create. This field can be optional.
    }
@return
    A JSON string:
    {
        "msg" : "OK - Base64EncodeString(distributor id)"
    }
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
    Or an exception.
```
* Modificar distribuidor (Update distributor)
```
HttpPut
Updates a distributor.
@param
    A request url parameter (an id in Base64 related to the distributor that we want to update).
@param
    A JSON request body (fields to update should be set with a value):
    {
        "param"         : "Base64EncodeString(xxxxy0z1-0000-zzz0-xyxy-10yy0xxy|1)", A string in Base64 that represents an user session or id related to the user that creates the request.
        "identificador" : "XXXXX",                                                  A string that represents an identifier related to the distributor that we want to create.
        "nombre"        : "XXXXX",                                                  A string that represents the name related the distributor that we want to create.
        "documento"     : "XXXXX",                                                  A string that represents the document identifier related the distributor that we want to create.
        "tlfOficina"    : "XXXXX",                                                  A string that represents the telephone number related to the distributor that we want to create.
        "tlfFax"        : "XXXXX",                                                  A string that represents the fax telephone number related to the distributor that we want to create.
        "correo"        : "XXXXX@XXXX.XXX",                                         A string that represents the e-mail related to the distributor that we want to create.
        "direccion"     : "XXXXX",                                                  A string that represents the address related to the distributor that we want to create.
        "ciudad"        : 0,                                                        An integer identifier that represents the city related to the distributor that we want to create.
        "activo"        : 1                                                         An integer that represents the status (1 for active and 0 for inactive) related to the distributor that we want to create.
    }
@return
    A JSON string:
    {
        "msg" : "OK - Base64EncodeString(distributor id)"
    }
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
    Or an exception.
```