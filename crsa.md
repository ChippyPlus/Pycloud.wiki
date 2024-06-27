# The crypt/rsa Http Docs

Uses RSA to encrypt a message - `arg1`

---------

## Http request format

----

### headers

| name          | type   | example  | description                                  |
|---------------|--------|----------|----------------------------------------------|
| Authorization | String | myAuthID | This is just for authenticating your request |

### body

| name | type         | example | description                       |
|------|--------------|---------|-----------------------------------|
| arg1 | String | "The british are coming" | The message to encrypt  |

### example

request

```
Authorization: Bearer SuperSecrectKey!
{
    "arg1": "The british are coming",
}
```

response

```
{
    "message": "\\x04\\x8f.^\\x8a~\\x92\\xc6p\\xc9\\xfd\\xd5\\xcb\\xc1\\x01\\xdbf\\xe4\\x00Z\\xfb\\xcd\\x1dS\\xba\\xa33\\xe8\\xeb\\xe0\\x87\\xa7\\xc2\\x17\\xc0\\x04\\xed\"1B\\xdc\\xdf\\xbc\\x90\\xa3\\xe3\\x95\\xd5\\xf8l\\xe9t\\xe2\\xc0Zu\\x08\\rRxa\\x11\\xfe\\x8c'"

}
200
```

---

## Http Errors

---

| status | trigger                      |
|--------|------------------------------|
| 200    | a successful operation       |
| 400    | a missing header or argument |
| 401    | a user being unauthorized    |