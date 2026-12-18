<div align="center">

# Hi 👋, I'm Mirkamol

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=3000&pause=1000&color=61AFEF&center=true&vCenter=true&width=520&lines=Junior+Java+Backend+Developer+%E2%98%95;Java+21+%E2%80%A2+Spring+Boot+%E2%80%A2+PostgreSQL;Open+to+work%3A+on-site+or+remote" alt="Typing SVG" />
</a>

<p align="center">
  <b>Java backend developer from Uzbekistan. I build and ship real apps with Spring Boot and PostgreSQL, and I'm looking for a full-time backend role, on-site or remote.</b>
</p>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mirkamolm/)
[![Portfolio](https://img.shields.io/badge/Portfolio-mirkamol.com-111111?style=for-the-badge&logo=googlechrome&logoColor=white)](https://mirkamol.com)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mirkamol.m.a@gmail.com)

</div>

---

### 💳 Featured: Subscription Master

**Live:** [subscriptionmaster.app](https://subscriptionmaster.app) · **Backend:** [subscription-master](https://github.com/mirkamol-code/subscription-master) · **Frontend:** [subscription-master-frontend](https://github.com/mirkamol-code/subscription-master-frontend)

A web app that finds your paid subscriptions in your Gmail billing emails, shows what you spend and reminds you before every renewal. I built the backend and the frontend, and I run it in production.

- **Google sign-in and the Gmail API:** OAuth 2.0 with `gmail.readonly` to find receipts and invoices, and `gmail.send` to email reminders to the user's own address. The app is going through Google's OAuth verification for restricted scopes.
- **Security:** Spring Security with JWT sessions, Google refresh tokens encrypted with AES-256-GCM, session tokens stored only as hashes, and rate limiting with Bucket4j.
- **Reliability:** Resilience4j around external calls, Caffeine caching, and Flyway migrations for every schema change.
- **Testing:** integration tests with Testcontainers (real PostgreSQL) and WireMock for the Gmail API.
- **Delivery:** Docker, GitHub Actions CI/CD to a DigitalOcean server behind Nginx; the React + TypeScript frontend is served by Vercel.

`Java 21` `Spring Boot 4` `PostgreSQL` `Flyway` `Testcontainers` `Docker` `GitHub Actions` `React` `TypeScript`

---

### 📌 Other Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🤖 <a href="https://github.com/mirkamol-code/smart-lead-qualification">SmartLead</a></h4>
      <p>Reads customer comments with AI, decides which ones should become support tickets, and fills in the title, description, category and priority.</p>
      <p><code>Spring Boot</code> <code>Spring AI</code> <code>Hugging Face</code> <code>PostgreSQL</code> <code>Testcontainers</code></p>
    </td>
    <td width="50%" valign="top">
      <h4>🌳 Shajara <sub>(private repo)</sub></h4>
      <p>An offline-first illustrated family tree app for Android and iOS.</p>
      <p><code>Flutter</code> <code>Dart</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🔐 <a href="https://github.com/mirkamol-code/aes-gcm-learning">AES-GCM Learning</a></h4>
      <p>Lessons, a cheat sheet and hands-on exercises for AES-256-GCM in Java with <code>javax.crypto</code>.</p>
      <p><code>Java</code> <code>Cryptography</code></p>
    </td>
    <td width="50%" valign="top">
      <h4>🧠 <a href="https://github.com/mirkamol-code/neetcode-submissions-gs6ih09y">NeetCode Practice</a></h4>
      <p>My solutions to algorithm problems, practised for technical interviews.</p>
      <p><code>Java</code> <code>Data Structures</code> <code>Algorithms</code></p>
    </td>
  </tr>
</table>

---

### 🛠 Tech Stack

<table>
  <tr>
    <td align="center" width="160"><b>Backend</b></td>
    <td>
      <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
      <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot" />
      <img src="https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white" alt="Spring Security" />
      <img src="https://img.shields.io/badge/Spring_AI-6DB33F?style=for-the-badge&logo=spring&logoColor=white" alt="Spring AI" />
      <img src="https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white" alt="Maven" />
    </td>
  </tr>
  <tr>
    <td align="center" width="160"><b>Databases</b></td>
    <td>
      <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
      <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
      <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
      <img src="https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway&logoColor=white" alt="Flyway" />
    </td>
  </tr>
  <tr>
    <td align="center" width="160"><b>Testing</b></td>
    <td>
      <img src="https://img.shields.io/badge/JUnit5-25A162?style=for-the-badge&logo=junit5&logoColor=white" alt="JUnit 5" />
      <img src="https://img.shields.io/badge/Testcontainers-009688?style=for-the-badge&logo=testcontainers&logoColor=white" alt="Testcontainers" />
      <img src="https://img.shields.io/badge/Mockito-78A641?style=for-the-badge&logoColor=white" alt="Mockito" />
      <img src="https://img.shields.io/badge/WireMock-1F2937?style=for-the-badge&logoColor=white" alt="WireMock" />
    </td>
  </tr>
  <tr>
    <td align="center" width="160"><b>DevOps</b></td>
    <td>
      <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
      <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
      <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
      <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" alt="Nginx" />
      <img src="https://img.shields.io/badge/DigitalOcean-0080FF?style=for-the-badge&logo=digitalocean&logoColor=white" alt="DigitalOcean" />
      <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS" />
    </td>
  </tr>
  <tr>
    <td align="center" width="160"><b>Also</b></td>
    <td>
      <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
      <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
      <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
      <img src="https://img.shields.io/badge/IntelliJ_IDEA-000000?style=for-the-badge&logo=intellijidea&logoColor=white" alt="IntelliJ IDEA" />
    </td>
  </tr>
</table>

---

### 🌱 Right Now

- Getting Subscription Master through Google's OAuth verification so anyone can use it.
- Learning in public with [Amigoscode Academy](https://www.skool.com/amigoscode-academy).
- Looking for a junior Java backend role. If you're hiring, [message me on LinkedIn](https://www.linkedin.com/in/mirkamolm/).

---

<div align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=mirkamol-code&theme=tokyonight&hide_border=true" width="48%" alt="GitHub Streak" />
</div>

<br/>

<div align="center">
  <i>"Clean code always looks like it was written by someone who cares." — Robert C. Martin</i>
</div>
