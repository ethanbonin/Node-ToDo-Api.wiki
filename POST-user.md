```POST /users/```
Example:
The body must contain a correctly formatted Email and a password that must be 6 characters in length

```
{
	"email":"ethan@example.com",
	"password": "abc123"
}
```

It will return a response with: 

```
{
    "_id": "59a8300fcc135c001163057c",
    "email": "etha2n@example.com"
}
```
and a header token value __that you need to do anything___
```
x-auth : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI1OWE4MzAwZmNjMTM1YzAwMTE2MzA1N2MiLCJhY2Nlc3MiOiJhdXRoIiwiaWF0IjoxNTA0MTk0NTc1fQ.WI026-Z7itt6bGhxTOPnAF7bMNOMTo9QqCfHuLsWQuM
```

---------------------

Test it out yourself

__Request__
```
curl -H "Content-Type: application/json" -X POST -d '{"email":"WRITE_AN_EMAIL_HERE","password":"abc123"}' -i https://evening-sea-37015.herokuapp.com/users
```



__Response__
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
