# The crypt/passcode Http Docs
Uses **md5** to encrypt the message - `arg1` with your own passcode - `arg2`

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
| arg1 | String | "The british are coming" | The message to encrypt |
| arg2 | String | "UltraMagicalPassword" | Your *super private passcode* |


### example

request

```
Authorization: Bearer SuperSecrectKey!
{
    "arg1": "The british are coming",
    "arg2": "UltraMagicalPassword"
}
```

response

```
{
    "message": "gAAAAABmfX3outWMljlSZUqTn-LIpkfvL9D40QxM-zYDxn6FZNDC3LxCut4OsgMPjBFYKd5Q5r-lIlvphfQzqMdT2kdwMkXKzL4Z0NQ85ovqJYzOnHvrY7s="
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