* Autenticar (Authenticate)  
Call: __URL:PORT/sesion/autenticar__
```
HttpPost
Creates a session unique id.
@param
    A JSON request body:
    {
        "usuario_n" : "example", A string that represents an user name.
        "usuario_p" : "123456"   A string that represents an user password.
    }
@return
    A JSON string:
    {
        "fechaI"  : "YYYY-MM-DD HH:mm:ss",                                 A string that represents the session start datetime.
        "fechaUO" : "YYYY-MM-DD HH:mm:ss",                                 A string that represents the session last operation datetime.
        "sesion"  : "Base64EncodeString(xxxxy0z1-0000-zzz0-xyxy-10yy0xxy)" A string that represents the session created.
    }
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
```
* Reautenticar (Re-authenticate)
Call: __URL:PORT/sesion/reautenticar__
```
HttpPost
Updates a session unique id previously created.
@param 
    A JSON request body:
    {
        "param" : "Base64EncodeString(xxxxy0z1-0000-zzz0-xyxy-10yy0xxy)"	A string in Base64 that represents an user session.
    }
@return
    A JSON string:
    {
        "fechaI"  : "YYYY-MM-DD HH:mm:ss",                                  A string that represents the session start datetime.
        "fechaUO" : "YYYY-MM-DD HH:mm:ss",                                  A string that represents the session last operation datetime.
        "sesion"  : "Base64EncodeString(xxxxy0z1-0000-zzz0-xyxy-10yy0xxy)"  A string that represents the session updated.
    }
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
```
* Desautenticar (De-authenticate)
Call: __URL:PORT/sesion/desautenticar__
```
HttpPost
Disables a session unique id previously created.
@param 
    A JSON request body:
    {
        "param" : "Base64EncodeString(xxxxy0z1-0000-zzz0-xyxy-10yy0xxy)"    A string in Base64 that represents an user session.
    }
@return
    A JSON string:
    {
        "msg" : "OK - Base64EncodeString(session id)"
    }
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
```