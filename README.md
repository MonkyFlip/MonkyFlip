<!-- ============ BANNER ANIMADO ============ -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7aa2f7,100:bb9af7&height=200&section=header&text=Miguel%20Hern%C3%A1ndez&fontSize=46&fontColor=ffffff&fontAlignY=35&animation=twinkling&desc=Full%20Stack%20Developer%20Jr.%20%7C%20Python%20%C2%B7%20React%20%C2%B7%20Docker&descSize=18&descAlignY=58" width="100%" />

<!-- ============ TEXTO QUE SE ESCRIBE SOLO ============ -->
<p align="center">
  <a href="https://github.com/MonkyFlip">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3000&pause=800&color=7AA2F7&center=true&vCenter=true&width=650&lines=Hola%2C+soy+Miguel+%F0%9F%91%8B;Desarrollador+Full+Stack+Jr.;APIs+REST+%C2%B7+Web+%C2%B7+M%C3%B3vil+%C2%B7+DevOps;Construyendo+GymPro%3A+SaaS+multi-tenant+%F0%9F%8F%8B%EF%B8%8F;Convirtiendo+caf%C3%A9+en+deploys+%E2%98%95%E2%9E%9C%F0%9F%9A%80" alt="Texto animado" />
  </a>
</p>

<!-- ============ BADGES DE CONTACTO ============ -->
<p align="center">
  <a href="https://www.linkedin.com/in/miguel-hdz-15a6b0369"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:miguelhercerv@outlook.com"><img src="https://img.shields.io/badge/Email-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white" /></a>
  <a href="https://www.instagram.com/mikee_hdz1/"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" /></a>
  <img src="https://komarev.com/ghpvc/?username=MonkyFlip&label=Visitas&color=7aa2f7&style=for-the-badge" />
</p>

---

## 🧑‍💻 Sobre mí

<img align="right" width="360" src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=14&duration=2500&pause=600&color=BB9AF7&multiline=true&width=360&height=160&lines=const+miguel+%3D+%7B;++rol%3A+%22Full+Stack+Jr.%22%2C;++stack%3A+%5B%22Flask%22%2C+%22React%22%2C+%22Docker%22%5D%2C;++estudia%3A+%22Ing.+en+Software+%40+UTVT%22%2C;++busca%3A+%22Estad%C3%ADa+profesional%22;%7D%3B" alt="Objeto JS animado" />

Estudiante de **Ingeniería en Desarrollo y Gestión de Software** en la UTVT (Estado de México). Desarrollo aplicaciones de principio a fin: APIs REST, frontends en React, apps en React Native y su despliegue con Docker y CI/CD.

- 🏗️ Lidero el desarrollo de **GymPro**, una plataforma SaaS multi-tenant en producción.
- 📱 Tengo una app publicada en **Google Play** (prueba cerrada).
- ⚙️ Automatizo pruebas y despliegues con **GitHub Actions**.
- 🎯 Busco una **estadía profesional** como desarrollador backend o full stack.

<br clear="right"/>

---

## 🚀 Proyecto destacado: GymPro

<p align="center">
  <img src="https://img.shields.io/badge/Estado-Piloto%20en%20producci%C3%B3n-success?style=flat-square" />
  <img src="https://img.shields.io/badge/Arquitectura-SaaS%20multi--tenant-7aa2f7?style=flat-square" />
  <img src="https://img.shields.io/badge/M%C3%B3dulos-75-bb9af7?style=flat-square" />
  <img src="https://img.shields.io/badge/Roles-5-orange?style=flat-square" />
  <img src="https://img.shields.io/badge/Google%20Play-Prueba%20cerrada-34A853?style=flat-square&logo=googleplay&logoColor=white" />
</p>

Plataforma para la gestión de gimnasios y centros deportivos, con 5 roles: Propietario, Administrador, Recepcionista, Entrenador y Socio.

