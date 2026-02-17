# API Authorization & Authentication 
## 1. Authorization
**Authorization** = what you are allowed to do.
After the system knows who you are, it checks:

* Can you **view** the data?
* Can you **edit** the data?
* Can you **delete** the data?

---

## 2. API Key Authorization

**API Key** = secret key given by API owner to identify authorized applications.

**Purpose:**

* Prevent unauthorized use of the API.
* Track the number of requests (**Rate limiting**).
* Control which users can access which features.

**How to use:**

* Sent in **HTTP header** or **query parameter**.
* Easier than Basic Auth.
* Can assign **different permissions** to each key.
* **Risk:** if stolen, anyone can use the API.

**Example:**

```http
GET /data HTTP/1.1
Host: api.example.com
Authorization: yourAPIKey
```

---

## 3. Token-Based Authentication

* Uses a **token** instead of username/password for each request.
* Token is **temporary** and issued after successful login.
* Sent in **HTTP header** with each request.

**Example (JWT token):**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Bearer Token format:**

```http
Authorization: Bearer <token>
```

---

## 4. Basic Authentication

* Uses **username and password** for verification.
* Sent in **HTTP header**, **Base64 encoded**.

**Example header:**

```http
Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=
```

---

## 5. No Authentication

* No verification required.
* Anyone can use the API and request data.

---

## 6. Comparison Table

| Method               | How it works                 | Pros                        | Cons                               |
| -------------------- | ---------------------------- | --------------------------- | ---------------------------------- |
| No Auth              | No verification              | Very simple                 | Unsafe                             |
| Basic Auth           | Username & password Base64   | Simple                      | Sends sensitive info every request |
| API Key              | Unique key for each user/app | Easy to manage, flexible    | Key theft = full access            |
| Token-Based (Bearer) | Temporary token after login  | Secure, temporary, flexible | Token expires, needs refresh       |
