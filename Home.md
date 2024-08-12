**HookScheduler** is a powerful tool for scheduling and automating web hook calls based on a defined timetable. 

With its user-friendly interface, you can easily set up recurring tasks, ensuring reliable communication between your applications and services with minimal effort.

## Schedule a request with a custom payload at a specific time.

```bash
curl -X POST http://hookscheduler.casply.com/api/tasks \
-H "Authorization: Bearer <your-api-token>" \
-H "Content-Type: application/json" \
-d '{
  "name": "user-id-1-tasks",
  "type": "HTTP",
  "url": "https://your-website.com/api/webhook-url",
  "method": "POST",
  "data": {
    "key": "value"
  },
  "headers": {
    "Authorization": "Bearer your-access-token",
    "Content-Type": "application/json"
  },
  "timezone": "America/New_York",
  "schedule": [ "О ****" ], // Example: every hour
}'
```

You can update the schedule using the same task name.

## Clean a schedule for the specific name.

```
curl -X DELETE http://hookscheduler.casply.com/api/tasks/{TASK_NAME} \
-H "Authorization: Bearer <your-api-token>" \
-H "Content-Type: application/json"
```
