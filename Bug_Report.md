# Bug Report – User Management API

## Bug ID: BUG-API-01
**Title:** User created without email validation  
**Module:** User Management API  
**Environment:** QA / Postman  
**Severity:** High  
**Priority:** High  
**Status:** Open  

### Steps to Reproduce
1. Send POST request to `/users`
2. Provide request body without email
3. Send the request

### Expected Result
- API should return 400 Bad Request
- Validation error message should be shown

### Actual Result
- API returns 201 Created
- User is created without email

### Impact
Invalid user data stored in database

---

## Bug ID: BUG-API-02
**Title:** Duplicate email allowed during user creation  
**Severity:** Medium  
**Priority:** Medium  
**Status:** Open  

### Steps to Reproduce
1. Create user with an email
2. Create another user with same email

### Expected Result
- API should block duplicate email
- Error message should be returned

### Actual Result
- API allows duplicate email
