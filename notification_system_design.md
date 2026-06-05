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
# Stage 2
Database: PostgreSQL
```sql
CREATE TABLE users (
    user_id BIGINT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100)
);
CREATE TABLE notifications (
    notification_id BIGSERIAL PRIMARY KEY,
    user_id BIGINT,
    title VARCHAR(255),
    message TEXT,
    type VARCHAR(20),
    is_read BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);
```
Indexes:
* user_id
* created_at
Scaling:
* Table partitioning
* Read replicas
* Redis cache
```sql
INSERT INTO notifications(user_id,title,message,type)
VALUES(1024,'Placement Update','You have been shortlisted','PLACEMENT');
SELECT *
FROM notifications
WHERE user_id=1024
ORDER BY created_at DESC;
UPDATE notifications
SET is_read=TRUE
WHERE notification_id=1001;
DELETE FROM notifications
WHERE notification_id=1001;
```
POST /api/v1/notifications
GET /api/v1/notifications/users/{userId}
PUT /api/v1/notifications/{notificationId}/read
DELETE /api/v1/notifications/{notificationId}