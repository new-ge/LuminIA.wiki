# API 6th Semester DB

# PRO4TECH - LuminIA

<p align="center">
      <img width="200" alt="image" src="https://github.com/user-attachments/assets/05505bd0-dabc-41d4-abd2-e554d3df66f7" />
      <h2 align="center"> LuminIA </h2>
</p>

<p align="center">
  | <a href ="#challenge"> Challenge</a>  |
  <a href ="#solution"> Solution</a>  |   
  <a href ="#backlog"> Product Backlog</a>  |
  <a href ="#dor">DoR</a>  |
  <a href ="#dod">DoD</a>  |
  <a href ="#sprint"> Sprint Schedule</a>  |
  <a href ="#technologies">Technologies</a> |
  <a href ="#manual">Installation Guide</a>  | 
  <a href ="#team"> Team</a> |
</p>

> Project Status: In development... 🚧  
>
> Test Report: In development... 🚧 [PDF](docs/201302063.jpeg) 📊  
>
> Documentation Folder: In development... 🚧 [Link](docs/201302063.jpeg) 📄  
> 
> Project Video:  [Youtube](docs/201302063.jpeg) 📽️  

---

## 🏅 Challenge <a id="challenge"></a>

<details>

The current situation shows that the support database no longer meets the operational needs: it does not fully ensure compliance with the law, does not provide enough clarity for audits, and does not facilitate historical or predictive analysis. This means that reports end up being rigid and repetitive, without offering a complete view for decision-makers. The modernization proposal aims to address these limitations, bringing greater security in data handling, transparency in action tracking, and dashboards that help each team level—from analysts to managers and strategic leaders—visualize exactly the information they need to work more efficiently.

</details>

## 🏅 Solution <a id="solution"></a>

<details>

LuminIA is an integrated dashboard powered by artificial intelligence, carefully designed to facilitate and optimize management decision-making while continuously supporting analysts in handling support tickets. With strategic insights and the reinforcement of AI, LuminIA transforms complex information into concrete actions, making the entire support process more efficient, agile, intelligent, and aligned with business needs. All of this is provided by a modern, intuitive, and user-friendly tool, designed so that managers and analysts can quickly access data.

</details>

## Non-Functional Requirements

<details>

| **ID** | **Title** |
|--------|-----------|
| RNF01  | LGPD compliance (anonymization/pseudonymization of sensitive data) |
| RNF02  | Database prepared for historical analysis |
| RNF03  | Responsive interface (web and mobile) |
| RNF04  | AI-based ticket analysis |
| RNF05  | Access level structure |
| RNF06  | User Manual |
| RNF07  | Database modeling |

</details>

## Functional Requirements

<details>

