Task 13 – Secure API Testing & Authorization Validation

Tool Used:
- curl (Kali Linux)

API Tested:
- jsonplaceholder.typicode.com

Tests Performed:
- Authentication testing
- Authorization testing (ID manipulation)
- Input validation
- Rate limiting

Findings:
- API allows access without authentication
- Broken Object Level Authorization (BOLA)
- Improper input validation
- No rate limiting

OWASP API Risks:
- API1: Broken Object Level Authorization
- API2: Broken Authentication
- API4: Lack of Rate Limiting
- API8: Injection
