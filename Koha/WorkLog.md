# 📓 Project Work Log: Koha

---

## 📅 02-12-2026

### 🔹 Task 1: Site Health Check and Apache2 Restart
- **Institute**: UASD Dharwad
- **Scope**: Koha Server / Health Monitoring
- **Issue / Requirement**: Perform a site health check on the UASD Dharwad Koha instance.
- **Solution / Resolution**: Checked system load metrics and restarted the `apache2` service to ensure healthy operation.
- **Status**: ![](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)

---

<br/>

## 📅 01-12-2026

### 🔹 Task 1: Fix Error 403 (Forbidden) on Koha OPAC Search Pagination
- **Institute**: Dharwad
- **Page / Config**: Koha OPAC Search Results (`/etc/koha/apache-shared-opac-plack.conf`)
- **Issue**: Clicking on Page 2, Page 3, or Next in Koha OPAC search results displayed an Error 403 (Forbidden) message.
- **Solution / Resolution**: Identified that an Apache rewrite/security rule matching `offset=` was blocking legitimate pagination requests. Removed the `offset=` match from `/etc/koha/apache-shared-opac-plack.conf`:
  ```bash
  sudo sed -i 's/|count=50|offset=//g; s/|offset=//g' /etc/koha/apache-shared-opac-plack.conf
  ```
- **Status**: ![](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)

---

<br/>

## 📅 25-11-2026

### 🔹 Task 1: Audit Server Health and Process Load Metrics
- **Scope**: Koha Production Server / Performance Monitoring
- **Issue / Requirement**: Investigate site performance, health status, and live process load.
- **Solution / Resolution**: Logged into the Koha server via terminal, inspected running system processes and CPU/memory utilization, and performed a graceful server restart to clear accumulated load and restore optimal responsiveness.
- **Status**: ![](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)

---

<br/>

## 📅 13-11-2026

### 🔹 Task 1: Resolve Ubuntu Server Authentication Failure (Follow-up from 03-11 / 12-11)
- **Original Dates**: `03-11-2026`, `12-11-2026`
- **Institute**: Raichur Agri University
- **Issue**: Remote access to the Ubuntu server remained blocked due to an "incorrect password" authentication error.
- **Solution / Resolution**: Tested multiple archived SSH keys until establishing an authenticated session with the Koha host; successfully reset the password for the `koha` administrative user.
- **Status**: ![](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square) *(Resolved today)*

---

### 🔹 Task 2: Restore RFID Middleware Connectivity & Restart SIP2 Daemon (Follow-up from 03-11 / 12-11)
- **Original Dates**: `03-11-2026`, `12-11-2026`
- **Institute**: Raichur Agri University
- **Issue**: The RFID circulation middleware was disconnected from Koha, failing to read book RFID tags during check-in/check-out.
- **Solution / Resolution**: Following server access restoration, initiated and restarted the Koha SIP2 service daemon; verified active listening and communication across ports `8023`, `3006`, and `6001`. RFID circulation middleware is now fully synchronized and operational.
- **Status**: ![](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square) *(Resolved today)*

---

<br/>

## 📅 12-11-2026

### 🔹 Task 1: User Guidance on Accession Number Range Filtering for Books
- **Institute**: Raichur Agri University
- **Solution**: Connected via UltraViewer remote session; demonstrated how to navigate reports and apply accession number range filters (`BETWEEN ... AND ...`) to query specific book records.
- **Status**: ![](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)

---

### 🔹 Task 2: RFID Middleware Disconnected & Ubuntu Server Login Failure
- **Institute**: Raichur Agri University
- **Issue 1**: RFID middleware disconnected from Koha, failing to read book RFID tags during circulation.
- **Issue 2**: Ubuntu server authentication remains blocked due to an "incorrect password" error.
- **Solution / Next Steps**: Once server access is restored by the IT administrator, start/restart the SIP2 service daemon and verify connectivity over designated communication ports (`8023`, `3006`, `6001`).
- **Status**: ![](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square) *(Resolved on 13-11-2026)*

---

<br/>

## 📅 11-11-2026

### 🔹 Task 1: Routine Server & Application Health Checkup
- **Scope**: Production Server Infrastructure
- **Solution**: Inspected server resource utilization, Apache web server uptime, and database connection pools. All services operational with nominal load.
- **Status**: ![](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)

---

<br/>

## 📅 03-11-2026

### 🔹 Task 1: Middleware Not Accepting Requisition or Book Data
- **Institute**: Raichur Agri University
- **Vendor / Integration**: RapidRadio Solutions (SIP2)
- **Issue**: The middleware software is failing to accept requisition and book circulation data. Additionally, remote access to the Ubuntu server is blocked due to an "incorrect password" authentication error.
- **Solution / Next Steps**:
  1. Resolve Ubuntu server authentication credentials with the system administrator.
  2. Inspect SIP2 protocol configuration and coordinate directly with the RapidRadio Solutions technical support team.
- **Status**: ![](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square) *(Resolved on 13-11-2026)*

---
