EXAMPLE

This particular route will return **ALL** todos.


**REQUEST**
```
curl -H "X-auth: $TOKEN" -X GET -i https://evening-sea-37015.herokuapp.com/todos
```


**RESPONSE**
```
HTTP/1.1 200 OK
Server: Cowboy
Connection: keep-alive
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
Content-Length: 162
Etag: W/"a2-NwjhAOfXQHmj5yzg/dG2LLC4LpQ"
Date: Fri, 01 Sep 2017 15:47:49 GMT
Via: 1.1 vegur

{"todos":[{"_id":"59a97e247f73140011063f21","text":"This is my awesome todo","_creator":"59a977bc7f73140011063f1f","__v":0,"completedAt":null,"completed":false}]}%
```