| Capa | Tecnología |
|---|---|
| **Backend** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white) API REST |
| **Web** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) |
| **Móvil** | ![React Native](https://img.shields.io/badge/React%20Native-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) |
| **Datos** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) entidades relacionales + ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) métricas de alta variación |
| **DevOps** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Linux](https://img.shields.io/badge/VPS%20Linux-FCC624?style=flat-square&logo=linux&logoColor=black) |

> ⚡ **Resultado:** reduje el tiempo de carga del dashboard de **6 s a 2.5 s** con índices compuestos y agregaciones en MongoDB.
> 🔐 **CI/CD:** pruebas automatizadas, análisis de calidad, escaneo de secretos y despliegue a producción con aprobación manual.

<details>
<summary><b>🏗️ Ver arquitectura</b></summary>
<br/>

```mermaid
flowchart LR
    subgraph Clientes
        W["🌐 Web<br/>React"]
        M["📱 App móvil<br/>React Native + TS"]
    end

    subgraph VPS["🐧 VPS Linux · Docker"]
        API["⚙️ API REST<br/>Python / Flask<br/>multi-tenant"]
        PG[("🐘 PostgreSQL<br/>entidades relacionales")]
        MG[("🍃 MongoDB<br/>métricas y progreso")]
    end

    subgraph CI["🔁 GitHub Actions"]
        T["Pruebas + calidad<br/>+ escaneo de secretos"]
        D["Deploy con<br/>aprobación manual"]
    end

    W --> API
    M --> API
    API --> PG
    API --> MG
    T --> D --> VPS
```
</details>

🔗 [Organización GymPro](https://github.com/PantechGympro)

---

## 🏫 Experiencia

<details>
<summary><b>💼 Desarrollador Full Stack y Líder Técnico — GymPro</b> · Ene 2026 – Actualidad</summary>
<br/>

- **Full Stack:** optimización de consultas de reportes (6 s → 2.5 s).
- **Scrum Master:** sprints de 2 semanas para un equipo de 4 desarrolladores, flujo de ramas y revisión de código por pull request.
- **Product Owner:** requerimientos con el cliente piloto, historias de usuario y priorización del backlog de 75 módulos.
</details>

<details>
<summary><b>🏛️ Desarrollador Full Stack — Dirección de TIC, UTVT</b> · May – Ago 2025</summary>
<br/>

Me integré a un sistema institucional heredado (8 meses de desarrollo previo) para dar seguimiento a la trayectoria académica de los estudiantes. Usa PHP con MVC, MySQL y control de acceso por roles.

- **Tutorías:** historial de seguimiento por estudiante.
- **Psicopedagogía:** canalización de estudiantes en riesgo, con acceso restringido por rol.
- **Talleres:** validación automática de la acreditación según el nivel educativo.
</details>

---

## 🛠️ Tecnologías

<p align="center">
  <b>Lenguajes y frameworks</b><br/><br/>
  <img src="https://skillicons.dev/icons?i=py,flask,ts,js,react,php,laravel,express&perline=8&theme=dark" />
</p>

<p align="center">
  <b>Bases de datos y DevOps</b><br/><br/>
  <img src="https://skillicons.dev/icons?i=postgres,mongodb,mysql,docker,githubactions,linux,git&perline=7&theme=dark" />
</p>

---

## 📜 Certificaciones

<p align="center">
  <img src="https://img.shields.io/badge/NDG-Linux%20Essentials-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/Cisco-CCNA%3A%20Switching%2C%20Routing%20%26%20Wireless-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white" />
</p>

---

## 📊 Estadísticas

<p align="center">
  <img src="https://streak-stats.demolab.com?user=MonkyFlip&theme=tokyonight&hide_border=true&locale=es&date_format=j%20M%5B%20Y%5D" alt="Racha de contribuciones" />
</p>

<!-- Tarjetas generadas por .github/workflows/summary-cards.yml -->
<p align="center">
  <img src="./profile-summary-card-output/tokyonight/1-repos-per-language.svg" width="49%" />
  <img src="./profile-summary-card-output/tokyonight/2-most-commit-language.svg" width="49%" />
</p>
<p align="center">
  <img src="./profile-summary-card-output/tokyonight/3-stats.svg" width="49%" />
  <img src="./profile-summary-card-output/tokyonight/4-productive-time.svg" width="49%" />
</p>

<!-- Gráfica 3D generada por .github/workflows/profile-3d.yml -->
<p align="center">
  <img src="./profile-3d-contrib/profile-night-rainbow.svg" width="100%" alt="Contribuciones en 3D" />
</p>

---

## 🐍 Mi actividad, devorada por una serpiente

<!-- La genera el workflow .github/workflows/snake.yml de este repo -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MonkyFlip/MonkyFlip/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/MonkyFlip/MonkyFlip/output/github-snake.svg" />
  <img alt="Serpiente comiéndose mi gráfica de contribuciones" src="https://raw.githubusercontent.com/MonkyFlip/MonkyFlip/output/github-snake-dark.svg" />
</picture>

---

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=16&duration=3000&pause=1000&color=BB9AF7&center=true&vCenter=true&width=500&lines=%C2%A1Gracias+por+visitar+mi+perfil!+%F0%9F%9A%80;git+commit+-m+%22nos+vemos+pronto%22" alt="Despedida" />
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7aa2f7,100:bb9af7&height=120&section=footer&animation=twinkling" width="100%" />
