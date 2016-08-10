#### Definition
`POST` https://appbrowzer.com/api/social_sign_up/{provider}

#### Providers
facebook
gplus

#### Parameters
```json
{
  "email":"example@gmail.com", 
  "access_token":"xKsduhfklsdfKGFHKdkjfjdf", 
  "role":"user"
}
```
#### Result Format

`200 Ok`
```json
{
  "user": {
    "id": 63,
    "email": "example@gmail.com",
    "role": "user",
    "authentication_token": "1zExg3ZxaxCJJVZykNzv",
    "name": "User name",
    "jid": "AB5637655260",
    "jid_password": "1768072052",
    "first_name": null,
    "last_name": null,
    "isEmailVerified": true
  },
  "message": "Login Successful"
}
```

---

`422 Unprocessable Entity`
```json
{
  "error": "Email not found!"
}
```