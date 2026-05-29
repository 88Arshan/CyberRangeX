# JWT Token Analysis

## Description

During authentication testing, a JWT token was identified within the Authorization header.

The token was extracted and decoded using JWT.io.

---

## Observation

The payload exposed user-related information including:

- User ID
- Email Address
- Account Status
- Role Information

Example:

```json
{
  "id": 24,
  "email": "user@example.com",
  "role": "customer"
}
```

## Risk

JWT payloads are Base64 encoded, not encrypted.

Sensitive information should not be stored inside JWT payloads unless necessary.

## Recommendation

- Avoid storing sensitive information inside JWT payloads.
- Implement token expiration.
- Validate signatures properly.
- Follow secure JWT handling practices.

## Evidence

See:

- 05-jwt-analysis.png