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
