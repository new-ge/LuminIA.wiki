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

![Imagem do WhatsApp de 2025-11-10 à(s) 20 30 31_8230246a](https://github.com/user-attachments/assets/fa1014aa-b671-4bc6-a874-20451af6b63d)
LuminIA Login Screen

---

### 3. Interface Overview

After login, you will see the **main panel (Dashboard)** with the following components:

* **Header**: Filters corresponding to the user's access level and the user's role in the project.
* **Sidebar**: Tool name, filters, and FAQ (Analyst Level 1)
* **Central Area**: Graphic visualizations of indicators (bar, line, and pie charts).

![Imagem do WhatsApp de 2025-11-17 à(s) 22 26 03_4cb52b8c](https://github.com/user-attachments/assets/efa8c9cc-0cd3-40b3-9423-97a46160f3af)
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

Charts automatically adapt to screen size for a smooth experience.

---

### 6. Technical Requirements

* Compatible browser: Chrome, Firefox, Edge, Brave
* Internet connection

---

### 7. Visual Demonstration of the Application

[▶️ Watch the demos videos](https://youtube.com/playlist?list=PLHVGmwwpPVx5gGkzYJdrJ0NI2eazVkwds&si=b5kmEuozOqyvnnfa)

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
<li><strong>Framework:</strong> Vue.js </li>
<li><strong>Data visualization:</strong> Chart.js </li>
<li><strong>Design:</strong> Prototypes created in Figma </li>
<li><strong>Communication:</strong> Integration with the back-end </li>
</ul>

<hr>
<h2>2. Back-end</h2>
<ul>
<li><strong>Language:</strong> Python and FastAPI </li>
<li><strong>Documentation:</strong> GitHub</li>
</ul>

<hr>
<h2>3. Database</h2>
<ul>
<li><strong>Database:</strong> MongoDB </li>
<li><strong>Usage:</strong> Storage of internal and processed data </li>
</ul>

<hr>
<h2>4. Architecture Diagram</h2>
<p>The diagram below illustrates the system's main components:</p>
<br>

```mermaid

flowchart LR
    A[SQL Server] -->|ETL| B[MongoDB]

    B --> C[FastAPI Backend]

    C --> C1[Auth Service<br>JWT]
    C --> C2[Users Service<br>CRUD Users]
    C --> C3[Logs Service<br>Audit Trail]
    C --> C4[AI Service<br>Prophet · Flair · Sentence Transformers]
    C --> C5[Tickets Service<br>ETL Data]

    C --> D[Vue.js Front-End]

    D -->|Login<br>Generate JWT| C1
    D -->|Manage Users<br>Admin| C2
    D -->|View Logs<br>Admin| C3
    D -->|Dashboards/Indicators<br>Analyst/Manager| C4
    D -->|View Tickets| C5

    C1 --> R1[Analyst]
    C1 --> R2[Manager]
    C1 --> R3[Admin]

    R3 -->|CRUD Users| C2
    R3 -->|View Logs| C3

```

</details>

### Installation and Execution Manual

<details>

## 1. Prerequisites

Before starting, ensure your machine has the following installed:

- **Python 3.12**
- **Node.js**

Both are required to run the backend and frontend components correctly.

---

## 2. Cloning the Repositories

Clone the two required repositories:

```sh
git clone https://github.com/new-ge/API_6SEM_BACK_END.git
git clone https://github.com/new-ge/API_6SEM_FRONT_END.git
```

---

## 3. Installing Dependencies

### Back-End (Python / FastAPI)

Navigate to the backend folder:

```sh
cd api_6sem_back_end
```

**Install FastAPI:**

```sh
pip install "fastapi[standard]"
```

Install the required backend dependencies:

- cachetools
- flair
- pandas 
- prophet
- PyJWT
- pymongo
- pyodbc
- sentence-transformers

### Front-End (Vue.js)

Navigate to the frontend folder:

```sh
cd api_6sem_front_end
```

Install dependencies:

```sh
npm install
```

This command will automatically install all required libraries, including:

- axios
- chart.js
- jwt-decode
- pinia
- vue-toastification
- naive-ui

---

## 4. Running the Application

### Back-End

Go back to the last folder:

```sh
cd ..
```

Start the FastAPI server:

```sh
uvicorn api_6sem_back_end.main:app --reload
```

### Front-End

Start the Vue.js development server:

```sh
npm run dev
```

Once both servers are running, the system will be fully operational.

### Environment Variables

The application depends on several secret environment variables, including the database connection string and JWT secret key.  
These values are confidential and are **not stored in the repository**.

Environment files (`.env`) are provided **only to authorized contributors**.

If you require access to the environment configuration, please contact the development team using your registered email. Unauthorized users will not receive the `.env` file.

</details>

### Database Modeling

<details>

## Database Structure

This project uses MongoDB as the primary database. 
Below are the collections that belong to each database and their structures.

### Database: bd6sem_luminia

The main database responsible for storing all application-related data such as tickets, users, FAQs and history logs.

---

## 1. FAQ

### 1.1 Collection Example
```json
{
  "_id": "ObjectId",
  "Question": "How do I use the Maps app on an iPhone",
  "Answer": "To use the Maps app on an iPhone, open the Maps app. You can search for locations by typing an address or name into the search bar. You can search for locations by typing an address or name into the search bar. You can also use your finger to pan around the map and pinch to zoom in or out."
}
```

### 1.2 Fields and types

<html>
<body>

Field | Type | Mandatory | Description
:--: | :--: | :--: | :--:
_id | ObjectId | yes | Identifier
Question | String | yes | The question being asked
Answer | String | yes | The answer to the question

</body>
</html>

---

## 2. TICKETS

### 2.1 Collection Example

```json
{
  "_id": "ObjectId",
  "ticket_id": 1
  "access_level": "N2",
  "category": "Dados",
  "created_at": "1970-01-01T00:00:00-03:00",
  "description": "Meu aplicativo está lento",
  "history": {
    "from": null,
    "to": "Aguardando resposta"
  },
  "priority": "Média",
  "product": "Produto",
  "sla": {
    "name": "SLA VIP",
    "target_minutes": "213"
  },
  "status": "Em andamento",
  "sub_category": "Erro de sistema",
  "tag": ["Solicitação", "RH"],
  "title": "Aplicativo lento",
  "sentiment": "NEGATIVE"
}
```

### 2.2 Fields and types

<html>
<body>

Field | Type | Mandatory | Description
:--: | :--: | :--: | :--:
_id | ObjectId | yes | Identifier
ticket_id | Integer | yes | Ticket identifier
access_level | String | yes | Analyst level responsible for the ticket
category | String | yes | Ticket category
created_at | Timestamp | yes | Ticket creation timestamp
description | String | yes | Description of the ticket
history.from | String | yes | Status the ticket came from
history.to | String | yes | Status the ticket moved to
priority | String | yes | Ticket priority
product | String | yes | Product related to the ticket
sla.name | String | yes | Name of the SLA applied to the ticket
sla.target_minutes | Integer | yes | Target time in minutes defined by the SLA
status | String | yes | Current status of the ticket
sub_category | String | yes | Ticket subcategory
tag | Array | yes | Tags associated with the ticket
title | String | yes | Ticket title
sentiment | String | yes | Sentiment associated with the ticket

</body>
</html>

---

## 3. HISTORY

### 3.1 Collection Example

```json
{
  "_id": "ObjectId",
  "audit_id": 1,
  "action": "UPDATE",
  "modified_user": "João",
  "modified_by": "Administrador",
  "performed_at": "1970-01-01T00:00:00-03:00"
}
```

### 3.2 Fields and types

<html>
<body>

Field | Type | Mandatory | Description
:--: | :--: | :--: | :--:
_id | ObjectId | yes | Identifier
audit_id | Integer | yes | Audit (history) identifier
action | String | yes | Action performed by the user
modified_user | String | yes | User who was modified in the system
modified_by | String | yes | User who performed the modification
performed_at | Timestamp | yes | Timestamp of when the action occurred

</body>
</html>

---

## 4. USERS

### 4.1 Collection Example

```json
{
  "_id": "ObjectId",
  "name": "João Silva",
  "email": "joao@example.com",
  "role": "admin",
  "firstaccess": true,
  "login": {
    "username": "joao@example.com",
    "password": "123456"
  },
  "department": "TI",
  "created_at": "1970-01-01T00:00:00-03:00",
  "modified_at": "1970-01-01T00:00:00-03:00",
  "consent": false
}
```

### 4.2 Fields and types

<html>
<body>

Field | Type | Mandatory | Description
:--: | :--: | :--: | :--:
_id | ObjectId | yes | Identifier
agent_id | Integer | yes | User identifier
name | String | yes | User name
email | String | yes | User email
role | String  | yes | Admin, Analyst…
firstaccess | Boolean | yes | Whether this is the user's first access to the application
login.username | String | yes | Username
login.password | String | yes | Password
department | String | no | Department where the user works
created_at | Timestamp | yes | When the user was created
modified_at | Timestamp | yes | When the user was last modified
consent | Boolean | yes | Whether the user accepted the LGPD consent term |

</body>
</html>

---

### Database: deleted-users

This auxiliary database stores audit records for deleted users. Its purpose is to preserve historical integrity and ensure compliance with logging and auditing standards, as well as with the LGPD law.

---

## 5. DELETED-USERS

### 5.1 Collection Example

```json
{
  "_id": "ObjectId",
  "agent_id": 1,
  "timestamp": "1970-01-01T00:00:00-03:00"
}
```

### 5.2 Fields and types

<html>
<body>

Field | Type | Mandatory | Description
:--: | :--: | :--: | :--:
_id | ObjectId | yes | Identifier
agent_id | Integer | yes | User identifier
timestamp | String | yes | Timestamp of when the deletion occurred

</body>
</html>

</details>

</details>
