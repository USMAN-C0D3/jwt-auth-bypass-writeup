# 🔐 Breaking JWT Authentication: From User to Admin

## 🎯 Objective

Demonstrate how misconfigured JWT implementations can lead to full authentication bypass and privilege escalation.

---

## 🧪 Target Scenario

A web application uses JWT for authentication but contains multiple security flaws:

* Weak secret key
* Improper signature validation
* Missing expiration checks

---

## ⚔️ Attack Techniques

### 1. Token Forgery (Privilege Escalation)

Modified payload:

```json
{
  "user": "attacker",
  "role": "admin"
}
```

Result:
➡️ Gained admin access

---

### 2. alg:none Attack

Changed algorithm to `none` and removed signature.

Result:
➡️ Authentication bypass without secret

---

### 3. Weak Secret Brute Force

Used wordlist attack to recover signing key.

Result:
➡️ Generated valid admin tokens

---

## 💥 Impact

These vulnerabilities can lead to:

* Full account takeover
* Unauthorized admin access
* Complete authentication bypass

---

## 🛡️ Mitigation

* Enforce strong secrets
* Disable `alg:none`
* Validate token signature strictly
* Enforce expiration checks

---

## 🧠 Key Takeaway

JWT is secure only if implemented correctly.
Misconfigurations turn it into a critical attack vector.

---

## 👨‍💻 Author

Usman Soni
