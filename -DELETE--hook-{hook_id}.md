This endpoint let's you delete an existing endpoint.

**Example**

*Example CURL webhook request*

```
curl -X DELETE 'http://localhost:8888/hook/20bf06f7-aa94-a3ec-89cd-7710f1e1fc83'
```

Each time you send a request, it is stored, and array of stored responses is returned.

*Example request response*

```
{
    "Message":"Endpoint 20bf06f7-aa94-a3ec-89cd-7710f1e1fc83 deleted."
}
```