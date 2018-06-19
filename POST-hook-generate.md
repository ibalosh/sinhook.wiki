This endpoint allows you to create webhook endpoint that you can use individually for testing.
You can generate any number of webhook request URLs.

**Example**

*CURL webhook request*

```
curl -X POST 'http://localhost:8888/hook/generate'
```

*Request response*

```
{
    "Message":"New webhook endopint created.",
    "HookUrl":"http://localhost:8888/hook/20bf06f7-aa94-a3ec-89cd-7710f1e1fc83"
}
```

**Querystring parameters**

* name={endpoint_name} - allows you to create endpoint with specific name

*CURL webhook request*

```
curl -X POST 'http://localhost:8888/hook/generate?name=test'
```

