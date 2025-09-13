# 1. Challenge Description

The current support database presents limitations that compromise both legal compliance and the analytical evolution required to support operations. The main issues identified are:

- Legacy data structure, poorly aligned with current **LGPD** requirements.  
- Lack of **structured logs** for traceability and auditing.  
- Difficulty performing **historical and predictive analyses** due to the current storage model.  
- **Rigid reports**, with repetitive outputs and no consolidated view.  

The challenge is to **modernize the support database**, covering the following areas:  

## 1.1 Data Modeling
- Refactor the existing structure to meet requirements for **history**, **LGPD**, and **auditing**.  
- Ensure proper normalization without compromising efficiency in analytical queries.  

## 1.2 Compliance and Security
- Implement **anonymization/pseudonymization** of sensitive data.  
- Establish **access levels** (N1, N2, N3, Manager, Product Owner, Admin).  
- Configure **detailed logs** to track changes, access, and ticket statuses.  

## 1.3 Analysis and Dashboards
- Make data available for the creation of **management dashboards**.  

## 1.4 Hierarchy and Monitoring Levels
- The system must provide **specific views by support level**:  
  - **Level 1, Level 2, and Level 3 (Analysts):** monitor filtered indicators of their team, with greater detail.  
  - **Product Owner (PO):** macro view of the team, including SLA metrics, recurrence, volume by status, and predictive analyses.  
  - **Manager:** consolidated view of all teams under their management, with strategic and comparative reports.  

---

# 2. Access Levels Structure

| Level | Description |
|-------|-------------|
| Analyst (N1, N2, N3) | Monitors complex tickets for their team. |
| Product Owner | Provides an overall view of the team’s data, reports, and trends. |
| Manager | Consolidated view of all teams under their management. |
| Administrator (Admin) | Manages users, permissions, logs, and system configurations. |

---

# 3. Operational Flow

1. Tickets are received through **Flashdesk** (WhatsApp, email, and other channels).  
2. Tickets are registered in the database and categorized by **priority (VIP/Standard)** and **SLA**.  
3. Each level monitors only the data relevant to its scope:  
   - **N1, N2, N3:** view of their own team.  
   - **Manager:** consolidated view of their team.  
   - **PO:** consolidated view of all teams.  
4. Possible statuses:  
   - New  
   - In progress  
   - Pending user  
   - Resolved  
   - Closed (after 48h without user feedback)  