| **ID** | **Persona**   | **Title**                           | **Description** |
| ------ | ------------- | ----------------------------------- | --------------- |
| R1     | Analyst       | Average lead time                   | The system must display a card showing the **average lead time**, allowing the Analyst (N1, N2, or N3) to evaluate the team’s performance, specifically the average time gained per resolved or closed ticket. |
| R2     | Analyst       | Ticket recurrence volume            | The system must display a card with the number of **recurring tickets**, allowing the Analyst to analyze the team’s performance by identifying how many resolved or closed cases reverted to a previous status within the workflow. |
| R3     | Analyst       | Negative ticket volume              | The system must display a chart with the number of **poorly rated tickets**, allowing the Analyst to monitor demand. |
| R4     | Analyst       | Ticket volume by period             | The system must display a chart showing the **number of tickets within selectable periods**, allowing the Analyst to retroactively analyze team performance. |
| R5     | Analyst       | SLA filter                          | The system must allow the Analyst to apply an **SLA filter**, providing feedback on cards and charts segmented by client type: Standard, VIP, or Extended. |
| R6     | Analyst       | Status filter                       | The system must allow the Analyst to apply a **status filter**, providing feedback on cards and charts segmented by ticket status: Open, In Progress, Awaiting Client, Resolved, or Closed. |
| R7     | Analyst       | Priority filter                     | The system must allow the Analyst to apply a **priority filter**, providing feedback on cards and charts segmented by ticket priority: Low, Medium, High, or Critical. |
| R8     | Analyst       | Subcategory filter                  | The system must allow the Analyst to apply a **subcategory filter**, providing feedback on cards and charts segmented by ticket subcategory: System error, Slowness, Unavailable functionality, Login issues, Permissions, User registration, Reports, Export, and Data inconsistencies. |
| R9     | Analyst       | Period filter                       | The system must allow the Analyst to apply a **period filter**, providing feedback on cards and charts for tickets within a selected date range. |
| R10    | Product Owner | Total open tickets                  | The system must display a card showing the **total number of open tickets** across all supervised teams. |
| R11    | Product Owner | Ticket volume by period             | The system must display a chart with the **number of tickets in selectable periods** across all supervised teams. |
| R12    | Product Owner | Average resolution time             | The system must display a chart or card showing the **average time taken to resolve tickets** across all supervised teams. |
| R13    | Product Owner | SLA exceeded tickets                | The system must display a card identifying **tickets exceeding SLA** across all supervised teams. |
| R14    | Product Owner | Team recurrence volume              | The system must display a chart or card with the **number of recurring tickets** across all supervised teams. |
| R15    | Product Owner | Sentiment analysis                  | The system must display a chart with the number of **poorly rated tickets**, providing insights into complaints. |
| R16    | Product Owner | SLA filter                          | The system must allow the PO to apply an **SLA filter**, segmenting cards and charts by client type: Standard, VIP, or Extended. |
| R17    | Product Owner | Team filter                         | The system must allow the PO to apply a **team filter**, segmenting cards and charts by team. |
| R18    | Product Owner | Status filter                       | The system must allow the PO to apply a **status filter**, segmenting cards and charts by ticket status. |
| R19    | Product Owner | Period filter                       | The system must allow the PO to apply a **period filter**, segmenting tickets by date range. |
| R20    | Product Owner | Priority filter                     | The system must allow the PO to apply a **priority filter**, segmenting cards and charts by ticket priority. |
| R21    | Product Owner | Subcategory filter                  | The system must allow the PO to apply a **subcategory filter**, segmenting cards and charts by ticket subcategory. |
| R22    | Product Owner | Tag filter                          | The system must allow the PO to apply a **tag filter**, segmenting cards and charts by tags such as: Urgent, Review, Bug, Request, Improvement, Finance, HR, IT, Duplicate, and Follow-up. |
| R23    | Manager       | Global access to data               | The system must display all PO-level dashboards but extended to all available teams. |
| R24    | Admin         | User and permission management      | Allow the Admin to: <br>• Create, edit, and delete users.<br>• Define profiles and permissions by hierarchy.<br>• Ensure users see only authorized data.<br>• Delete user data upon request (LGPD compliance).<br>**Expected behavior:** logs of all user management actions. |
| R25    | Admin         | Detailed logs                       | Store **complete logs of all operations**, including login/logout, data changes, deletions, report accesses, and filters applied. |
| R26    | Analyst N1    | FAQ                                 | Provide an **automated FAQ** for level 1 analysts. |

</details>

## 📋 Product Backlog <a id="backlog"></a>

<details>

