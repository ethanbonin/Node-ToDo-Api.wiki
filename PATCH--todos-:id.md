### Note: This particular end point is broken. Needs to be updated and fixed.
***

EXAMPLE

With patch, it will only update docs that already exist.







**REQUEST**
```
curl -H "X-auth: $TOKEN" -X PATCH -i -d '{"text":"Updated todo", "completed":true}' https://evening-sea-37015.herokuapp.com/todos/59a97e247f73140011063f21
```

**RESPONSE**
```
HTTP/1.1 200 OK
Server: Cowboy
Connection: keep-alive
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
Content-Length: 157
Etag: W/"9d-dbe5UFZfJ4ZX5tPB+dQBDPmIVRQ"
Date: Fri, 01 Sep 2017 15:55:21 GMT
Via: 1.1 vegur

{
    "todo": {
        "_id": "59a97e247f73140011063f21",
        "text": "Wasn't able to change",
        "_creator": "59a977bc7f73140011063f1f",
        "__v": 0,
        "completedAt": null,
        "completed": false
    }
}
```