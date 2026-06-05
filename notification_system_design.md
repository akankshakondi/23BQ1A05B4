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


#STAGE3:
validating the given query
given :

select * from notifications
where studentId=1042 AND is_read=false
ORDER_BY createdAt DESC;

yes,logically the above Query is correct,the query fetches the notifications that are unread in order of latest first

It is slow because no any particular indexing the queries searches all the data in the given database and stores the unread data and then it displays in sorted order high time complexity around of 0(n log n),so it is slow

solution i think:
create INDEX i on notifications(studentID, isRead, createdAt DESC);
Filters studentID,isRead,sorts by createdAt so need of sorting,only a complextiy of 0(n) saves some time

Indexing:
Indexing gives output correct,but not a good idea it increases the cost for storing them and Insertions,deletions,updations can be slower compared to before,it is not a good idea i will explain the conseques to my team mate who proposed this idea.
Another possible Query:

select id, message, createdAt
from notifications
WHERE studentID = 1042
AND isRead = false
ORDER BY createdAt DESC;

better compared to first

Query to get students who got the placement notification last week i.e last 7 days:

select DISTINCT studentID from notifications where notificationType = 'placement' AND createdAt >= NOW() - INTERVAL 7 DAY;

we use distinct to avoid getting same student more than one and to specify condition we used where type must be placement and createdAt >= NOW() - INTERVAL 7 DAY, is used to get the details from now within a span of 1 week, we not mention it we will get all students who got placement notifications.