| Rank | Epic | Priority | User Story | Sprint | Story Points | Status | Requirements |
|:------:|:------------------------------------:|:----------:|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:----------:|:--------------:|:--------------:|:---------------------:|
| 1    | AI Support Indicators Dashboard   | High     | As a support analyst N1, I want to provide a FAQ with answers to the most common customer questions, so that I can reduce repetitive tickets and speed up service. | 2        | 8            | In Progress  | R26, RNF04         |
| 2    | AI Support Indicators Dashboard   | High     | As a support manager, I want to view the volume of open tickets so I can know how many tickets still need attention.                                               | 1        | 4            | Completed    | R23, RNF02         |
| 3    | AI Support Indicators Dashboard   | High     | As a support manager, I want to view ticket volume over time with an AI-generated trend line so I can identify peaks and anticipate which types of tickets are more likely to occur. | 1        | 11           | Completed    | R23, RNF04         |
| 4    | AI Support Indicators Dashboard   | High     | As a support manager, I want to view average ticket resolution time so I can know whether service meets expected standards.                                        | 1        | 4            | Completed    | R23                 |
| 5    | AI Support Indicators Dashboard   | High     | As a support manager, I want to view the volume of tickets that exceeded SLA so I can identify delays, take corrective action, and improve support efficiency.     | 1        | 4            | Completed    | R23                 |
| 6    | AI Support Indicators Dashboard   | High     | As a support manager, I want to view recurring ticket volume so I can identify recurring problems, reduce rework, and improve customer satisfaction.              | 1        | 4            | Completed    | R23, RNF02         |
| 7    | AI Support Indicators Dashboard   | High     | As a support manager, I want to view sentiment volume using AI analysis so I can identify patterns and quickly detect critical tickets.                           | 1        | 9            | Completed    | R23, RNF04         |
| 8    | AI Support Indicators Dashboard   | High     | As a support manager, I want to filter by SLA plans, team, status, period, priority, subcategory, and tag so I can analyze segmented data and make better decisions. | 1        | 28           | Completed    | R23                 |
| 9    | AI Support Indicators Dashboard   | High     | As a support analyst, I want to view average lead time so I can understand if I am resolving tickets early enough.                                                 | 2        | 3            | In Progress  | R1                  |
| 10   | AI Support Indicators Dashboard   | High     | As a support analyst, I want to view recurring ticket volume so I can identify how many issues return and improve service quality.                                 | 2        | 3            | In Progress  | R2                  |
| 11   | AI Support Indicators Dashboard   | High     | As a support analyst, I want to view sentiment-negative ticket volume using AI analysis so I can identify patterns and act on critical tickets.                  | 2        | 3            | In Progress  | R3, RNF04          |
| 12   | AI Support Indicators Dashboard   | High     | As a support analyst, I want to view ticket volume by period so I can analyze demand and detect peaks.                                                             | 2        | 3            | In Progress  | R4                  |
| 13   | AI Support Indicators Dashboard   | High     | As a support analyst, I want to filter by SLA plans, status, priority, subcategory, and period so I can analyze segmented data and improve service.               | 2        | 4            | In Progress  | R5, R6, R7, R8, R9 |
| 14   | Access Management                  | Medium   | As an administrator, I want to create different access levels so I can control who can see data.                                                                  | 3        | -            | In Progress  | R23, RNF05         |
| 15   | Administration                     | Medium   | As an administrator, I want to delete users so I can revoke access to the application.                                                                             | 3        | -            | In Progress  | R24, RNF05         |
| 16   | Administration                     | Medium   | As an administrator, I want to create users so I can grant access to the application.                                                                             | 3        | -            | In Progress  | R24, RNF05         |
| 17   | Administration                     | Medium   | As an administrator, I want to edit users so I can change user information.                                                                                       | 3        | -            | In Progress  | R24, RNF05         |
| 18   | Login                              | Low      | As a system user, I want to log in with secure credentials so I can access only authorized features.                                                               | 3        | -            | In Progress  | RNF05               |
| 19   | Data Modernization                  | High     | As a system user, I want data modernization so I can access data more easily.                                                                                      | 1        | 3            | Completed    | RNF07               |
| 20   | Data Modernization                  | High     | As a system user, I want my personal data handled in compliance with LGPD so I have security, transparency, and control over my data.                              | 2        | 3            | In Progress  | RNF01               |
| 21   | User Manual                        | High     | As a system user, I want a user manual so I can learn how to use the application.                                                                                  | 3        | -            | In Progress  | RNF06               |
| 22 | AI Support Indicators Dashboard | High | As a support analyst, I want to view open tickets so that I can work on unresolved cases. | 2 | 3 | In progress | R27 |
| 23 | AI Support Indicators Dashboard | High | As a support analyst, I want to view tickets that have exceeded the SLA so that I can identify priority issues and act quickly to reduce delays in service. | 2 | 3 | In progress | R28 |

