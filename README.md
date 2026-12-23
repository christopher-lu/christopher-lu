<div align="center">

# Christopher Lu

### Full Stack Software Engineer

Building web and mobile applications, backend systems, and cloud-native developer tools.

[![Portfolio](https://img.shields.io/badge/Portfolio-christopherlu.dev-2563EB?style=for-the-badge)](https://christopherlu.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/christopher-lu19)
[![Email](https://img.shields.io/badge/Email-Get_in_touch-EA4335?style=for-the-badge&logo=gmail)](mailto:lu.christopher.m@gmail.com)

</div>

---

## 👋 About Me

I'm a Full Stack Software Engineer based in New York. My experience spans customer-facing web applications, backend API development, Kubernetes observability, and native mobile development. I enjoy working across the stack, from designing interfaces and data models to testing, security, and preparing applications for release.

I'm currently developing DIDT, a cross-platform habit-tracking application, and continuing to improve my engineering portfolio.

## 🚀 Featured Work

### 📱 DIDT (Did I Do That)

A cross-platform habit-tracking and personal-growth application designed to make doing and recording a habit faster than managing one.

*Small habits. Daily wins. Lasting growth.*

![Mobile](https://img.shields.io/badge/Mobile-React_Native_%2F_Expo-0F766E?style=flat-square&logo=expo)
![Backend](https://img.shields.io/badge/Backend-NestJS-0F766E?style=flat-square&logo=nestjs)
![Web](https://img.shields.io/badge/Web-Next.js-0F766E?style=flat-square&logo=nextdotjs)

#### Release Status: Alpha | v1.1.0 Mobile Release Candidate

Following the original Alpha, development has expanded to three independently maintained applications: an iOS/Android mobile client, a web client, and a shared backend. Core functionality is implemented, with final cross-platform acceptance and controlled deployment preparation underway. The original Alpha was distributed for testing; the latest v1.1.0 candidate is still undergoing release validation and is not a confirmed public production release.

**Engineering Highlights**

- **Mobile:** Built native iOS and Android experiences with React Native and Expo Router, including configurable habits, reminders, daily tracking, interactive history and analytics, customizable themes, and recoverable habit management.
- **Adaptive design:** Completed native visual refresh, regional date preferences and calendar selection, adaptive layouts, and foldable-device compatibility with native runtime acceptance.
- **Backend:** Built a NestJS REST API with PostgreSQL and Prisma as the shared source of truth for scheduling, tracking, historical snapshots, recovery, and analytics.
- **Security:** Implemented account verification and recovery workflows, session revocation, Argon2 password hashing, standardized validation, restricted PostgreSQL roles and row-level security, and container hardening. Hosted cutover validation remains separate.
- **Web:** Developed a responsive Next.js companion application with Today, Habits, Categories, History, and Settings; TanStack Query server-state management; account-contract integration; interactive charts; and accessibility refinements.
- **Quality:** Established automated unit, component, and real-PostgreSQL integration tests, production build checks, isolated browser verification, and iOS/Android simulator and emulator testing.

**Architecture:** Independent mobile and web clients consume a shared, backend-authoritative API, preserving consistent business rules and historical tracking behavior across platforms.

[Explore the DIDT case study and development journey](https://christopherlu.dev/projects/didt)

*Source repositories are private during development.*

---

### 🌐 [christopherlu.dev](https://christopherlu.dev) · [Source](https://github.com/christopher-lu/Portfolio)

My personal engineering portfolio, built with Next.js App Router, React, TypeScript, and Tailwind CSS and hosted on Vercel.

**Engineering Highlights**

- Developed responsive, theme-aware pages for projects, experience, skills, writing, and technical publications.
- Built project case studies with architecture diagrams, engineering decisions, screenshots, and application walkthroughs.
- Integrated Vercel Web Analytics and performed framework and dependency security maintenance.

**Upcoming redesign (release preparation)**

- Developed a reusable project-version history system to preserve earlier releases, media, and engineering decisions.

- Refined typography, navigation, responsive layouts, keyboard interactions, reduced-motion behavior, and accessible color contrast.
- Reworked project showcases, experience timelines, and skills navigation around a shared design system.
- Improved page-specific SEO metadata, canonical URLs, sitemap coverage, and social-sharing previews.
- Recorded mobile Lighthouse lab scores of **94-100 Performance** and **100 SEO** across five reviewed pages during redesign testing. These are local build measurements, not production field metrics.

The redesign remains on a review branch while updated project media and final release acceptance are prepared.

---

### ☸️ KlusterBud · OSLabs

Open-source Kubernetes observability tooling built with React, TypeScript, Node.js, Express, Prometheus, and Grafana.

- Monitored pod health and resource anomalies using PromQL-powered dashboards.
- Designed metrics APIs and reusable React Hooks to improve maintainability.
- Improved dashboard responsiveness by approximately **20%**.

---

## 💼 Engineering Impact

**Tern Systems**

- Improved billing accuracy by **60%+** and reduced manual tax errors by **40%** through ZIP code-based tax automation.
- Reduced unnecessary page reloads by **33%** and improved application load times by **25%** through Next.js routing optimization.
- Standardized reusable React components and shared TypeScript models to accelerate feature delivery.

**OSLabs / KlusterBud**

- Developed Kubernetes monitoring experiences and PromQL-backed metrics APIs.
- Built modular frontend architecture and reusable React Hooks.

---

## 🛠 Technologies

### Languages & Frontend

![TypeScript, JavaScript, React, Next.js, Redux, Tailwind CSS, HTML, CSS](https://skillicons.dev/icons?i=ts,js,react,nextjs,redux,tailwind,html,css)

![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=flat-square&logo=framer&logoColor=white)
![Recharts](https://img.shields.io/badge/Recharts-22B5BF?style=flat-square)
![Lucide](https://img.shields.io/badge/Lucide-F56565?style=flat-square&logo=lucide&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)
![React Hook Form](https://img.shields.io/badge/React_Hook_Form-EC5990?style=flat-square&logo=reacthookform&logoColor=white)

### Backend & APIs

![Node.js, Express, NestJS, GraphQL, Prisma](https://skillicons.dev/icons?i=nodejs,express,nestjs,graphql,prisma)

![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![Argon2](https://img.shields.io/badge/Argon2-475569?style=flat-square)
![Resend](https://img.shields.io/badge/Resend-000000?style=flat-square&logo=resend&logoColor=white)
![RxJS](https://img.shields.io/badge/RxJS-B7178C?style=flat-square&logo=reactivex&logoColor=white)

REST APIs · Swagger / OpenAPI · Request validation · Authentication and authorization · Session management

### Mobile

![React, Apple, Android Studio](https://skillicons.dev/icons?i=react,apple,androidstudio)

![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)
![NativeWind](https://img.shields.io/badge/NativeWind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-000000?style=flat-square&logo=apple&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=black)
![Xcode](https://img.shields.io/badge/Xcode-147EFB?style=flat-square&logo=xcode&logoColor=white)

Expo Router · EAS · SecureStore · MMKV · Reanimated

### Databases & Observability

![PostgreSQL, MongoDB, Prometheus, Grafana](https://skillicons.dev/icons?i=postgres,mongodb,prometheus,grafana)

![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)

Database migrations · Row-level security · Transactional consistency · PromQL

### Cloud & Developer Tooling

![AWS, Docker, Kubernetes, Git, GitHub, GitHub Actions, Vercel](https://skillicons.dev/icons?i=aws,docker,kubernetes,git,github,githubactions,vercel)

![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white)
![Vercel Analytics](https://img.shields.io/badge/Vercel_Analytics-000000?style=flat-square&logo=vercel&logoColor=white)

### Testing & Quality

![Jest, Vitest, npm](https://skillicons.dev/icons?i=jest,vitest,npm)

![Testing Library](https://img.shields.io/badge/Testing_Library-E33332?style=flat-square&logo=testinglibrary&logoColor=white)
![SuperTest](https://img.shields.io/badge/SuperTest-334155?style=flat-square)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=flat-square&logo=eslint&logoColor=white)
![Prettier](https://img.shields.io/badge/Prettier-1A2C34?style=flat-square&logo=prettier&logoColor=F7B93E)
![Lighthouse](https://img.shields.io/badge/Lighthouse-F44B21?style=flat-square&logo=lighthouse&logoColor=white)

React Testing Library · React Native Testing Library · Integration and end-to-end testing · Native runtime QA

---

## 📚 Current Engineering Focus

- Preparing DIDT's next Alpha release through cross-platform integration, security acceptance, and controlled deployment.
- Improving native accessibility, adaptive layouts, and web/mobile consistency.
- Completing the portfolio redesign with updated project demonstrations and historical case studies.
- Continuing to deepen my experience in API architecture, database security, and automated testing.

---

## 📈 GitHub Activity

<div align="center">

![GitHub languages](https://github-readme-stats.vercel.app/api/top-langs/?username=christopher-lu&layout=compact&hide_border=true)

</div>

---

## 🤝 Connect

[Portfolio](https://christopherlu.dev) · [LinkedIn](https://linkedin.com/in/christopher-lu19) · [Email](mailto:lu.christopher.m@gmail.com)
