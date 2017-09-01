EXAMPLE

This will return just **ONE** todo with the ID of the todo that you specify. 
You'll need to specify your own ID once you know the todo you have created. 


**REQUEST**
```
curl -H "X-auth: $TOKEN" -X GET -i https://evening-sea-37015.herokuapp.com/todos/TODO_ID_HERE
```

**RESPONSE**
```
HTTP/1.1 200 OK
Server: Cowboy
Connection: keep-alive
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
Content-Length: 159
Etag: W/"9f-zkcbpUg69f4fz9Yd1UaHDwG7JWA"
Date: Fri, 01 Sep 2017 15:50:26 GMT
Via: 1.1 vegur

{
    "todo": {
        "_id": "59a97e247f73140011063f21",
        "text": "This is my awesome todo",
        "_creator": "59a977bc7f73140011063f1f",
        "__v": 0,
        "completedAt": null,
        "completed": false
    }
}
```