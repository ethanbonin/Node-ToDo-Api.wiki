Example Posting todo

Make sure to place your __X-AUTH__ token into a env variable

```
export TOKEN=‘INSERT YOUR X-AUTH TOKEN HERE THAT YOU GOT FROM CREATING/SIGNING IN’
```


**Request**
```
curl -H "X-auth: $TOKEN" -H "Content-Type: application/json" -X POST -d '{"text":"This is my awesome todo"}' -i https://evening-sea-37015.herokuapp.com/todos
```

**Response**
```
HTTP/1.1 200 OK
Server: Cowboy
Connection: keep-alive
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
Content-Length: 150
Etag: W/"96-XICMWTiAEx2ousY+vKPrq9jfmkM"
Date: Fri, 01 Sep 2017 15:35:00 GMT
Via: 1.1 vegur

{"__v":0,"text":"This is my awesome todo","_creator":"59a977bc7f73140011063f1f","_id":"59a97e247f73140011063f21","completedAt":null,"completed":false}%
```
