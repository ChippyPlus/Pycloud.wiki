# The storage/download Http Docs

pulls a file path `arg1` in the bucket `arg2` and returns it as the body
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
| arg1 | String | "info/animal/wolves.json" | the path to the file you want to download  |
| arg2 | String | "zoo_backend" | bucket name  |

### example

request

```
Authorization: Bearer SuperSecrectKey!
{
    "arg1": "info/animal/wolves.json"
    "arg2": "zoo_backend"
}
```

response

```
// The file contents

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