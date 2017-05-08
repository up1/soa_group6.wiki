## Get sharing statuses from a document (Except Owner)
**GET /documents/:id/shares**

response
```
[
{
    "id": 1,
    "name": "Developer",
    "shared": true"
},
{
    "id: 3,
    "name": "HR",
    "shared": false
}
]
```

## Share a document
**POST /documents/:id/shares**

request
```
{
    "departmentId": 3
}
```

response
- success
```
{
 "success":
 {
     "message": "This document has been shared to Human Resource department."
 }
}
```
- error - when document doesn't exist in database
```
{
 "error":
 {
     "message": "Unknown document."
 }
}
```
- error - when department doesn't exist in database
```
{
 "error":
 {
     "message": "Unknown department."
 }
}
```
- error - when both document and department don't exist in database
```
{
 "error":
 {  
     "message": "Unknown document and department."
 }
}
```
- error - when this department owns this document
```
{
 "error":
 {
     "message": "Human Resource department is a owner of this document."
 }
}
```
- error - when this document is already shared to department
```
{
 "error":
 {
     "message": "This document is already shared to Human Resource department."
 }
}
```

## Revoke sharing from a document
**DELETE /documents/:id/shares**

request
```
departmentId: 3
```

response
- success
```
{
 "success":
 {
      "message": "This document has been revoked from Human Resource department."
 }
}
```
- error - when document doesn't exist in database
```
{
 "error":
 {
      "message": "Unknown document."
 }
}
```
- error - when department doesn't exist in database
```
{
 "error":
 {
     "message": "Unknown department."
 }
}
```
- error - when both document and department don't exist in database
```
{
 "error":
 {
     "message": "Unknown document and department."
 }
}
```
- error - when department owns this document
```
{
 "error":
 {
     "message": Human Resource department is a owner of this document."
 }
}
```
- error - when this document isn't shared to any department
```
{
 "error":
 {
     "message": "This document is not shared to any department."
 }
}
```
- error - when this document isn't shared to selected department
```
{
 "error":
 {
     "message": "This document is not shared to Human Resource department."
 }
}
```
## Revoke all sharing from a document
**DELETE /documents/:id/shares/all

response
- success
```
{
 "success":
 {
      "message": "This document has been revoked from all department."
 }
}
```
- error - when document doesn't exist in database
```
{
 "error":
 {
      "message": "Unknown document."
 }
}
```

- error - when this document isn't shared to any department
```
{
 "error":
 {
     "message": "This document is not shared to any department."
 }
}
```