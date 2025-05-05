
---

### **Update-a-Student**
This page will explain the `Update` operation.

```markdown
# Update a Student

## Endpoint:
`POST /update.php`

### Request Body:
The body of the request must be a JSON object containing the following fields:
- `id` (string): The MongoDB ObjectId of the student to update.
- `name` (string): The updated name of the student.
- `age` (integer): The updated age of the student.
- `course` (string): The updated course the student is enrolled in.

#### Example Request:
```json
{
    "id": "68182b6184749e0c8b0be9a2",
    "name": "Sean Zebedee Clavio",
    "age": 21,
    "course": "Software Engineering"
}


#### Response:
{
    "status": "success",
    "modifiedCount": 1
}

