### To execute using curl

```bash
curl -H "Content-Type: application/json" -X POST -d '{"name":"josdem","email":"contact@josdem.io","subject":"Hello from Gmailer!", "message":"message", "template":"message.ftl","token":"userToken"}' 'http://localhost:8083/emailer/message'
```