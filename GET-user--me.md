Example


**Request**
```
curl -H "X-auth: $TOKEN" -X GET -i https://evening-sea-37015.herokuapp.com/users/me
```


**Response**
```
HTTP/1.1 200 OK
Server: Cowboy
Connection: keep-alive
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
Content-Length: 60
Etag: W/"3c-F64IL1gY0qS3ptRhyEi31/zNOuc"
Date: Fri, 01 Sep 2017 15:45:18 GMT
Via: 1.1 vegur

{"_id":"59a977bc7f73140011063f1f","email":"bleh@gmadil.com"}%
```