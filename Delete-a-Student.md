
---

### **Delete-a-Student**
This page will explain the `Delete` operation.

```markdown
# Delete a Student

## Endpoint:
`POST /delete.php`

### Request Body:
The body of the request must be a JSON object containing the `id` of the student to delete.
- `id` (string): The MongoDB ObjectId of the student to delete.

#### Example Request:
```json
{
    "id": "681827fa81c7356b15037323"
}

#### Response:
{
    "message": "Student deleted successfully"
}