# User Documentation

Welcome to the LuminIA User Documentation.

LuminIA is a tool developed by the New Generation group at Fatec São José dos Campos, in partnership with Pro4Tech, designed to transform data generated from tickets into visual and strategic indicators. Its purpose is to facilitate decision-making and track team progress by providing more efficient and transparent management.

This documentation was created to provide a comprehensive reference on using LuminIA, its features, and how to maximize its potential. We offer this material to ensure that all users can make the most of the platform, providing clarity, security, and efficiency in project management.

Through this documentation, we aim to optimize your experience, clarify questions, and support the implementation of best practices when using the tool.

## Main Features

<details>

### Dashboard Indicator Visualization

The system provides a graphical interface with different key indicators regarding project progress, including:

- Sentiment analysis
- Average lead time
- Average resolution time
- Recurring tickets volume
- Negative tickets volume
- Tickets volume by period
- Opened tickets volume
- Tickets exceeding SLA volume
- SLA exceeded tickets
- SLA filter
- Team filter
- Status filter
- Period filter
- Priority filter
- Subcategory filter
- Tag filter
- FAQ

---

### Access Management and Permission Levels

The platform offers different access levels:

- **Analyst:** Views indicators related to their own level.
- **Manager:** Views indicators for all levels and filters.
- **Admin:** Access to administrative features, logs, and user management.

---

### Responsiveness

The system is **fully responsive**, ensuring an optimized experience on:

- **Desktops**
- **Tablets**
- **Smartphones**

</details>

## User Manual

<details>

### 1. Introduction

**LuminIA** is a visualization tool designed to facilitate performance tracking and optimize ticket management. The application provides dashboards with metrics extracted from tickets along with data from the MongoDB database, presented clearly, responsively, and interactively.

---

### 2. Accessing the System

#### User Types:

* **Analyst**: Restricted access to data for their own level.
* **Manager**: Access to data across multiple levels, with expanded views of indicators and filters.
* **Administrator**: Full system, user, and permission management.

#### How to access:

1. Access the LuminIA system URL provided by Pro4Tech or your local administrator.
2. Log in with your system credentials.
3. The system will identify your access level and display the corresponding content.

LuminIA Login Screen

---

### 3. Interface Overview

After login, you will see the **main panel (Dashboard)** with the following components:

* **Header**: Filters corresponding to the user's access level and the user's role in the project.
* **Sidebar**: Tool name, filters, and FAQ (Analyst Level 1)
* **Central Area**: Graphic visualizations of indicators (bar, line, and pie charts).

