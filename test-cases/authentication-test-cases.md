# Authentication API Test Cases

## Test Case 1 — Valid User Registration

**Test Case ID:** AUTH-001  
**Priority:** High  
**Type:** Positive

### Preconditions
The registration endpoint is available and the user does not already exist.

### Test Steps
1. Send a POST request to the registration endpoint.
2. Provide a valid email address.
3. Provide a valid password.
4. Submit the request.

### Expected Result
- Request is accepted.
- Appropriate success status code is returned.
- User account is created successfully.
- Response contains the expected user/account information.

---

## Test Case 2 — Registration With Existing Email

**Test Case ID:** AUTH-002  
**Priority:** High  
**Type:** Negative

### Test Steps
1. Send a registration request.
2. Use an email address that already exists.
3. Provide an otherwise valid password.
4. Submit the request.

### Expected Result
- Request is rejected.
- Appropriate error status code is returned.
- Response clearly indicates that the email/account already exists.
- A duplicate account is not created.

---

## Test Case 3 — Registration With Missing Required Field

**Test Case ID:** AUTH-003  
**Priority:** High  
**Type:** Negative

### Test Steps
1. Send a registration request.
2. Remove one required field from the request body.
3. Submit the request.

### Expected Result
- Request is rejected.
- Appropriate validation status code is returned.
- Response identifies the missing required field.
- No incomplete account is created.

---

## Test Case 4 — Login With Valid Credentials

**Test Case ID:** AUTH-004  
**Priority:** Critical  
**Type:** Positive

### Preconditions
A valid registered user exists.

### Test Steps
1. Send a POST request to the login endpoint.
2. Enter the registered email.
3. Enter the correct password.
4. Submit the request.

### Expected Result
- Login is successful.
- Appropriate success status code is returned.
- Authentication token is generated and returned.
- Token can be used for authenticated requests.

---

## Test Case 5 — Login With Invalid Password

**Test Case ID:** AUTH-005  
**Priority:** Critical  
**Type:** Negative

### Test Steps
1. Send a login request.
2. Enter a valid registered email.
3. Enter an incorrect password.
4. Submit the request.

### Expected Result
- Login is rejected.
- Appropriate authentication error status code is returned.
- No valid authentication token is issued.

---

## Test Case 6 — Login With Unregistered Email

**Test Case ID:** AUTH-006  
**Priority:** High  
**Type:** Negative

### Test Steps
1. Send a login request.
2. Enter an email that is not registered.
3. Enter a valid-format password.
4. Submit the request.

### Expected Result
- Login is rejected.
- Appropriate error status code is returned.
- No authentication token is issued.

---

## Test Case 7 — Login With Missing Credentials

**Test Case ID:** AUTH-007  
**Priority:** High  
**Type:** Negative

### Test Steps
1. Send a login request.
2. Remove the email or password from the request body.
3. Submit the request.

### Expected Result
- Request is rejected.
- Appropriate validation status code is returned.
- Response identifies the invalid or missing input.

---

## Test Case 8 — Access Protected Endpoint Without Token

**Test Case ID:** AUTH-008  
**Priority:** Critical  
**Type:** Negative

### Test Steps
1. Select an endpoint that requires authentication.
2. Do not provide an authentication token.
3. Send the request.

### Expected Result
- Request is rejected.
- Unauthorized status code is returned.
- Protected data is not exposed.

---

## Test Case 9 — Access Protected Endpoint With Valid Token

**Test Case ID:** AUTH-009  
**Priority:** Critical  
**Type:** Positive

### Preconditions
A valid authentication token has been generated.

### Test Steps
1. Add the valid token to the request authorization header.
2. Send a request to the protected endpoint.

### Expected Result
- Request is accepted.
- Appropriate success status code is returned.
- Authorized data is returned.

---

## Test Case 10 — Access Protected Endpoint With Invalid Token

**Test Case ID:** AUTH-010  
**Priority:** Critical  
**Type:** Negative

### Test Steps
1. Add an invalid or modified token to the authorization header.
2. Send a request to the protected endpoint.

### Expected Result
- Request is rejected.
- Appropriate unauthorized status code is returned.
- Protected data is not exposed.

---

## Test Case 11 — Logout

**Test Case ID:** AUTH-011  
**Priority:** Medium  
**Type:** Positive

### Preconditions
The user is authenticated.

### Test Steps
1. Send a logout request using the valid authentication token.
2. Submit the request.

### Expected Result
- Logout request is processed successfully.
- Authentication session/token is invalidated where supported.
- Previously authenticated access is no longer permitted where applicable.

---

## Test Case 12 — Invalid Request Method

**Test Case ID:** AUTH-012  
**Priority:** Medium  
**Type:** Negative

### Test Steps
1. Send a request to an authentication endpoint using an unsupported HTTP method.
2. Submit the request.

### Expected Result
- Request is rejected.
- Appropriate HTTP status code is returned.
- API returns a meaningful error response.

---

## Test Case 13 — Response Content-Type Validation

**Test Case ID:** AUTH-013  
**Priority:** Medium  
**Type:** Functional

### Test Steps
1. Send a valid authentication request.
2. Inspect the response headers.

### Expected Result
- Response contains the expected Content-Type.
- Response body follows the documented API format.

---

## Test Case 14 — Response Time Validation

**Test Case ID:** AUTH-014  
**Priority:** Medium  
**Type:** Non-Functional

### Test Steps
1. Send a valid authentication request.
2. Observe the API response time.
3. Compare the response time against the expected performance threshold.

### Expected Result
- API responds within the defined acceptable response time.
