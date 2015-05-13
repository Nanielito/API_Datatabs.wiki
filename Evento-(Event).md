* Buscar evento (Get event)  
Call:  
    _URL:PORT/evento/:empresa/:sucursal/:offset/:id? or_  
    _URL:PORT/evento/:empresa/:sucursal/next/:offset/:id or_  
    _URL:PORT/evento/:empresa/:sucursal/previous/:offset/:id_
```
HttpGet
Gets an event or many events.
@param
    A request url list parameters:
    An id in Base64 related to the company (this can be 0), an id in Base64 related to the branch office (this can be 0), an integer related to an offset and an id in Base64 related to an event (this can be optional).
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
            "id_empresa"  : "Base64EncodeString(1)",        A string in Base64 that represents the identifier related to a company. This field can be optional if the company request parameter value is 0.
            "empresa"     : "XXXXX"                         A string that represents the company's name. This field can be optional if the company request parameter value is 0.
            "id_sucursal" : "Base64EncodeString(1)",        A string in Base64 that represents the identifier related to a branch office. This field can be optional if the office request parameter value is 0.
            "sucursal"    : "XXXXX"                         A string that represents the branch office's name. This field can be optional if the office request parameter value is 0.
        },
        ...
    ]
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
```
* Crear evento (Create event)  
Call: _URL:PORT/evento_
```
HttpPost
Creates an event.
@param
    A JSON request body:
    {
        "param"       : "Base64EncodeString(xxxxy0z1-0000-zzz0-xyxy-10yy0xxy|1)",  A string in Base64 that represents an user session or id related to the user that creates the request.
        "nombre"      : "XXXXX",                                                   A string that represents the name related the event which we want to create.
        "descripcion" : "XXXXX",                                                   A string that represents the resume related to the event which we want to create. This field can be optional.
        "fechaInicio" : "YYYY-MM-DD HH:mm:ss",                                     A string that represents the start datetime related to the event which we want to create.
        "fechaFin"    : "YYYY-MM-DD HH:mm:ss"                                      A string that represents the end datetime related to the event which we want to create. This field can be optional.
    }
@return
    A JSON string:
    {
        "msg" : "OK - Base64EncodeString(event id)"
    }
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
```
* Modificar evento (Update event)  
Call: _URL:PORT/evento/:id_
```
HttpPut
Updates an event.
@param
    A request url parameter (an id in Base64 related to the event that we want to update).
@param
    A JSON request body (fields to update should be set with a value):
    {
        "param"       : "Base64EncodeString(xxxxy0z1-0000-zzz0-xyxy-10yy0xxy|1)",  A string in Base64 that represents an user session or id related to the user that creates the request.
        "nombre"      : "XXXXX",                                                   A string that represents the name related the event which we want to create.
        "descripcion" : "XXXXX",                                                   A string that represents the resume related to the event which we want to create.
        "fechaInicio" : "YYYY-MM-DD HH:mm:ss",                                     A string that represents the start datetime related to the event which we want to create.
        "fechaFin"    : "YYYY-MM-DD HH:mm:ss",                                     A string that represents the end datetime related to the event which we want to create.
        "activo"      : 0                                                          An integer that represents the status (1 for active and 0 for inactive) related to the event which we want to create.
    }
@return
    A JSON string:
    {
        "msg" : "OK - Base64EncodeString(event id)"
    }
@error
    A JSON string:
    {
        "msg" : "Error description"
    }
```
* Asociar evento a sucursal (Associate an event to a branch office)  
Call: _URL:PORT/evento/sucursal/:id_
```
HttpPut
Creates a relation between an event and a branch office.
@param
    A request url parameter (an id in Base64 related to the event that we want to associate to the branch office).
@param
    A JSON request body (fields to update should be set with a value):
    {
        "param"    : "Base64EncodeString(xxxxy0z1-0000-zzz0-xyxy-10yy0xxy|1)",  A string in Base64 that represents an user session or id related to the user that creates the request.
        "sucursal" : "XXXXX"                                                    An integer identifier that represents the branch office that we will associate to the event.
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