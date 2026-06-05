# STAGE 1

For the notification system, I will create APIs to send, view, update and delete notifications.

### Create Notification

POST /notifications

Request

```json
{
  "studentId": 1042,
  "title": "Placement Update",
  "message": "You are shortlisted",
  "type": "PLACEMENT"
}
```

Response

```json
{
  "notificationId": 1001,
  "success": true
}
```

### View Notifications

GET /notifications/1042

Response

```json
[
  {
    "notificationId": 1001,
    "title": "Placement Update",
    "message": "You are shortlisted",
    "isRead": false
  }
]
```

### Mark Notification as Read

PUT /notifications/1001/read

### Delete Notification

DELETE /notifications/1001

For real-time updates, I would use WebSocket because users can receive notifications instantly without refreshing the page.

```text
ws://localhost:8080/notifications
```

Notification Structure

```json
{
  "notificationId": 1001,
  "studentId": 1042,
  "title": "Placement Update",
  "message": "You are shortlisted",
  "type": "PLACEMENT",
  "isRead": false,
  "createdAt": "2026-06-05T09:00:00Z"
}
```

# STAGE 2

I have chosen PostgreSQL as the database because it is reliable and works well for large amounts of data.

Tables:

```sql
CREATE TABLE students(
 studentId BIGINT PRIMARY KEY,
 name VARCHAR(100),
 email VARCHAR(100)
);

CREATE TABLE notifications(
 notificationId BIGSERIAL PRIMARY KEY,
 studentId BIGINT,
 title VARCHAR(255),
 message TEXT,
 type VARCHAR(30),
 isRead BOOLEAN DEFAULT FALSE,
 createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

To improve performance, indexes can be created on studentId and createdAt since these fields will be used frequently while searching and sorting data.

```sql
CREATE INDEX idx_student ON notifications(studentId);

CREATE INDEX idx_created ON notifications(createdAt);
```

Sample Queries:

```sql
INSERT INTO notifications(studentId,title,message,type)
VALUES(1042,'Placement Update','You are shortlisted','PLACEMENT');

SELECT *
FROM notifications
WHERE studentId = 1042
ORDER BY createdAt DESC;

UPDATE notifications
SET isRead = TRUE
WHERE notificationId = 1001;

DELETE FROM notifications
WHERE notificationId = 1001;
```

For handling a large number of notifications, I would use indexing, partitioning, Redis caching and read replicas to improve performance.


# STAGE 3
Given Query:
```sql
SELECT *
FROM notifications
WHERE studentId = 1042
AND is_read = false
ORDER BY createdAt DESC;
```
The query is logically correct because it fetches all unread notifications of student 1042 and displays the latest notifications first.
However, the query may become slow when the notifications table contains a large amount of data. Without proper indexing, the database has to scan many rows before filtering and sorting the results.
To improve performance, I would create a composite index:
```sql
CREATE INDEX idx_notification
ON notifications(studentId, is_read, createdAt DESC);
```
This index helps in filtering records using studentId and is_read and also helps with sorting based on createdAt.
One drawback of indexing is that it requires additional storage space and can slightly slow down insert, update and delete operations because indexes must also be maintained.
An alternative query is:
```sql
SELECT notificationId, message, createdAt
FROM notifications
WHERE studentId = 1042
AND is_read = false
ORDER BY createdAt DESC;
```
This query is better because it retrieves only the required columns instead of fetching all columns.
Query to get students who received placement notifications during the last 7 days:
```sql
SELECT DISTINCT studentId
FROM notifications
WHERE type = 'PLACEMENT'
AND createdAt >= NOW() - INTERVAL '7 days';
```
DISTINCT is used to avoid duplicate student IDs. The condition on createdAt ensures that only notifications from the last 7 days are considered.