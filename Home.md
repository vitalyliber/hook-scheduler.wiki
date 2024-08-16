**HookScheduler** is a powerful tool for scheduling and automating webhook calls based on a defined timetable. 

With its user-friendly interface, you can easily set up recurring tasks, ensuring reliable communication between your applications and services with minimal effort.

## Schedule a request with a custom payload at a specific time.

```bash
curl -X POST http://hookscheduler.casply.com/api/tasks \
-H "Authorization: Bearer <your-api-token>" \
-H "Content-Type: application/json" \
-d '{
  "name": "user-id-1-tasks",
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
  "schedule": [ 
    {
      cron: "О ****",
      data: {
       "key": "value"
      }
    }
  ], // Example: every hour
}'
```

You can update the schedule using the same task name.

## Clean a schedule for the specific name.

```
curl -X DELETE http://hookscheduler.casply.com/api/tasks/{TASK_NAME} \
-H "Authorization: Bearer <your-api-token>" \
-H "Content-Type: application/json"
```

## UI

### New task
<img width="1237" alt="Screenshot 2024-08-12 at 11 03 46" src="https://github.com/user-attachments/assets/4a94464c-7449-40c7-8804-ff0fefc675ae">

### Tasks list
<img width="1418" alt="Screenshot 2024-08-12 at 11 06 26" src="https://github.com/user-attachments/assets/e1542161-0750-4253-a231-57459972997a">

## Database

### Apps Table
```js
{
  name: string,
  user_id: BigInt,
  created_at: Time,
  updated_at: Time
}
```

### Tasks Table
```js
{
  app_id: BigInt,
  name: string,
  url: string,
  method: string,
  data: JSONB,
  headers: JSONB,
  timezone: string,
  schedule: JSONB, // default: []
  created_at: Time,
  updated_at: Time
}
```

Unique constraint: app_id + task name

The composition task name will be the "{app_id}_${task_name}".

## Client App API.

The client uses the [Auf](https://auf.casply.com) authorization app.

Headers:

```js
{
 "Authorization: Bearer <auf-api-token>"
}
```

### Create a new App.

```js
// POST

// /api/apps

{
  name: String,
}
```

### Get the App token.

```js
// GET

// /api/apps/app_id/token

{
  token: String,
}
```

Generate a token on the flight using JWT.

### List of Apps.

```js
// GET

// /api/apps

// All fields from the **Apps table**
```

### List of scheduled tasks.

```js
// GET

// /api/tasks/app_id

// All fields from the **tasks table**
```

### Run the scheduled task right now.

```js
// POST

// /api/tasks/task_id
```