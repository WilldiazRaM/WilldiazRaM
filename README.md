<!-- ══════════════════════ HEADER ══════════════════════ -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=210&section=header&text=Williams%20D%C3%ADaz%20Santander&fontColor=ffffff&fontSize=42&fontAlignY=34&desc=Full-Stack%20%C2%B7%20Cloud%20%C2%B7%20Seguridad%20aplicada&descAlignY=54&descSize=20" width="100%"/>

**Ingeniero en Informática · Desarrollador Full-Stack & Cloud · Santiago, Chile**

<p>
  <a href="https://www.linkedin.com/in/williams-diaz-450749247/">
    <img src="https://img.shields.io/badge/LinkedIn-Conectemos-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:willdiazsantander@gmail.com">
    <img src="https://img.shields.io/badge/Email-Escr%C3%ADbeme-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
</p>

</div>

---

## 👨‍💻 Sobre mí

Ingeniero en Informática (Duoc UC, titulado en diciembre de 2025). Diseño, despliego y opero software en producción: plataformas web para **+1.000 usuarios**, APIs REST, bases de datos SQL y despliegue en **Google Cloud**.

Trabajo de extremo a extremo (backend, frontend, datos y nube) con **seguridad aplicada** y **control de cambios en producción**. En 2024 reporté vulnerabilidades en infraestructura crítica a nivel nacional mediante divulgación responsable al [**CSIRT** de Chile](image/REPORTE_CSIRT.md).

Uso asistentes y agentes de IA para acelerar el desarrollo, siempre revisando cada cambio, con permisos mínimos y sin exponer secretos ni credenciales a modelos de terceros.

> 🎯 **Disponible para postulaciones formales** (Analista Desarrollador, Full-Stack, Backend) **y para proyectos freelance.**

---

## 🤝 ¿Qué puedo hacer por tu equipo o negocio?

| Necesidad | Lo que entrego |
| :--- | :--- |
| **Sitio web que genere clientes** | Sitio rápido (Next.js), SEO técnico y local, analítica propia y captación de leads con alertas. |
| **Plataforma o sistema a medida** | Backend + frontend + base de datos, con autenticación, roles y despliegue continuo. |
| **Migración y operación en la nube** | Despliegue en Google Cloud (Cloud Run, Cloud SQL), CI/CD, alertas y respaldos. |
| **Datos y automatización** | ETL desde Excel o sistemas legados a PostgreSQL, paneles de indicadores y automatización de procesos. |

