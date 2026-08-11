# Hardcoded Configurations, Users, and Fallbacks

This document lists the hardcoded demo data, accounts, configurations, and fallbacks in the **LegacyLoop Lite** system.

---

## 1. Demo User Accounts
The following user accounts are automatically seeded into the system when `SEED_DEMO_DATA` is enabled (enabled by default). 

**All accounts use the password:** `Passw0rd!`

| Role | Email | Name | Context Details |
| :--- | :--- | :--- | :--- |
| **Administrator** | `admin@legacyloop.local` | Platform Admin | Manages overall platform settings. |
| **Placement Staff** | `staff@legacyloop.local` | Priya Nair | Placement Head for DIT. |
| **Student** | `student@legacyloop.local` | Rahul Deshmukh | Student at DIT (Roll: `DT202601`). |
| **Alumnus** | `alumni@legacyloop.local` | Anita Rao | Alumnus at DIT, Senior SWE at Infotech Labs. |

---

## 2. Hardcoded Institution & Academic Structure
The platform creates a default institution and academic units upon seeding:

* **Institution:** `Demo Institute of Technology` (Code: `DEMO`, Short Name: `DIT`, City: `Pune`)
* **Department:** `Computer Science` (Code: `CS`)
* **Program:** `PG Diploma in Advanced Computing` (Code: `PGDAC`)
* **Branch:** `Software Engineering` (Code: `SE`)
* **Batch:** `August 2026` (Code: `AUG2026`, Year: 2026-2027)

---

## 3. Demo Companies & Job Postings
Two mock companies and corresponding job listings are seeded:

### **Companies**
1. **Infotech Labs** (Bengaluru, Software industry, size 501-1000)
2. **Northwind Analytics** (Pune, Data industry, size 51-200)

### **Job Listings**
1. **Junior Backend Engineer** (Full-Time, Hybrid, Bengaluru, Salary: 6-9 LPA, Cutoff: 7.00 CGPA, 0 backlogs, Posted by Priya Nair)
2. **Data Engineering Intern** (Internship, Remote, Salary: 25k/month, Posted by Priya Nair)

---

## 4. Premium Subscription Plans
Two subscription plans are hardcoded for the premium billing engine:

* **Premium Monthly (`MONTHLY`):** 499.00 INR (49,900 Paise) per 30 days. Includes unlimited AI resume analysis, referral priority, and interview questions.
* **Premium Yearly (`YEARLY`):** 4999.00 INR (499,900 Paise) per 365 days. Includes monthly features, AI resume builder, and highlighted profile.

---

## 5. Mock Services & Fallbacks
To allow running in local offline mode without external API dependencies, the system features built-in fallback modes:

* **Gemini AI Resume Review:** If no `GEMINI_API_KEY` is provided, the system falls back to a built-in rule-based reviewer logic rather than throwing an error.
* **Razorpay Payment Gateway:** If no Razorpay keys are configured, checkout runs in **stub mode** so users can buy premium plans for free.
* **Email Verification:** If no mail server (`MAIL_HOST`) is configured, one-time verification codes are printed directly to the `user-service` console output.