</details>

## 🏃 DoR - Definition of Ready <a id="dor"></a>

- Tasks broken down from User Stories  
- Design ready in Figma  
- User Stories with Acceptance Criteria  

## 🏆 DoD - Definition of Done <a id="dod"></a>

- User manual  
- Complete source code  

## 📅 Sprint Schedule <a id="sprint"></a>

| Sprint          |    Period    | Documentation                                     |
| --------------- | :----------: | ------------------------------------------------ |
| 🔖 **SPRINT 1** | 09/08 - 09/28 | [Sprint 1 Docs](../../LuminIA/wiki/Sprint_BackLog#sprint-1) |
| 🔖 **SPRINT 2** | 10/06 - 10/26 | [Sprint 2 Docs](../../LuminIA/wiki/Sprint_BackLog#sprint-2) |
| 🔖 **SPRINT 3** | 11/03 - 11/23 | [Sprint 3 Docs](../../LuminIA/wiki/Sprint_BackLog#sprint-3) |

## 💻 Technologies <a id="technologies"></a>

<h4 align="center">
 <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"></a>
 <a href="https://vuejs.org/"><img src="https://img.shields.io/badge/Vue.js-35495E?style=for-the-badge&logo=vue.js&logoColor=4FC08D"/></a>
 <a href="https://www.mongodb.com/"><img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white"></a>
 <a href="https://github.com/"><img src="https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white"/></a>
 <a href="https://www.figma.com/"><img src="https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white"/></a>
 <a href="https://pandas.pydata.org/"><img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"></a>
 <a href="https://fastapi.tiangolo.com/"><img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"></a>
 <a href="https://facebook.github.io/prophet/"><img src="https://img.shields.io/badge/Prophet-6F4E37?style=for-the-badge&logo=prophet&logoColor=white"></a>
 <a href="https://github.com/flairNLP/flair/"><img src="https://img.shields.io/badge/Flair-FF6F00?style=for-the-badge&logo=flair&logoColor=white"></a>
</h4>

## 🎓 Team <a id="team"></a>

<div align="center">
  <table>
    <tr>
      <th>Member</th>
      <th>Role</th>
      <th>Github</th>
      <th>Linkedin</th>
    </tr>
    <tr>
      <td>Cauan Barbaglio</td>
      <td>Product Owner</td>
      <td><a href="https://github.com/Cauanvmb"><img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white"></a></td>
      <td><a href="https://www.linkedin.com/in/cauan-barbaglio"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"></a></td>
    </tr>
    <tr>
      <td>Vinícius Chaves</td>
      <td>Scrum Master</td>
      <td><a href="https://github.com/ChavesVini"><img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white"></a></td>
      <td><a href="https://www.linkedin.com/in/vin%C3%ADcius-chaves-197353244"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"></a></td>
    </tr>
    <tr>
      <td>Amanda Vannucci</td>
      <td>Developer</td>
      <td><a href="https://github.com/Amandavannuccic"><img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white"></a></td>
      <td><a href="https://www.linkedin.com/in/amanda-vannucci"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"></a></td>
    </tr>
    <tr>
      <td>Guilherme Wunderlich</td>
      <td>Developer</td>
      <td><a href="https://github.com/wunderlich-15"><img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white"></a></td>
      <td><a href="https://www.linkedin.com/in/guilherme-wunderlich-aa56a2228"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"></a></td>
    </tr>
    <tr>
      <td>Naiara Santos</td>
      <td>Developer</td>
      <td><a href="https://github.com/NaiaraSantos3"><img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white"></a></td>
      <td><a href="https://www.linkedin.com/in/naiara-santos-73b83a186"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"></a></td>
    </tr>
    <tr>
      <td>Raul Neto</td>
      <td>Developer</td>
      <td><a href="https://github.com/raulnt"><img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white"></a></td>
      <td><a href="https://www.linkedin.com/in/raul-neto-b51b24157/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"></a></td>
    </tr>
  </table>
</div>

