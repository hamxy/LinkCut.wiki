# User Stories

This page contains the user stories for the **LinkCut** project. These stories help to understand the project's requirements and features from a user's perspective. Each story is accompanied by acceptance criteria to ensure the functionality meets expectations.

---

## 📌 MVP User Stories

### 1. Shortening a URL as an Unregistered User
**As an unregistered user, I want to shorten a URL without registering so that I can quickly share it.**

#### Acceptance Criteria:
- A form for shortening URLs is available without requiring login or registration.
- Upon entering a valid URL, the user receives a shortened URL.
- The shortened URL is displayed to the user in the browser.

---

### 2. Automatic Expiration for Unregistered Users
**As an unregistered user, I want my shortened URLs to expire after 3 months so that I don’t need to manage their availability.**

#### Acceptance Criteria:
- Unregistered users cannot set custom expiration dates.
- URLs automatically expire and are removed from the system after 3 months.

---

### 3. Preventing Spam and Abuse
**As the system, I want to limit the number of shortened URLs to 5 per hour for unregistered users to prevent spam and abuse.**

#### Acceptance Criteria:
- The system tracks the number of URLs created based on the user's IP address.
- If the limit is exceeded, the user receives a message explaining the restriction.

---

### 4. Verifying URL Safety
**As the system, I want to validate URLs to ensure they are safe before shortening so that users are protected from malicious websites.**

#### Acceptance Criteria:
- Each URL is checked using the Google Safe Browsing API before being shortened.
- If the URL is deemed unsafe, the user receives a message informing them of the issue.

---

## 🚀 Future User Stories
Once the MVP is complete, additional features will be introduced:
- Authentication and registration for users.
- Custom expiration dates for registered users.
- Link management dashboard for registered users.
- Admin tools for monitoring and managing URLs.

---

## 💡 Notes
- Each story has been designed to ensure a smooth user experience and adherence to security best practices.
- Stories will evolve as the project progresses, particularly in post-MVP iterations.

---
[Back to Home](./Home)