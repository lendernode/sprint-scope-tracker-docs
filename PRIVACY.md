# Privacy Policy — Sprint Scope & Date Tracker for Jira

**Effective Date:** December 31, 2026
**Vendor:** LenderNode Labs (lendernode@gmail.com)

## 1. Architecture & Data Residency (Runs on Atlassian)
**Sprint Scope & Date Tracker for Jira** is built 100% on Atlassian Forge. It uses **zero external servers**, zero third-party APIs, and zero external analytics or tracking services. All app logic executes inside Atlassian's cloud infrastructure.

## 2. Data Stored
The app stores only non-personal sprint scope change metadata inside your Jira site's isolated Atlassian Forge Storage (@forge/kvs):
- Sprint ID and name
- Issue key and summary
- Scope event type (dded_mid_sprint, emoved_mid_sprint)
- Story points value (numeric)
- UTC event timestamp

## 3. Personal Data
The app does **not** copy, store, or transmit personal data (such as user names, email addresses, or Atlassian Account IDs) to any external system or persistent storage.

## 4. Data Retention & Deletion
All stored sprint metadata resides exclusively within your Atlassian Forge tenant and is automatically deleted by Atlassian when you uninstall the app.

## 5. Contact
For privacy inquiries, contact: lendernode@gmail.com or open an issue in this repository.