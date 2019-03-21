## Errors

### Client Bad Request 

#### Response

```
Status: 400 Bad Request
```

```json=
{
  "message": "Invalid request header"
}
```

### Resource Not Found

#### Response

```json=
Status: 404 Not found 
Location: https://localhost/transaction/QXYDRDCFUFQJUCZXJXZKLCSSOLCWUSTJU9GEMITMHFPM9WYZGQXTENAYMCRX99ID9IAJNZICORHYA9999
```

```json
{
  "message": "Request Not Found"
}
```

### Error occurs when processing
#### Response
```json=
Status: 500 Internal Service Error 
```

```json
{
  "message": "Internal service error"
}
```