📩 Escríbeme a **willdiazsantander@gmail.com** o por [LinkedIn](https://www.linkedin.com/in/williams-diaz-450749247/).

---

## 🚀 Proyectos destacados

### 🚗 [Lubricentro Esquivel](https://www.lubricentroesquivel.cl/) — *Plataforma web, CRM y WhatsApp en Google Cloud* `en producción`
Plataforma para un taller automotriz: sitio de alto rendimiento, captación de clientes particulares y de flotas (B2B), y base de datos para fidelizar clientes.

- **Sitio y SEO local:** Next.js 16, React 19, TypeScript y Tailwind v4, con JSON-LD (AutoRepair/LocalBusiness), sitemap, blog con schema, landing para convenios de flotas y Core Web Vitals en verde.
- **Captación y analítica propia:** eventos first-party hacia una API con PostgreSQL, scoring de leads, panel de administración protegido con embudo y alertas operativas por Telegram. Reservas públicas con firma HMAC.
- **Seguridad:** CSP y headers estrictos sin romper integraciones de terceros (Google Maps), gestión de secretos y WAF en el borde.
- **Arquitectura en Google Cloud:** migración de Vercel/Neon a Cloud Run, Cloud SQL (PostgreSQL), Secret Manager y Cloud Scheduler; CI/CD desde GitHub con Workload Identity Federation y Cloudflare (DNS, Worker y WAF) al frente.
- **Datos y operación:** modelo relacional con migraciones SQL versionadas, ETL desde el software legado del taller y control de cambios en producción con plan de reversa.
- **WhatsApp Business (Meta Cloud API)** `piloto`: plantillas, webhooks firmados, envíos en tandas con tope diario, consentimiento y exclusión «No Molestar» (SERNAC).

`Next.js` `React` `TypeScript` `PostgreSQL` `Google Cloud` `Cloudflare` `WhatsApp Cloud API`

<br>

### 🌐 [SINTEREC](https://sinterec.cl) — *Plataforma web de organización sindical* `en producción`
App web full-stack para **+1.000 socios activos**, desarrollada y operada como único desarrollador.

- Arquitectura desacoplada con **CI/CD** y despliegue continuo.
- Backend seguro: **JWT + bcrypt**, control de roles, **rate limiting**, CSP/Helmet.
- Migración productiva **PostgreSQL → MySQL/MariaDB** sin pérdida de datos.
- Endpoints de **telemetría** (métricas JSON) para monitorear latencia y estados HTTP.
- Administración del backend en servidor Linux, integración segura de SMTP/FTP y lanzamiento por etapas.

`Node.js` `Express` `React` `MySQL` `Linux` `CI/CD`

<br>

### ⚡ [IVS Energy](https://ivsenergy.cl) — *Web corporativa y SEO técnico* `en producción`
Sitio de una empresa de ingeniería eléctrica, optimizado para captación orgánica.

- **TTFB de 1,13 s a menos de 0,2 s** en móvil, migrando a **SSG con Next.js 14**.
- SEO técnico: **JSON-LD (Schema.org)**, sitemap dinámico y cluster geográfico por comunas.
- **Core Web Vitals en verde** y analítica de conversión (GA4 / Vercel Analytics).

`Next.js 14` `TypeScript` `Tailwind CSS` `Vercel`

<br>

### 🔋 AhorraLuz — *Proyecto de título (Duoc UC)*
Plataforma de análisis de consumo energético con modelo predictivo: arquitectura MVT (Django), **ETL** y **Data Warehouse** (hechos y dimensiones), modelo de consumo y dashboard en **Power BI**.

`Django` `Python` `PostgreSQL` `ETL` `Power BI`

<br>

### 🛡️ Kyrios Grid Shield — *SOC SaaS Zero Trust* `MVP en desarrollo`
Prototipo de plataforma de seguridad Zero Trust en **Azure** (monorepo): React (frontend), FastAPI (gateway) y Node.js (microservicio de autenticación). Unifica **Microsoft Entra ID** y **Google OAuth** en un token interno único, con MFA TOTP y telemetría/DLP.

`FastAPI` `React` `Node.js` `Azure` `OAuth2/OIDC`

---

## 🛠️ Stack tecnológico

<div align="center">
  <img src="https://skillicons.dev/icons?i=nodejs,express,python,fastapi,django,typescript,react,nextjs,tailwind,postgres,mysql,gcp,cloudflare,azure,githubactions,linux,bash,git&perline=9" alt="Skills"/>
</div>

| Área | Tecnologías |
| :--- | :--- |
| **Backend y APIs** | Node.js (Express), Python (FastAPI, Django), TypeScript, APIs REST, JWT/OAuth 2.0, WhatsApp Cloud API |
| **Frontend** | React, Next.js (SSG/SSR), Tailwind CSS, Core Web Vitals, SEO técnico |
| **Datos** | PostgreSQL, MySQL/MariaDB, SQL, migraciones versionadas, ETL |
| **Cloud y DevOps** | Google Cloud (Cloud Run, Cloud SQL, Secret Manager, Cloud Scheduler), Cloudflare, Azure, Linux/Bash, Git/GitHub, CI/CD |

---

## 🔒 Seguridad aplicada

| Área | Prácticas |
| :--- | :--- |
| **Autenticación y acceso** | JWT + bcrypt, OAuth2/OIDC, MFA TOTP, expiración de tokens, control de roles. |
| **Hardening de backend** | Cabeceras HTTP (CSP, HSTS), rate limiting, validación de entradas, manejo seguro de errores, gestión de secretos. |
| **Análisis de red** | Nmap, Wireshark y mitmproxy en entornos controlados. |
| **Referencia** | OWASP Top 10. |
| **Operación** | Control de cambios en producción, alertas y respaldos. |

> 🧭 **Enfoque:** prevención, observabilidad y reducción de la superficie de ataque.

---

## 🎓 Formación

- 🎓 **Ingeniería en Informática** — Duoc UC (titulado en diciembre de 2025)
- 📗 **Codecademy:** Back-End Engineer Career Path, SQL, Fundamentals of Cybersecurity
- 🤖 **Machine Learning Essentials with Python** — Universidad de Chile

---

## 📬 ¿Trabajamos juntos?

Estoy disponible para **oportunidades laborales** como Analista Desarrollador, Full-Stack o Backend, y para **proyectos freelance** de sitios web, plataformas a medida y despliegue en la nube.

<div align="center">

<a href="mailto:willdiazsantander@gmail.com">
  <img src="https://img.shields.io/badge/📧%20Cont%C3%A1ctame-willdiazsantander@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>
<a href="https://www.linkedin.com/in/williams-diaz-450749247/">
  <img src="https://img.shields.io/badge/💼%20LinkedIn-Williams%20D%C3%ADaz-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>

<br><br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" width="100%"/>

</div>
