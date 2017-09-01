This end point signs people out

EXAMPLE

**REQUEST**
```
curl -H "X-auth: $TOKEN" -X DELETE -i https://evening-sea-37015.herokuapp.com/users/me/token
```


**RESPONSE**
```
HTTP/1.1 401 Unauthorized
Server: Cowboy
Connection: keep-alive
X-Powered-By: Express
Date: Fri, 01 Sep 2017 16:01:57 GMT
Content-Length: 0
Via: 1.1 vegur
```