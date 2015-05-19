* Buscar dispositivo (Get device)
```
```
* Existe dispositivo (Exists device)  
Call: _URL:PORT/dispositivo/dispositivo/:uuid_
```
HttpGet
Checks if a device exists.
@param
    A request url parameter (a device identifier).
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
* Buscar eventos (Get events)  
Call: _URL:PORT/dispositivo/:uuid or URL:PORT/dispositivo/:id_
```
HttpGet
Gets active device's events.
@param
    A request url parameter (an uuid's device or id in Base64 related to the device that we want to get their events).
@return
    A JSON string:
    [
        {
            "id_evento"   : "Base64EncodeString(1)",        A string in Base64 that represents the identifier related to an event.
            "evento"      : "XXXXX",                        A string that represents the event's name.
            "descripcion" : "XXXXX",                        A string that represents the event's description.
            "fechaInicio" : "YYYY-MM-DD HH:mm:ss",          A string that represents the event's start date.
            "fechaFin"    : "YYYY-MM-DD HH:mm:ss",          A string that represents the event's end date.
            "flujo"       : [{ XXXXX }],                    A JSON string that represents the event's flow.
            "imagen"      : "XXXXX",                        A string that represents the image file name related to an event.
            "id_empresa"  : "Base64EncodeString(1)",        A string in Base64 that represents the identifier related to an company.
            "empresa"     : "XXXXX"                         A string that represents the company's name.
        },
        ...
    ]
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
```
* Crear dispositivo (Create device)  
Call: _URL:PORT/dispositivo_
```
HttpPost
Creates a device.
@param
    A JSON request body:
    {
        "param"            : "Base64EncodeString(xxxxy0z1-0000-zzz0-xyxy-10yy0xxy|1)",  A string in Base64 that represents an user session or id related to the user that creates the request.
        "identificador"    : "XXXXX",                                                   A string that represents the identifier (e.g. uuid) related to the device which we want to create.
        "nombre"           : "XXXXX",                                                   A string that represents the name related to the device which we want to create.
        "marca"            : "XXXXX",                                                   A string that represents the brand related to the device which we want to create.
        "modelo"           : "XXXXX",                                                   A string that represents the model related to the device which we want to create.
        "serial"           : "XXXXX",                                                   A string that represents the serial number related to the device which we want to create.
        "sistemaOperativo" : "XXXXX",                                                   A string that represents the operative system related to the device which we want to create. This field can be optional.
        "version"          : "XXXXX",                                                   A string that represents the operative system version related to the device which we want to create. This field can be optional.
        "tipoDispositivo"  : 0                                                          An integer identifier that represents the device type related to the device which we want to create.
    }
@return
    A JSON string:
    {
        "msg" : "OK - Base64EncodeString(device id)"
    }
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
```
* Modificar dispositivo (Update device)  
Call: _URL:PORT/dispositivo/:uuid or URL:PORT/dispositivo/:id_
```
HttpPut
Updates a device.  
@param
    A request url parameter (an uuid's device or id in Base64 related to the device that we want to update).
@param
    A JSON request body (Fields to update should be set with a value):
    {
        "param"            : "Base64EncodeString(xxxxy0z1-0000-zzz0-xyxy-10yy0xxy|1)",  A string in Base64 that represents an user session or id related to the user that creates the request.
        "identificador"    : "XXXXX",                                                   A string that represents the identifier (e.g. uuid) related to the device which we want to create.
        "nombre"           : "XXXXX",                                                   A string that represents the name related to the device which we want to create.
        "marca"            : "XXXXX",                                                   A string that represents the brand related to the device which we want to create.
        "modelo"           : "XXXXX",                                                   A string that represents the model related to the device which we want to create.
        "serial"           : "XXXXX",                                                   A string that represents the serial number related to the device which we want to create.
        "sistemaOperativo" : "XXXXX",                                                   A string that represents the operative system related to the device which we want to create.
        "version"          : "XXXXX",                                                   A string that represents the operative system version related to the device which we want to create.
        "activo"           : 0                                                          An integer that represents the status (1 for active and 0 for inactive) related to the device which we want to create.
    }
@return
    A JSON string:
    {
        "msg" : "OK - Base64EncodeString(device id)"
    }
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
```
* Asociar dispositivo a sucursal (Associate device to a branch office)  
Call: _URL:PORT/dispositivo/sucursal/:uuid or URL:PORT/dispositivo/sucursal/:id_
```
HttpPut
Creates a relation between a device and a branch office.
@param
    A request url parameter (an uuid's device or id in Base64 related to the device that we want to update).
@param
    A JSON request body (fields to update should be set with a value):
    {
        "param"    : "Base64EncodeString(xxxxy0z1-0000-zzz0-xyxy-10yy0xxy|1)",  A string in Base64 that represents an user session or id related to the user that creates the request.
        "sucursal" : "XXXXX"                                                    An integer identifier that represents the branch office that we will associate to the device.
    }
@return
    A JSON string:
    {
        "msg" : "OK - Base64EncodeString(device id)"
    }
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
```
* Asociar dispositivo a evento (Associate a device to an event)  
Call: _URL:PORT/dispositivo/evento/:uuid or URL:PORT/dispositivo/evento/:id_
```
HttpPut
Creates a relation between a device and an event.
@param
    A request url parameter (an uuid's device or id in Base64 related to the device that we want to update).
@param
    A JSON request body (fields to update should be set with a value):
    {
        "param"       : "Base64EncodeString(xxxxy0z1-0000-zzz0-xyxy-10yy0xxy|1)",  A string in Base64 that represents an user session or id related to the user that creates the request.
        "evento"      : "XXXXX"                                                    An integer identifier that represents the event that we will associate to the device.
    }
@return
    A JSON string:
    {
        "msg" : "OK - Base64EncodeString(relation id)"
    }
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
```
* Validar dispositivo (Validate device)  
Call: _URL:PORT/dispositivo/validar/:uuid or URL:PORT/dispositivo/validar/:id_
```
HttpPut
Checks if a device stills on-line and updates its revision date.  
@param
    A request url parameter (an uuid's device or id in Base64 related to the device that we want to update).
@return
    A JSON string:
    {
        "msg" : "OK - Base64EncodeString(device id)"
    }
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
```