![image](https://github.com/user-attachments/assets/a534be12-4a34-417f-8781-fbbed2a0ca54)
Indicator Visualization Screen for Manager Access - LuminIA.

---

### 4. Definition of Filters, Indicators, and Their Respective Charts

For building the dashboard, the following indicators and charts must be considered:

#### Ticket Quantity

- **Suggested chart:** Data card.  
Tracks the number of tickets.

- **Views:**  
  - Analyst: Views tickets for their level.  
  - Manager: Views tickets for all levels.  

---

#### Exceeded Ticket Quantity

- **Suggested chart:** Data card.  
Tracks the number of tickets that exceeded the resolution time limit.

- **Views:**  
  - Analyst: Views tickets for their level.  
  - Manager: Views tickets for all levels.  

---

#### Average Resolution Time

- **Suggested chart:** Data card.  
Tracks the average time taken to resolve a ticket.

- **Views:**  
  - Analyst: Views tickets for their level.  
  - Manager: Views tickets for all levels.  

---

#### Recurrence Quantity

- **Suggested chart:** Data card.  
Shows how many tickets were marked as resolved but required rework/recurrence.

- **Views:**  
  - Analyst: Views tickets for their level.  
  - Manager: Views tickets for all levels.  

---

#### Sentiment Analysis

- **Suggested chart:** Doughnut chart.  
Compares the percentage of positive and negative tickets.

- **Views:**  
  - Analyst: Views tickets for their level.  
  - Manager: Views tickets for all levels.  

---

#### Top Themes

- **Suggested chart:** Horizontal bar chart.  
Compares the number of tickets per theme.

- **Views:**  
  - Manager: Views tickets for all levels.  

---

#### Tickets by Period

- **Suggested chart:** Line chart  
Analyzes the number of tickets over a given period.

- **Views:**  
  - Analyst: Views tickets for their level.  
  - Manager: Views tickets for all levels with a trend line.  

#### Period Filter
- **Description**
  - Defines the analysis period.
  - Select a date for each label.

### Team Filter
- **Description**
  - Defines which team to analyze.
- **Options**
  - N1  
  - N2  
  - N3  

### Status Filter
- **Description**
  - Defines which ticket status to analyze.
- **Options**
  - Open  
  - In progress  
  - Awaiting Customer  
  - Resolved  
  - Closed  

### SLA Filter
- **Description**
  - Defines which SLA type to analyze.
- **Options**
  - Standard  
  - VIP  
  - Extended  

### Priority Filter
- **Description**
  - Defines the priority level for analysis.
- **Options**
  - Low  
  - Medium  
  - High  
  - Critical  

### Subcategory Filter
- **Description**
  - Defines the subcategory to analyze.
- **Options**
  - System Error  
  - Login Issues  
  - Reports  
  - Slowness  
  - Permissions  
  - Export  
  - Feature Unavailable  
  - User Registration  
  - Inconsistent Data  

### Tag Filter
- **Description**
  - Defines the tag to analyze.
- **Options**
  - Urgent  
  - Request  
  - HR  
  - Review  
  - Enhancement  
  - IT  
  - Bug  
  - Finance  
  - Duplicate  
  - Follow-Up  

### 5. Responsiveness

LuminIA is a **fully responsive** application. It can be accessed via:

* Computers (web)
* Smartphones (web)

Charts automatically adapt to screen size for a smooth experience.

---

### 6. Technical Requirements

* Compatible browser: Chrome, Firefox, Edge, Brave
* Internet connection

---

### 7. Visual Demonstration of the Application

[▶️ Watch the smartphone version demo video]()

[▶️ Watch the web version demo video](https://youtube.com/playlist?list=PLHVGmwwpPVx5gGkzYJdrJ0NI2eazVkwds&si=b5kmEuozOqyvnnfa)

---

### 8. Support

If you encounter any issues or would like training for a tool acquired from the New Generation team, contact us through our support channels:

* Email: new.ge@gmail.com
* Phone: (12) 99767-5562

---

### 9. Final Notes

* LuminIA is constantly evolving, with new features added based on user feedback.
* Contact the administrator for training or further information.

---

</details>

## Technical Manual

<details>

### Architecture

<details>
<h3> General Structure</h3>
<p>LuminIA is based on an architecture with a clear separation between the front-end, back-end, and database modules.</p>

<hr>
<h2>1. Front-end</h2>
<ul>
<li><strong>Framework:</strong> Vue.js with PrimeVue</li>
<li><strong>Data visualization:</strong> Chart.js</li>
<li><strong>Design:</strong> Prototypes created in Figma</li>
<li><strong>Communication:</strong> Integration with the back-end</li>
<li><strong>Environment:</strong> Isolated Docker container</li>
</ul>

<hr>
<h2>2. Back-end</h2>
<ul>
<li><strong>Language:</strong> Java 21</li>
<li><strong>API:</strong> RESTful</li>
<li><strong>External integration:</strong> Taiga API for data collection</li>
<li><strong>Documentation:</strong> GitHub</li>
</ul>

<hr>
<h2>3. Database</h2>
<ul>
<li><strong>SGBD:</strong> MongoDB</li>
<li><strong>Usage:</strong> Storage of internal and processed data</li>
</ul>

<hr>
<h2>4. Architecture Diagram</h2>
<p>The diagram below illustrates the system's main components:</p>
<br>

<i>Modeled with draw.io</i>

</details>

### Installation and Execution Manual

<details>

<!-- Keeping commented code block structure as original -->

</details>

### Database Modeling

<details>

<!-- Image reference kept as comment -->

</details>

</details>
