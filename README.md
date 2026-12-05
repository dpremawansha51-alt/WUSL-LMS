# Wayamba University of Sri Lanka (WUSL) — High-Security Unified LMS

A hardened, full-stack Learning Management System tailored for **Wayamba University of Sri Lanka** across all 3 premises (**Kuliyapitiya**, **Makandura**, **Labuyaya**) and all 6 faculties.

## Core Features
- **Hardened Zero-Trust Security**:
  - Salted `scrypt` password & 6-digit Step-Up Security PIN hashing (`crypto.timingSafeEqual`)
  - HMAC-SHA256 signed `HttpOnly; SameSite=Strict` session cookies backed by revocable server-side sessions
  - Mandatory `X-CSRF-Token` validation on all mutating requests
  - Strict `Content-Security-Policy`, `X-Frame-Options: DENY`, prototype-pollution guards, input sanitization, and parameterized SQLite queries
  - Brute-force protection (5 failed attempts triggers 15-minute account lockout)
  - Tamper-evident SHA-256 hash-chained `audit_logs`
- **Exclusive 3-Lecturer Governance Council**:
  - Enforced at both the **SQLite database trigger level** and **Express RBAC middleware**:
    - **Seat 1 (Chief Admin Lecturer)**: Full change/approval/allowance/seat-rotation/unlock authority
    - **Seat 2 & Seat 3 (2 Assistant Lecturers)**: Approval, endorsement, and allowance management with 6-digit PIN verification
  - No 4th user can hold Admin or Assistant governance privileges.
- **WUSL Official GPA Calculator & Honours Planner**:
  - Uses the Wayamba University 4.00 grading scale (`A+` 4.00 down to `F` 0.00)
  - Calculates SGPA, Official CGPA, What-If Projected CGPA, and Degree Classifications (`First Class ≥ 3.70`, `Second Upper 3.30–3.69`, `Second Lower 3.00–3.29`, `Pass 2.00–2.99`)
  - One-click sync of lecturer-approved LMS course grades
- **Wayamba University Branding & Glassmorphic UI**:
  - Animated Royal Maroon & Gold Aurora background with 3 switchable themes (`Royal Maroon`, `Makandura Emerald`, `Academic Pearl`)

## Running the LMS

```powershell
# Run security test suite
npm.cmd run test:security

# Build frontend & start production server on http://localhost:4000
npm.cmd run build
npm.cmd start
```

## Seeded Test Accounts
| Role | Username | Password | 6-Digit Security PIN |
| :--- | :--- | :--- | :--- |
| Seat 1: Chief Admin Lecturer | `WUSL-ADM-01` | `Wusl@Admin#2026!` | `482910` |
| Seat 2: Assistant Lecturer #1 | `WUSL-AST-01` | `Wusl@Asst1#2026!` | `193847` |
| Seat 3: Assistant Lecturer #2 | `WUSL-AST-02` | `Wusl@Asst2#2026!` | `736291` |
| Regular Lecturer (Propose Only) | `WUSL-LEC-04` | `Wusl@Lec#2026!` | — |
| Student (Applied Sciences) | `212045` | `Student@212045!` | — |
