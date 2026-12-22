# 04 — Database Access Security

## 1. Purpose

Document PostgreSQL network exposure and authentication controls.

## 2. Security Assessment

- Listening interfaces
- Listening port
- Network reachability
- Existing authentication rules

## 3. Network Access Control

- listen_addresses
- pg_hba.conf
- Allowed client networks
- Connection restrictions

## 4. Authentication

- SCRAM-SHA-256
- Password-based authentication
- Role and database restrictions

## 5. Access Control Validation

- Authorized connection
- Unauthorized source
- Invalid credentials
- Incorrect database or role

## 6. Configuration Review

For each change, document:

| Parameter | Initial value | Final value | Justification |
|---|---|---|---|
| Pending verification | | | |

## 7. Security Findings

_To be completed after practical verification._

## 8. Evidence

See `evidence/04-security/`.
