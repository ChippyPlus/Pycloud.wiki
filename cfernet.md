# The crypt/fernet Http Docs

Uses fernet to encrypt a message - `arg1`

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
    "message": "gAAAAABmfXyI0nYLTE4SIVjfXsZbIMaR6AgXXXXqGEM-OTtbkZbKYjEmIq6-u0NgDku31k9GvJUHM6cWWAEXrUtmHbNESb7Vi_jfyymMcaLdbt0ladZ8U0o='"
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