## Health endpoint

https://fruitypedia.josdem.io/actuator/health

Expected output:

```json
{
  "status": "UP"
}
```

## Info endpoint

https://fruitypedia.josdem.io/actuator/info

Expected output:

```json
{
  "build": {
    "artifact": "fruitypedia-spring-boot",
    "name": "fruitypedia-spring-boot",
    "time": "${timeStamp}",
    "version": "${currentVersion}",
    "group": "com.josdem.fruitypedia"
  }
}
```

where:
- `${timeStamp}` is the building time
- `${version}` is the latest version

