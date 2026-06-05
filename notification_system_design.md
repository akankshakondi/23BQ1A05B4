# Stage 1

### POST /api/v1/notifications
Request
```json
{
  "userId": 1024,
  "title": "Placement Update",
  "message": "You have been shortlisted",
  "type": "PLACEMENT"
}
```
Response
```json
{
  "success": true,
  "notificationId": 1001
}
```
### GET /api/v1/notifications/users/{userId}
Response
```json
{
  "notifications": [
    {
      "notificationId": 1001,
      "title": "Placement Update",
      "message": "You have been shortlisted",
      "type": "PLACEMENT",
      "isRead": false
    }
  ]
}
```
### PUT /api/v1/notifications/{notificationId}/read
Request
```json
{
  "isRead": true
}
```
Response
```json
{
  "success": true
}
```
### DELETE /api/v1/notifications/{notificationId}
Response
```json
{
  "success": true
}
```
### WebSocket

```text
ws://localhost:8080/ws/notifications
```
### Schema
```json
{
  "notificationId": 1001,
  "userId": 1024,
  "title": "Placement Update",
  "message": "You have been shortlisted",
  "type": "PLACEMENT",
  "isRead": false,
  "createdAt": "2026-06-05T09:00:00Z"
}
```