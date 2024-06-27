# The storage/upload Http Docs
Uploads a file to a specified as the `key` 
---------

## Http request format

----

### headers

| name          | type   | example  | description                                  |
|---------------|--------|----------|----------------------------------------------|
| Authorization | String | myAuthID | This is just for authenticating your request |

### form-data

| name | type         | example | description                       |
|------|--------------|---------|-----------------------------------|
|key | String | "zoo_backend" | The bucket you want to upload the file to  |
|value| File | hippoRampageHistory.log | The file to upload|

### example

request

```
Authorization: Bearer SuperSecrectKey!

```
|key| value|
|-|-|
|zoo_backend|hippoRampageHistory.log|  

response

```
{
    "message": "Uploaded zoo_backend/hippoRampageHistory.log"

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

## warning
You can only upload 1 file at a time if using the **REST** API
