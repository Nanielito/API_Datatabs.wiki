* Buscar consumidor (Search client)
```

```
* Crear consumidor (Create client)
```
HttpPost
Creates a client.
@param
    A JSON request body:
    {
        "param"           : "Base64EncodeString(xxxxy0z1-0000-zzz0-xyxy-10yy0xxy|1)",   A string in Base64 that represents an user session or id related to the user that creates the request.
        "nombre"          : "XXXXX",                                                    A string that represents the name related the client that we want to create. This field can be optional.
        "apellido"        : "XXXXX",                                                    A string that represents the last name related the client that we want to create. This field can be optional.
        "tlfCelular"      : "XXXXX",                                                    A string that represents the mobile telephone number related to the client that we want to create.
        "correo"          : "XXXXX@XXXX.XXX",                                           A string that represents the e-mail related to the client that we want to create. This field can be optional.
        "twitter"         : "XXXXX",                                                    A string that represents the twitter user name related to the client that we want to create. This field can be optional.
        "facebook"        : "XXXXX",                                                    A string that represents the facebook user name related to the client that we want to create. This field can be optional. 
        "fechaNacimiento" : "YYYY-MM-DD",                                               A string that represents the birth date related to the client that we want to create. This field can be optional.
        "tipoConsumidor"  : 0,                                                          An integer identifier that represents the client type related to the client that we want to create.
        "sexo"            : 0,                                                          An integer identifier that represents the sex related to the client that we want to create. This field can be optional.
        "ciudad"          : 0                                                           An integer identifier that represents the city related to the client that we want to create. This field can be optional.
    }
@return
    A JSON string:
    {
        "msg" : "OK - Base64EncodeString(client id)"
    }
@error
    A jSON string:
    {
        "msg" : "Error description"
    }
    Or an exception.
```
* Modificar consumidor (Update client)
```
HttpPut
Updates a client.
@param
    A request url parameter (an id in Base64 related to the client that we want to update).
@param
    A JSON request body (fields to update should be set with a value):
    {
        "param"           : "Base64EncodeString(xxxxy0z1-0000-zzz0-xyxy-10yy0xxy|1)",   A string in Base64 that represents an user session or id related to the user that creates the request.
        "nombre"          : "XXXXX",                                                    A string that represents the name related the client that we want to create.
        "apellido"        : "XXXXX",                                                    A string that represents the last name related the client that we want to create.
        "tlfCelular"      : "XXXXX",                                                    A string that represents the mobile telephone number related to the client that we want to create.
        "correo"          : "XXXXX@XXXX.XXX",                                           A string that represents the e-mail related to the client that we want to create.
        "twitter"         : "XXXXX",                                                    A string that represents the twitter user name related to the client that we want to create.
        "facebook"        : "XXXXX",                                                    A string that represents the facebook user name related to the client that we want to create.
        "fechaNacimiento" : "YYYY-MM-DD",                                               A string that represents the birth date related to the client that we want to create.
        "tipoConsumidor"  : 0,                                                          An integer identifier that represents the client type related to the client that we want to create.
        "sexo"            : 0,                                                          An integer identifier that represents the sex related to the client that we want to create.
        "ciudad"          : 0                                                           An integer identifier that represents the city related to the client that we want to create.
    }
@return
    A JSON string:
    {
        "msg" : "OK - Base64EncodeString(client id)"
    }
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
    Or an exception.
```