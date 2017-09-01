If you are logged out, you can sign back in with your account to retrieve another token. 

Request
```
curl -H "Content-Type: application/json" -X POST -d '{"email":"bleh@gmail.com","password":"abc123"}' -i https://evening-sea-37015.herokuapp.com/users/login
```


Response
```
HTTP/1.1 200 OK
Server: Cowboy
Connection: keep-alive
X-Powered-By: Express
X-Auth: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI1OWE5NzUxYTdmNzMxNDAwMTEwNjNmMWQiLCJhY2Nlc3MiOiJhdXRoIiwiaWF0IjoxNTA0Mjc3Nzg2fQ.sSydegkvycoByHJw6wXRXpRmTC6fsPmjo-DOil8D_tI
Content-Type: application/json; charset=utf-8
Content-Length: 59
Etag: W/"3b-kiwern57kvCaeoRqbV4OvDYdImw"
Date: Fri, 01 Sep 2017 14:56:26 GMT
Via: 1.1 vegur

{"_id":"59a9751a7f73140011063f1d","email":"bleh@gmail.com"}%
```


__Make sure to track that token to post and get todos!__