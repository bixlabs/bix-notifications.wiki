

### Gets all notifications by user id

``` 
   GET /notifications/:userId 
```

PARAMETERS

| Type  | Name | Description | Required | Schema | 
| ----  | ---- | ------------| -------- | ------ |
| PathParameter | userId  | User id | true | string |

RESPONSES 

| HTTP Code | Description | Schema | 
| --------  | ----------- | -------|
| 200 | success  | [Array notifications](#array-notifications) |
| 404 | error | [Error 404 response](#error-404) |



### Updates a notification by id

``` 
   PUT /notifications/:notificationId 
```

PARAMETERS

| Type  | Name | Description | Required | Schema | 
| ----  | ---- | ------------| -------- | ------ |
| PathParameter | notificationId  | Notification id | true | String |

RESPONSES 

| HTTP Code | Description | Schema | 
| --------  | ----------- | -------|
| 200 | success  | [Notifications object](#notification-object) |
| 404 | error | [Error 404 response](#error-404) |



### Removes a notification by id

``` 
   DELETE /notifications/:notificationId 
```

PARAMETERS

| Type  | Name | Description | Required | Schema | 
| ----  | ---- | ------------| -------- | ------ |
| PathParameter | notificationId  | Notification id | true | String |

RESPONSES 

| HTTP Code | Description | Schema | 
| --------  | ----------- | -------|
| 204 | success  | No content |
| 404 | error | [Error 404 response](#error-404) |



### Sets all unread notifications as read

``` 
   POST /notifications/all-unread
```

PARAMETERS

| Type  | Name | Description | Required | Schema | 
| ----  | ---- | ------------| -------- | ------ |
| - | - |   -  | - | - |

RESPONSES 

| HTTP Code | Description | Schema | 
| --------  | ----------- | -------|
| 204 | success  | No content |
| 404 | error | [Error 404 response](#error-404) |



## Schemas
#### Array notifications
```JSON
[
 {
   "to": "...",
   "type": "...",
   "title": "...",
   "message": "...",
   "unread": true,
   "sent": true,
   "createdAt": "2017-03-07T09:00:00.000Z"
 }
]
```

#### Notification object
```JSON
 {
   "to": "...",
   "type": "...",
   "title": "...",
   "message": "...",
   "unread": false,
   "sent": true,
   "createdAt": "2017-03-07T09:00:00.000Z"
 }
```

#### Error 404
```JSON
{
 "error": {
  "code": 404,
  "message": "Not found"
 }
}
```
