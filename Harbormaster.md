# Harbormaster API documentation
---
## /system/health/alive
### GET /system/health/alive
An endpoint to perform a liveness check on this server. It verifies the Hapi server is running.
**200 response**
```json
{}
```
## /system/health/ready
### GET /system/health/ready
An endpoint to perform readiness test to verify if this server is ready to receive traffic. Checks if a database connection can be established.
**200 response**
```json
{}
```