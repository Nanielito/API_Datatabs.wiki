* Crear administrador (Create admin user)  
Call: _URL:PORT/usuario/admin_
```
HttpGet
Creates an administrator user.
@return
    A JSON string:
    {
        "msg" : "OK - Base64EncodeString(user id)"
    }
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
```
* ¿Existe usuario? (User exists?)  
Call: _URL:PORT/usuario/usuario/:user_
```
HttpGet
Checks if an user name exists.
@param
    A request url parameter (an user name).
@return
    A JSON string:
    {
        "msg" : true (or false)
    }
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
```
* ¿Existe correo? (E-Mail exists?)  
Call: _URL:PORT/usuario/correo/:email_
```
HttpGet
Checks if an email exists.
@param
    A request url parameter (an user email).
@return
    A JSON string:
    {
        "msg" : true (or false)
    }
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
```
* Crear usuario (Create user)  
Call: _URL:PORT/usuario_
```
HttpPost
Creates an user.
@param
    A JSON request body:
    {
        "param"     : "Base64EncodeString(xxxxy0z1-0000-zzz0-xyxy-10yy0xxy|1)" A string in Base64 that represents an user session or id related to the user who creates the request.
        "usuario_n" : "test",                                                  A string that represents the user name.
        "usuario_m" : "test@test.com",                                         A string that represents the email. This field can be optional.
        "usuario_p" : "qwerty42",                                              A string that represents The password.
        "activo"    : 1,                                                       An integer that represents the status (1 for active and 0 for inactive). This field can be optional.
        "perfil"    : 1                                                        An integer identifier that represents the profile to be associated.
    }
@return
    A JSON string:
    {
        "msg" : "OK - Base64EncodeString(user id)"
    }
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
```
* Modificar usuario (Update user)  
Call: _URL:PORT/usuario/:id or URL:PORT/usuario/:sesion_
```
HttpPut
Updates an user name related to an user.
@param
    A request url parameter (an user session or id in Base64 related to the user that we want to update).
@param
    A JSON request body:
    {
        "usuario_n" : "test",			A string that represents the new user name.
        "usuario_m" : "test@test.com",	A string that represents the new email. This field can be optional.
 	"usuario_p" : "qwerty42"		A string that represents the user's password.
    }
@return
    A JSON string:
    {
        "msg" : "OK - Base64EncodeString(user id)"
    }
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
```
* Modificar contraseña (Update password)  
Call: _URL:PORT/usuario/contrasena/:id or URL:PORT/usuario/contrasena/:sesion_
```
HttpPut
Updates a password related to an user.
@param
    A request url parameter (an user session or id in Base64 related to the user that we want to update).
@param
    A JSON request body:
    {
        "usuario_p"  : "qwerty42",	A string that represents the user password.//NOT FORGET TO ENCODE
        "usuario_np" : "42qwerty"	A string that represents the user new password.//NOT FORGET TO ENCODE
    }
@return
    A JSON string:
    {
        "msg" : "OK - Base64EncodeString(user id)"
    }
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
```
* Modificar estado usuario (Update user status)  
```
```