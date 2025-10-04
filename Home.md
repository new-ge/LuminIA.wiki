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

|  **Rank** | **Épico** | **Prioridade** | **User Story** | **Sprint** | **Story Points** | **Status** | **Requisitos** |
| :--: | :--------: | :------: | :----------: | :----: | :------------------: | :----: | :----:|
| 1 | Dashboard de Indicadores de Suporte com IA | Alta | Como gestor ou analista de suporte, quero disponibilizar um FAQ com respostas às perguntas mais comuns dos clientes, para que eu possa reduzir o volume de chamados repetitivos e agilizar o atendimento. | 1 | 8 | Em andamento | R26, RNF04 |
| 2 | Dashboard de Indicadores de Suporte com IA | Alta | Como gestor de suporte, quero visualizar o volume de chamados em aberto, para que possa saber quantos chamados ainda estão precisando de uma resposta. | 1 | 4 | Em andamento | R23, RNF02 |
| 3 | Dashboard de Indicadores de Suporte com IA | Alta | Como gestor de suporte, quero visualizar o volume de chamados por período, com uma linha de tendência gerada por IA, para que possa identificar os picos de chamados e antecipar quais tipos de chamados têm maior probabilidade de ocorrer. | 1 | 11 | Em andamento | R23, RNF04 |
| 4 | Dashboard de Indicadores de Suporte com IA | Alta | Como gestor de suporte, quero visualizar o tempo médio de resolução dos chamados, para que possa identificar se o atendimento está dentro dos padrões esperados. | 1 | 4 | Em andamento | R23 |
| 5 | Dashboard de Indicadores de Suporte com IA | Alta | Como gestor de suporte, quero visualizar o volume de chamados que excederam o SLA, para que possa identificar atrasos, tomar ações corretivas e melhorar a eficiência da equipe de suporte. | 1 | 4 | Em andamento | R23 |
| 6 | Dashboard de Indicadores de Suporte com IA | Alta | Como gestor de suporte, quero visualizar o volume de chamados reincidentes, para que possa identificar problemas recorrentes, reduzir retrabalho da equipe e melhorar a satisfação do cliente. | 1 | 4 | Em andamento | R23, RNF02 |
| 7 | Dashboard de Indicadores de Suporte com IA | Alta | Como gestor de suporte, quero visualizar o volume de sentimento, usando uma IA para análise, para que possa identificar padrões recorrentes e a identificação rápida de chamados críticos. | 1 | 9 | Em andamento | R23, RNF04 |
| 8 | Dashboard de Indicadores de Suporte com IA | Alta | Como gestor de suporte, quero filtrar por planos de SLA, equipe, status, período, prioridade, subcategoria e tag, para que possa analisar os dados segmentados e tomar decisões mais precisas. | 1 | 28 | Em andamento | R23 |
| 9 | Dashboard de Indicadores de Suporte com IA | Alta | Como analista de suporte, quero visualizar o tempo médio de antecedência, para que eu possa entender se estou resolvendo os chamados com antecedência suficiente em relação ao prazo. | 2 | | Em andamento | R1 |
| 10 | Dashboard de Indicadores de Suporte com IA | Alta | Como analista de suporte, quero visualizar o volume de chamados reincidentes, para que eu possa identificar quantos problemas estão retornando e melhorar a qualidade do atendimento. | 2 | | Em andamento | R2 |
| 11 | Dashboard de Indicadores de Suporte com IA | Alta | Como analista de suporte, quero visualizar o volume de chamados com sentimento negativo, usando uma IA para análise, para que eu possa identificar padrões e atuar nos chamados mais críticos. | 2 | | Em andamento | R3, RNF04 |
| 12 | Dashboard de Indicadores de Suporte com IA | Alta | Como analista de suporte, quero visualizar o volume de chamados por período, para que possa analisar a demanda de atendimento e identificar picos de chamados. | 2 | | Em andamento | R4 |
| 13 | Dashboard de Indicadores de Suporte com IA | Alta | Como analista de suporte, quero filtrar por planos de SLA, status, prioridade, subcategoria e período, para que possa analisar os dados segmentados e melhorar o atendimento. | 2 | | Em andamento | R5, R6, R7, R8, R9 |
| 14 | Gestão de Acessos | Média | Como administrador, quero criar diferentes níveis de acesso, para que eu possa controlar quem pode ver tais dados. | 3 | | Em andamento | R23, RNF05 |
| 15 | Administração | Média | Como administrador, quero excluir usuários, para que possa revogar o acesso a aplicação. | 3 | | Em andamento | R24 RNF05 |
| 16 | Administração | Média | Como administrador, quero criar usuários, para que possa conceder o acesso a aplicação. | 3 | | Em andamento | R24, RNF05 | 
| 17 | Administração | Média | Como administrador, quero editar usuários, para que possa editar as informações dos usuários da aplicação. | 3 | | Em andamento | R24, RNF05 |
| 18 | Login | Baixa | Como usuário da aplicação, quero realizar login com credenciais seguras, para que eu possa acessar apenas as funcionalidades autorizadas ao meu perfil. | 3 | | Em andamento | RNF05 |
| 19 | Modernização dos dados | Alta | Como usuário da aplicação, quero que tenha uma modernização dos dados, para que possa acessar com mais facilidade os dados. | 1 | | Em andamento | RNF07 |
| 20 | Manual do Usuário | Alta | Como usuário da aplicação, quero que tenha um manual do usuário, para que possa ver as funcionalidades e saber como mexer na aplicação | 3 | | Em andamento | RNF06 |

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
| 🔖 **SPRINT 1** | 09/08 - 09/28 | [Sprint 1 Docs](../../LuminIA/wiki/Sprint_BackLog) |
| 🔖 **SPRINT 2** | 10/06 - 10/26 | [Sprint 2 Docs](./docs/processo/sprints/sprint-2/README.md) |
| 🔖 **SPRINT 3** | 11/03 - 11/23 | [Sprint 3 Docs](./docs/processo/sprints/sprint-3/README.md) |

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

