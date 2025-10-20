# internship-task--4-Cloud-security-implementation


## 🎯 Objective
To implement cloud security measures on Google Cloud Platform (GCP) by configuring IAM roles, firewall rules, and security policies using the Security Command Center, and generating a report of findings.

---

## 🧰 Tools & Services Used
- **Google Cloud Console**
- **Security Command Center**
- **IAM (Identity and Access Management)**
- **VPC Firewall Rules**
- **Cloud Audit Logs**
- **Organization Policies**

---

## 🚀 Steps Performed

### 1️⃣ Enable Security Command Center
- Opened **Google Cloud Console → Security → Security Command Center**.
- Clicked **Enable** to activate the service for the project.
- The dashboard started showing security posture, threats, and misconfigurations.

### 2️⃣ Configure IAM Policies
- Navigated to **IAM & Admin → IAM**.
- Reviewed existing members and applied **Principle of Least Privilege**.
- Roles assigned:
  - `Viewer` – Read-only access.
  - `Editor` – Modify but no full ownership.
  - `Owner` – Administrative control.
- Removed unnecessary permissions to reduce risk.

### 3️⃣ Set Organization Policies
- Go to **IAM & Admin → Organization Policies**.
- Enforced key restrictions:
  - 🚫 Disable service account key creation.
  - 🚫 Restrict external IP creation for VMs.
  - 🚫 Prevent public access to Cloud Storage buckets.

### 4️⃣ Configure Firewall Rules
- Navigated to **VPC Network → Firewall Rules → Create Rule**.
- Rule name: `allow-ssh-only`
- Direction: **Ingress**
- Target tags: `ssh-access`
- Source IP: `your public IP only`
- Protocol: `tcp:22`
- ✅ This ensures SSH access only from trusted IPs.

### 5️⃣ Enable Audit Logs
- Opened **Logging → Logs Router → Create Sink**.
- Exported admin activity logs to a Cloud Storage bucket for auditing.
- Verified logs showing all user and policy activities.

### 6️⃣ Review Security Findings
- Opened **Security Command Center → Findings**.
- Observed active issues (Medium / High severity) based on misconfigurations.
- Marked resolved findings after fixing IAM and firewall rules.

---

## 📊 Security Report Summary

| Security Component | Description | Status |
|--------------------|-------------|--------|
| IAM Roles | Applied least privilege | ✅ Configured |
| Organization Policies | Restricted external IP & service keys | ✅ Enforced |
| Firewall Rules | Allowed limited SSH access | ✅ Configured |
| Audit Logs | Enabled and exported | ✅ Active |
| Security Findings | Detected and mitigated | ✅ Reviewed |

---

## ✅ Output
- Restricted unauthorized access.  
- Detected potential threats and compliance issues.  
- Implemented multiple layers of defense.  
- Received actionable insights from **Security Command Center Findings**.

---

## 🧠 Learning Outcome
- Understood core concepts of cloud security in GCP.
- Learned how to apply IAM, firewall, and organization-level security controls.
- Experienced automated monitoring through Security Command Center.

---

