# 🔗 Technical Deep-Dive Case Study: SSRF Exploitation of EC2 Metadata Service

### 📝 Executive Summary

A severe **Server-Side Request Forgery (SSRF)** vulnerability was discovered in the application's image processing service. This flaw, classified as **Critical Risk**, allows an attacker to force the backend server to connect to arbitrary internal URLs. The flaw was successfully exploited to contact the **AWS EC2 Metadata Service** and retrieve the application server's temporary IAM credentials, enabling **privilege escalation** within the cloud environment.

---

### 🎯 Scope and Methodology

* **Target:** `/image/fetch` endpoint, which accepts a user-supplied URL parameter for remote resource fetching.
* **Testing Focus:** Bypassing URL parsers and connecting to reserved internal IPs (e.g., `169.254.169.254`). **Burp Suite Professional** and its integrated **Collaborator** tool were essential for out-of-band confirmation.

---

### 🔍 Key Findings Summary

| ID | Finding Title | Severity | Location | CWE |
| :--- | :--- | :--- | :--- | :--- |
| **SSRF-01** | **Exploitation of EC2 Metadata Service (Credential Theft)** | **Critical** | `/image/fetch?url=` parameter | CWE-918 |
| **SSRF-02** | Unrestricted Protocol Handling (`file://` allowed) | High | `/image/fetch?url=` parameter | CWE-74 |

---

### 🛠️ Finding Detail: Exploitation of EC2 Metadata Service (SSRF-01)

| Detail | |
| :--- | :--- |
| **Risk** | **Critical** |
| **CVE/CWE** | CWE-918 (Server-Side Request Forgery) |
| **Impact** | Theft of sensitive, temporary AWS IAM credentials, allowing an attacker to act as the application server and interact with other AWS services (S3, DynamoDB, etc.) with the application's full permissions. |

#### Proof of Concept (PoC) - The Attack Chain
1.  The attacker uses the URL parameter to instruct the server to fetch a resource from the specific link for the EC2 metadata service, which is reserved and only accessible from the machine itself.
2.  **Malicious Payload:** `http://169.254.169.254/latest/meta-data/iam/security-credentials/app-role`
3.  The vulnerable server-side code executes the request and returns the resulting content, which contains the temporary **AccessKeyId**, **SecretAccessKey**, and **Token**.

#### Malicious Request
> **Request that successfully retrieves Credentials:**
