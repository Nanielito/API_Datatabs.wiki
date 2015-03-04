* Buscar sucursal (Search branch office)
```

```
* Crear sucursal (Create branch office)
```
HttpPost
Creates a branch office.
@param
    A JSON request body:
    {
        "param"     : "Base64EncodeString(xxxxy0z1-0000-zzz0-xyxy-10yy0xxy|1)", A string in Base64 that represents an user session or id related to the user that creates the request.
        "nombre"    : "XXXXX",                                                  A string that represents the name related the branch office that we want to create.
        "direccion" : "XXXXX",                                                  A string that represents the address related to the branch office that we want to create. This field can be optional.
        "ciudad"    : 0,                                                        An integer identifier that represents the city related to the branch office that we want to create.
        "empresa"   : 0                                                         An integer that represents the distributor related to the branch office that we want to create.
    }
@return
    A JSON string:
    {
        "msg" : "OK - Base64EncodeString(branch office id)"
    }
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
    Or an exception.
```
* Modificar sucursal (Update branch office)
```
HttpPut
Updates a branch office.
@param
    A request url parameter (an id in Base64 related to the branch office that we want to update).
@param
    A JSON request body (fields to update should be set with a value):
    {
        "param"         : "Base64EncodeString(xxxxy0z1-0000-zzz0-xyxy-10yy0xxy|1)", A string in Base64 that represents an user session or id related to the user that creates the request.
        "nombre"        : "XXXXX",                                                  A string that represents the name related the branch office that we want to create.
        "direccion"     : "XXXXX",                                                  A string that represents the address related to the branch office that we want to create.
        "ciudad"        : 0,                                                        An integer identifier that represents the city related to the branch office that we want to create.
        "activo"        : 1                                                         An integer that represents the status (1 for active and 0 for inactive) related to the branch office that we want to create.
    }
@return
    A JSON string:
    {
        "msg" : "OK - Base64EncodeString(branch office id)"
    }
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
    Or an exception.
```