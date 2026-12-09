# HTTP Communication Report

**Student:** Fruelan Floyd H. Gomez
**Course:** BSIT - 3rd Year
**Subject:** Web Systems and Technologies
**Week:** 02
**Activity:** HTTP Requests and Postman API Testing

## 1. Browser Developer Tools Inspection

| Information | Observation |
|---|---|
| Request URL | https://jsonplaceholder.typicode.com/todos/1 |
| Request Method | GET |
| HTTP Status Code | 200 OK |
| Protocol | HTTPS |
| Content-Type | application/json (verify in screenshot) |
| Request Duration | 527.65 ms |
| Response Header | Cache-Control: max-age=43200 |
| Request Headers | Verify from captured screenshot |

### Response Body

```json
{
  "userId": 1,
  "id": 1,
  "title": "delectus aut autem",
  "completed": false
}
```

### Browser Screenshots

![Browser Headers](screenshots/browser-headers.png)

![Browser Response](screenshots/browser-response.png)

![Browser Timing](screenshots/browser-timing.png)

## 2. API Testing Results

**Base URL:** https://jsonplaceholder.typicode.com

| No. | HTTP Method | API Endpoint | Purpose | Expected Status | Actual Status | Response Description |
|---|---|---|---|---|---|---|
| 1 | GET | /todos | Retrieve all tasks | 200 OK | VERIFY | Expected JSON array of tasks |
| 2 | GET | /todos/1 | Retrieve a single task | 200 OK | VERIFY | Expected single JSON task object |
| 3 | POST | /todos | Create a new task | 201 Created | 201 Created | Returned task ID 201 |
| 4 | PUT | /todos/1 | Replace task details | 200 OK | VERIFY | Expected updated task object |
| 5 | PATCH | /todos/1 | Update task status | 200 OK | VERIFY | Expected updated completion status |
| 6 | DELETE | /todos/1 | Delete a task | 200 OK | VERIFY | Expected empty JSON object |
| 7 | GET | /todos/99999 | Retrieve nonexistent task | 404 Not Found | VERIFY | Expected resource not found response |

## 3. HTTP Communication Questions

### What is the difference between GET and POST?

GET retrieves information from the server, while POST submits information for processing or creates a new resource.

### What is the difference between PUT and PATCH?

PUT replaces the complete resource representation, while PATCH modifies specific fields of an existing resource.

### What happens when a DELETE request is sent?

The client requests the removal of a resource from the server. In JSONPlaceholder, the deletion is simulated and is not permanently saved.

### What is the purpose of the Content-Type header?

The Content-Type header identifies the format of the HTTP message body. For example, application/json tells the receiving application that the body contains JSON data.

### Why is it important to interpret HTTP status codes?

HTTP status codes help developers determine whether a request was successful or encountered an error. They are useful for testing, debugging, and handling errors in web applications.

## 4. Postman API Testing Screenshots

### Request 1 - GET All Tasks
![GET All Tasks](screenshots/01-get-all-tasks.png)

### Request 2 - GET Single Task
![GET Single Task](screenshots/02-get-single-task.png)

### Request 3 - POST Create Task
![POST Create Task](screenshots/03-post-create-task.png)

### Request 4 - PUT Update Task
![PUT Update Task](screenshots/04-put-update-task.png)

### Request 5 - PATCH Update Task Status
![PATCH Update Task Status](screenshots/05-patch-update-task-status.png)

### Request 6 - DELETE Task
![DELETE Task](screenshots/06-delete-task.png)

### Request 7 - GET Nonexistent Task
![GET Nonexistent Task](screenshots/07-get-nonexistent-task.png)

## 5. Conclusion

This activity demonstrates how clients and servers communicate using HTTP requests and responses. Postman allows developers to test API operations and examine JSON responses, headers, and status codes. JSONPlaceholder simulates create, update, and delete operations without permanently modifying database records.

## Reference

Web Systems and Technologies - Week 02 Learning Module.
