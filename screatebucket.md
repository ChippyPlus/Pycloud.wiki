# The storage/createbucket Http Docs

creates a bucket with the name `arg1` on the server 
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
| arg1 | String | "zoo_backend" | The message to encrypt  |

### example

request

```
Authorization: Bearer SuperSecrectKey!
{
    "arg1": "zoo_backend",
}
```

response

```
{
    "message": "Bucket created"

}
201
```

---

## Http Errors

---

| status | trigger                      |
|--------|------------------------------|
| 201    | a successful operation       |
| 400    | a missing header or argument |
| 401    | a user being unauthorized    |