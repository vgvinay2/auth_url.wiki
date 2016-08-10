#### Definition
`POST` https://localhost:3000/api/users

#### user
facebook
gplus

#### Parameters
```json
{
  "email":"example@gmail.com", 
  "password":"GFHKdkjfjdf", 
  "name":"user"
}
```
#### Result Format

`200 Ok`
```json
{
  "user": {
    "name": "user",
    "email": "user@gmail.com",
    "password": "*********",
    "api_token": "1zExg3ZxaxCJJVZykNzv",
     },
  "message": "Signup Successful"
}
```

---

`422 Unprocessable Entity`
```json
{
  "error": "Email and password cant blank!"
}
```