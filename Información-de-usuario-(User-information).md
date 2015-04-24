* Buscar información de usuario (Get user information)
```
```
* Buscar información resumida de usuario (Get user resume information)  
Call: _URL:PORT/usuariod/info/:id or URL:PORT/usuariod/info/:sesion_  
```
HttpGet
Gets an user information.
@param
    A request url parameter (an user session or id in Base 64 related to the user that we want to get the information).
@return
    A JSON string:
    {
        "nombre"            : "XXXXX",                 A string that represents the user name.
        "apellido"          : "XXXXX",                 A string that represents the user last name.
        "perfil"            : 0,                       An integer identifier that represents the profile related to the user.
        "idioma"            : 0,                       An integer identifier that represents the language related to the user.
        "superdistribuidor" : "Base64EncodeString(1)", An integer identifier in Base64 that represents the super distributor related to the user. This field applies when the profile value is 2 and 3.
        "distribuidor"      : "Base64EncodeString(1)", An integer identifier in Base64 that represents the distributor related to the user. This field applies when the profile value is 3 and 4.
        "empresa"           : "Base64EncodeString(1)", An integer identifier in Base64 that represents the company related to the user. This field applies when the profile value is 4 and 5.
        "sucursal"          : "Base64EncodeString(1)"  An integer identifier in Base64 that represents the branch office related to the user. This field applies when the profile value is 5.
    }
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
```
* Crear información de usuario (Create user information)  
Call: _URL:PORT/usuariod_
```
HttpPost
Creates the information related to an user.
@param
    A JSON request body:
    {
        "param"       : "Base64EncodeString(xxxxy0z1-0000-zzz0-xyxy-10yy0xxy|1)",   A string in Base64 that represents an user session or id related to the user that creates the request.
        "documento"   : "XXXXX",                                                    A string that represents the document identifier related the user whom we want to create his/her information. This field can be optional.
        "nombre"      : "XXXXX",                                                    A string that represents the name related to the user whom we want to create his/her information. This field can be optional.
        "apellido"    : "XXXXX",                                                    A string that represents the last name related to the user whom we want to create his/her information. This field can be optional.
        "correo"      : "XXXXX@XXXX.XXX",                                           A string that represents the e-mail related to the user whom we want to create his/her information.
        "tlfCasa"     : "XXXXX",                                                    A string that represents the telephone number related to the user whom we want to create his/her information. This field can be optional.
        "tlfOficina"  : "XXXXX",                                                    A string that represents the office telephone number related to the user whom we want to create his/her information. This field can be optional.
        "tlfCelular"  : "XXXXX",                                                    A string that represents the mobile telephone number related to the user whom we want to create his/her information. This field can be optional.
        "sexo"        : 0,                                                          An integer identifier that represents the sex related to the user whom we want to create his/her information.
        "tipoUsuario" : 0,                                                          An integer identifier that represents the user type related to the user whom we want to create his/her information.
        "ciudad"      : 0,                                                          An integer identifier that represents the city related to the user whom we want to create his/her information.
        "idioma"      : 0,                                                          An integer identifier that represents the language related to the user whom we want to create his/her information. This field can be optional.
        "sede"        : "Base64EncodeString(1)",                                    An integer identifier in Base64 that represents the working place related to the user whom we want to create his/her information. If the type user value is 1, this field can be optional.
        "usuario"     : "Base64EncodeString(1)"                                     An integer identifier in Bae64 that represents the user id related to the user whom we want to create his/her information.
    }
@return
    A JSON string:
    {
        "msg" : "OK - Base64EncodeString(user information id)"
    }
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
```
* Modificar información de usuario (Update user information)  
Call: _URL:PORT/usuariod/:id o URL:PORT/usuariod/:sesion_
```
HttpPut
Updates the information related to an user.
@param
    A request url parameter (an user session or id in Base64 related to the user that we want to update).
@param
    A JSON request body (fields to update should be set with a value):
    {
        "param"       : "Base64EncodeString(xxxxy0z1-0000-zzz0-xyxy-10yy0xxy|1)",   A string in Base64 that represents an user session or id related to the user that creates the request.
        "documento"   : "XXXXX",                                                    A string that represents the document identifier related the user whom we want to create his/her information.
        "nombre"      : "XXXXX",                                                    A string that represents the name related to the user whom we want to create his/her information.
        "apellido"    : "XXXXX",                                                    A string that represents the last name related to the user whom we want to create his/her information.
        "correo"      : "XXXXX@XXXX.XXX",                                           A string that represents the e-mail related to the user whom we want to create his/her information.
        "tlfCasa"     : "XXXXX",                                                    A string that represents the telephone number related to the user whom we want to create his/her information.
        "tlfOficina"  : "XXXXX",                                                    A string that represents the office telephone number related to the user whom we want to create his/her information.
        "tlfCelular"  : "XXXXX",                                                    A string that represents the mobile telephone number related to the user whom we want to create his/her information.
        "sexo"        : 0,                                                          An integer identifier that represents the sex related to the user whom we want to create his/her information.
        "tipoUsuario" : 0,                                                          An integer identifier that represents the user type related to the user whom we want to create his/her information.
        "ciudad"      : 0,                                                          An integer identifier that represents the city related to the user whom we want to create his/her information.
        "idioma"      : 0,                                                          An integer identifier that represents the language related to the user whom we want to create his/her information.
        "sede"        : "Base64EncodeString(1)",                                    An integer identifier in Base64 that represents the working place related to the user whom we want to create his/her information.
        "activo"      : 1                                                           An integer that represents the user status (1 for active and 0 for inactive) related to the user whom we want to create his/her information.
    }
@return
    A JSON string:
    {
        "msg" : "OK - Base64EncodeString(user information id)"
    }
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
```
