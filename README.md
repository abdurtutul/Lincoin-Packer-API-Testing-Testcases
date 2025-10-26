# 🚀 Lincoin Packer - API Testing Testcases

### 👩‍💻 Project Overview
This repository contains **API testing documentation and Postman test cases** for the **Lincoin Packer** project — specifically focusing on the **Seller Module**.

As part of the SQA (Software Quality Assurance) process, each endpoint has been tested to verify functional accuracy, data integrity, and system reliability. The test cases are written, managed, and tracked in **Notion**, while executions are performed through **Postman / Newman**.

🔗 **Full Test Case Documentation:**  
[View in Notion →](https://www.notion.so/287a27313a3e80a0989dc9efd1aef024?v=287a27313a3e81479602000c90b3830a&source=copy_link)

---

### 🧩 Web Application Overview
The **Lincoin Packer** web app is designed for streamlined operations between **buyers** and **sellers**.  
The system supports end-to-end automation — from lead submission to secure Stripe-based payments.

#### 🌐 Key Features:
1. Sign Up / Sign In  
2. Forgot / Reset Password  
3. Buyer Dashboard  
4. Seller Dashboard  
5. Submit Lead  
6. My Leads  
7. Buy Leads  
8. Purchase Mode  
9. Client Details  
10. Notifications  
11. Wallet / Payout  
12. Purchase History  
13. Account Settings  
14. Terms & Privacy Policy  
15. Stripe Payment Integration  
16. Admin-ready structure (for scalability)

---

### 🧪 API Testing Summary (Seller Side)

| Metric | Value |
| ------- | ------ |
| **Module Tested** | Seller Module |
| **Total Test Cases** | 46 |
| **Passed** | 35 |
| **Failed** | 11 |
| **Testing Tool** | Postman / Newman |
| **Documentation** | Notion |
| **Status** | 🟡 Ongoing |

---

### 📋 Test Case Table Format

All API tests follow this structured format:

| Field | Description |
| ------ | ------------ |
| **Test Case ID** | Unique identifier for each API test |
| **Section** | Group or feature name (e.g., Authentication, Seller Dashboard) |
| **Testing Type** | Functional / Integration / Negative / Validation |
| **Test Scenario** | Description of what is being validated |
| **Preconditions** | Setup or required data before test execution |
| **Status Code** | Expected HTTP status (e.g., 200, 201, 400, 404) |
| **Type / HTTP Method** | GET / POST / PUT / PATCH / DELETE |
| **URL** | Full endpoint URL |
| **Request Body** | JSON payload used in the test |
| **Expected Response** | Expected API output |
| **Severity** | Impact level (Critical / Major / Minor) |
| **Priority** | Execution priority (High / Medium / Low) |
| **Attachment** | Screenshots, logs, or Postman results |
| **Status** | Pass / Fail |
| **Last Updated** | Last test date |
| **Comment / Note** | Observations, errors, or remarks |

---

### 🧰 Tools & Environment

| Tool | Purpose |
|------|----------|
| **Postman** | API testing and automation |
| **Newman** | CLI-based collection runs |
| **Notion** | Test documentation and tracking |
| **GitHub** | Version control and reporting |
| **Stripe API Sandbox** | Payment gateway validation |
| **Environment** | Staging / Pre-production |

---

### 📊 Testing Workflow

1. **Test Case Design** → Created and documented in Notion  
2. **Postman Collection Setup** → Configured endpoints and variables  
3. **Execution & Validation** → API tested with positive and negative scenarios  
4. **Result Logging** → Failures and bugs recorded in Notion  
5. **Reporting** → Summaries exported and synced to GitHub  

---

### 📈 Current Focus
Currently validating:
- Seller-side API endpoints
- Authentication flow stability
- Lead creation and purchase process
- Stripe payout and wallet synchronization
- Response validation and schema compliance

---

### 🧑‍💻 Contributor
**Md Abdur Rahaman Tutul**  
_Software Quality Assurance Engineer (SQA)_  
🧩 *API Testing | Web QA | Mobile QA | Automation Enthusiast*

---

### 💡 Future Scope
After completion of API-level validation, next steps include:
- Web UI test automation (Cypress / Playwright)
- Full integration of buyer-side web app
- Auto-payment and wallet synchronization testing
- Admin panel API validation for scalability

---

### 🏁 Summary
This repository serves as the API testing log and quality record for the **Lincoin Packer Seller Module**.  
It helps ensure reliability, consistency, and security before integration with the buyer-side web application.

> ✅ “Testing is not just to find bugs — it’s to prevent them before they reach production.”

---

**© 2025 Softvence FSD – QA Department**
