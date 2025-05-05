# Create a Student

## Endpoint:
`POST /create.php`

### Request Body:
The body of the request must be a JSON object containing the following fields:
- `name` (string): The name of the student.
- `age` (integer): The age of the student.
- `course` (string): The course the student is enrolled in.

#### Example Request:
```json
{
    "name": "Sean Clavio",
    "age": 25,
    "course": "Computer Science"
}
