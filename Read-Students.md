
---

### **Read-Students**
This page will explain the `Read` operation, showing how to get all students.

```markdown
# Read Students

## Endpoint:
`GET /read.php`

### Response:
- **200 OK**: A list of all students in the database.

#### Example Response:
```json
[
    [
    {
        "_id": "681827fa81c7356b15037323",
        "name": null,
        "age": null,
        "course": null
    },
    {
        "_id": "68182b6184749e0c8b0be9a2",
        "name": "Sean Zebedee Clavio",
        "age": 21,
        "course": "Software Engineering"
    }
]
]
