**Endpoint**

/hook/delay/{seconds} - POST/GET

**Description**

This endpoint let's you return a delayed response after X seconds.

**Example**

*Request*

```
curl -X GET 'http://localhost:8888/hook/delay/2'
```

*Response*

```
{
    "Message":"Delayed response for 2 seconds."
}
```