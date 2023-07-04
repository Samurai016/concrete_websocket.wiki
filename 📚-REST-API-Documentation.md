Take control of your WebSocket servers effortlessly with the Concrete Websocket REST API. Here's what you can do:   
* ✨ **Start/Stop/Restart servers**  
* 📊 **Check server status**

Level up your WebSocket infrastructure and unlock new possibilities. Let the Concrete Websocket REST API empower your development journey!

📚🔨 This wiki is crafted from the API [Swagger documentation](https://github.com/Samurai016/concrete_websocket/blob/master/docs/api.yaml)

## 🌐 Endpoints

### ![GET](https://img.shields.io/static/v1?label=%20&message=GET&color=187bdf&style=flat-square) /concrete_websocket/api

**Summary:**

📋 Retrieve all servers

**Parameters:**

- `pwd` (query, optional): 🔒 Password for authentication (mandatory if `X-Websocket-Password` is not set).
- `X-Websocket-Password` (header, optional): 🔒 Password for authentication (mandatory if `pwd` is not set).

**Responses:**

- `200`: ✅ Request success
  - Content-Type: application/json
  - Schema: Array of [Server 🔗](#server)
  - Schema example:
    ```json
    [
        {
            "id": 1,
            "port": 8080,
            "pid": 23849,
            "class": "/to/application/websocket/ExampleWebsocketServer.php",
            "status": "off"
        }
    ]
    ```
- `401`: 🚫 Access denied due to insufficient permissions
    - Content-Type: application/json
    - [Schema 🔗](#error)
- `403`: 🚫 Access denied due to missing authentication parameter.parameter.
    - Content-Type: application/json
    - [Schema 🔗](#error)
- `500`: ⚠️ An internal server error occurred.
    - Content-Type: application/json
    - [Schema 🔗](#error)

### ![GET](https://img.shields.io/static/v1?label=%20&message=GET&color=187bdf&style=flat-square) /concrete_websocket/api/{id}

**Summary:**

🔍 Retrieve the server the specified ID (status included)

**Parameters:**

- `id` (path, required): 🆔 The ID of the server.
- `pwd` (query, optional): 🔒 Password for authentication (mandatory if `X-Websocket-Password` is not set).
- `X-Websocket-Password` (header, optional): 🔒 Password for authentication (mandatory if `pwd` is not set).

**Responses:**

- `200`: ✅ Request success
  - Content-Type: application/json
  - [Schema 🔗](#server)
- `401`: 🚫 Access denied due to insufficient permissions
    - Content-Type: application/json
    - [Schema 🔗](#error)
- `403`: 🚫 Access denied due to missing authentication parameter.parameter.
    - Content-Type: application/json
    - [Schema 🔗](#error)
- `500`: ⚠️ An internal server error occurred.
    - Content-Type: application/json
    - [Schema 🔗](#error)

### ![GET](https://img.shields.io/static/v1?label=%20&message=GET&color=187bdf&style=flat-square) /concrete_websocket/api/start/{id}

**Summary:**

🚀 Start the server with the specified ID

**Parameters:**

- `id` (path, required): 🆔 The ID of the server.
- `pwd` (query, optional): 🔒 Password for authentication (mandatory if `X-Websocket-Password` is not set).
- `X-Websocket-Password` (header, optional): 🔒 Password for authentication (mandatory if `pwd` is not set).

**Responses:**

- `200`: ✅ Request success
  - Content-Type: application/json
  - [Schema 🔗](#server)
- `401`: 🚫 Access denied due to insufficient permissions
    - Content-Type: application/json
    - [Schema 🔗](#error)
- `403`: 🚫 Access denied due to missing authentication parameter.parameter.
    - Content-Type: application/json
    - [Schema 🔗](#error)
- `500`: ⚠️ An internal server error occurred.
    - Content-Type: application/json
    - [Schema 🔗](#error)

### ![GET](https://img.shields.io/static/v1?label=%20&message=GET&color=187bdf&style=flat-square) /concrete_websocket/api/stop/{id}

**Summary:**

⛔ Stop the server with the specified id

**Parameters:**

- `id` (path, required): 🆔 The ID of the server.
- `pwd` (query, optional): 🔒 Password for authentication (mandatory if `X-Websocket-Password` is not set).
- `X-Websocket-Password` (header, optional): 🔒 Password for authentication (mandatory if `pwd` is not set).

**Responses:**

- `200`: ✅ Request success
  - Content-Type: application/json
  - [Schema 🔗](#server)
- `401`: 🚫 Access denied due to insufficient permissions
    - Content-Type: application/json
    - [Schema 🔗](#error)
- `403`: 🚫 Access denied due to missing authentication parameter.parameter.
    - Content-Type: application/json
    - [Schema 🔗](#error)
- `500`: ⚠️ An internal server error occurred.
    - Content-Type: application/json
    - [Schema 🔗](#error)


### ![GET](https://img.shields.io/static/v1?label=%20&message=GET&color=187bdf&style=flat-square) /concrete_websocket/api/restart/{id}

**Summary:**

🔄 Restart the server with the specified id

**Parameters:**

- `id` (path, required): 🆔 The ID of the server.
- `pwd` (query, optional): 🔒 Password for authentication (mandatory if `X-Websocket-Password` is not set).
- `X-Websocket-Password` (header, optional): 🔒 Password for authentication (mandatory if `pwd` is not set).

**Responses:**

- `200`: ✅ Request success
  - Content-Type: application/json
  - [Schema 🔗](#server)
- `401`: 🚫 Access denied due to insufficient permissions
    - Content-Type: application/json
    - [Schema 🔗](#error)
- `403`: 🚫 Access denied due to missing authentication parameter.parameter.
    - Content-Type: application/json
    - [Schema 🔗](#error)
- `500`: ⚠️ An internal server error occurred.
    - Content-Type: application/json
    - [Schema 🔗](#error)

## 🧩 Schemas

### Server

| Field | Type | Description | Note |  
|--|--|--|--|
| `id`   | integer | 🆔 The ID of the server | |  
| `port` | integer | 🔌 The port number on which the server will listen. | minimum: 1024<br/>maximum: 65535 |  
| `pid` | integer | 🔄 The PID (process ID) of the running process. | | 
| `class` | string | 🌐 The path of the server class. | | 
| `status` | string | 📊 The status of the process. | enum: [`off`, `on`] | 

``` json
{
    "id": 1,
    "port": 8080,
    "pid": 23849,
    "class": "/to/application/websocket/ExampleWebsocketServer.php",
    "status": "off"
}
```

### Error

| Field | Type | Description | Note |  
|--|--|--|--|
| `error`   | boolean | ❌ Indicates if an error occurred or not. | |  
| `errors` | array[string] | 📜 An array of error messages. |  

``` json
{
  "error": true,
  "errors": [
    "You are not authorized to access this resource."
  ]
}
```