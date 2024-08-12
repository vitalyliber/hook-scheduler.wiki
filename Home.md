**HookScheduler** is a powerful tool for scheduling and automating web hook calls based on a defined timetable. 

With its user-friendly interface, you can easily set up recurring tasks, ensuring reliable communication between your applications and services with minimal effort.


## Schedule a request with a custom payload at a specific time.

```bash
curl -X POST http://hookscheduler.casply.com/api/create-job \
-H "Authorization: Bearer <your-api-token>" \
-H "Content-Type: application/json" \
-d '{
  "name": "My Webhook Job",
  "type": "HTTP",
  "url": "https://your-website.com/api/webhook-url",
  "method": "POST",
  "data": {
    "key": "value"
  },
  "headers": {
    "Authorization": "Bearer your-access-token",
    "Content-Type": "application/json"
  "schedule": [
    {
      "cron": "О ****", // Example: every hour
      "timezone": "America/New_York"
    }
  ],
}'
```

