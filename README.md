<!-- If you're reading the raw markdown: you're my kind of person. Say hi. -->

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&height=44&pause=1200&color=D4A373&center=true&vCenter=true&width=640&lines=Hi%2C+I'm+Gonzalo+%F0%9F%91%8B;Full+Stack+Developer;Web+%C2%B7+Desktop+%C2%B7+Mobile+%C2%B7+Games;SOLID+by+design%2C+not+by+slogan" width="640" height="44" alt="Hi, I'm Gonzalo. Full Stack Developer." />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/goblin-dark.svg" />
  <img src="assets/goblin.svg" width="560" height="60" alt="A pixel goblin emerges from a portal, pulls out a laptop, codes for a while, looks around and leaps into another portal" />
</picture>

<br/>

<a href="https://mi-portafolio-gonzalo.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
<a href="https://www.linkedin.com/in/gonzalo-martinez-garcia-dev"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://gonzaloapps.es/"><img src="https://img.shields.io/badge/Gonzalo_Apps-D4A373?style=for-the-badge&logo=googleplay&logoColor=black" alt="Gonzalo Apps" /></a>
<img src="https://img.shields.io/badge/Open_to_work-2EA043?style=for-the-badge" alt="Open to work" />

</div>

```console
$ whoami
gonzalo — full stack developer · Palma de Mallorca, Spain 🏝️

$ cat about.txt
I build complete applications for the web, desktop and mobile, and the
infrastructure they run on. Systems and networking background, so I like
knowing what happens below the framework too. I learn quickly and adapt
to new technologies.

$ cat now.txt
building a 2D sandbox game in Godot 🎮
```

## 🧭 How I build

```yaml
# ~/.config/gonzalo/principles.yml
architecture: hexagonal        # domain at the core, I/O at the edges
frontend:     feature-sliced   # each slice owns its feature, no spaghetti imports
solid:
  srp: one reason to change, not one verb
  ocp: new case means new code; proven logic stays untouched
  lsp: implementations honor the contract, no surprise errors
  isp: small interfaces, zero "not supported"
  dip: the domain depends on abstractions, never on the database
dry:        about knowledge, not about similar-looking lines
tests:      part of the feature, not an afterthought
dead_code:  0                  # every change removes what it replaces
decisions:  documented         # ADRs, runbooks, diagrams
```

## 🚀 Projects

| Project | What it is | Built with | Links |
|---|---|---|---|
| [**Quotidia**](https://gonzaloapps.es/apps/quotidia/) | Offline-first daily planner for Android with native lock-screen alarms | Flutter · Dart · Kotlin · Pigeon · Drift | [Site](https://gonzaloapps.es/apps/quotidia/) · [Google Play](https://play.google.com/store/apps/details?id=com.quotidia.app) |
| [**License Generator**](https://github.com/gonzapersonalsite/license-generator-docs) | Offline desktop tool for issuing & verifying RSA-2048 software licenses | C# · .NET 10 · Avalonia UI · RSA-2048 | [Docs](https://github.com/gonzapersonalsite/license-generator-docs) · [Releases](https://github.com/gonzapersonalsite/license-generator-docs/releases/latest) |
| [**Gonzalo Apps**](https://gonzaloapps.es/) | Bilingual app hub generated deterministically in Dart with zero JS & `llms.txt` twins | Dart · Cloudflare Pages · HTML/CSS | [Site](https://gonzaloapps.es/) |
| [**Portfolio**](https://mi-portafolio-gonzalo.vercel.app/) | Bilingual static portfolio with its own hand-written design system, build-time `llms.txt` & Markdown twins | React · TypeScript · CSS · FSD · Vitest | [Live](https://mi-portafolio-gonzalo.vercel.app/) · [Repo](https://github.com/gonzapersonalsite/portfolio) |
| [**NutriManager**](https://github.com/gonzapersonalsite/nutrimanager-docs) | Desktop clinic suite for nutritionists: patient records, weekly diets & PDF reports | C# · .NET 8 · Avalonia UI · EF Core · SQLite | [Docs](https://github.com/gonzapersonalsite/nutrimanager-docs) |
| [**Kanban Board**](https://github.com/gonzapersonalsite/kanban-board-app) | Multi-board planner with drag & drop, calendar view & JSON backups | React · TypeScript · Zustand · FSD | [Live](https://kanban-board-app-kappa.vercel.app/) · [Repo](https://github.com/gonzapersonalsite/kanban-board-app) |
| [**Pokédex**](https://github.com/gonzapersonalsite/pokedex) | Installable offline-ready PWA with type filters & evolution chains | React · TanStack Query · Tailwind · Workbox | [Live](https://pokedex-pokeapi-gonzalo.vercel.app/) · [Repo](https://github.com/gonzapersonalsite/pokedex) |

Upstream: two merged pull requests to the [alarm](https://github.com/gdelataillade/alarm) Flutter plugin: a ringing alarm shown on the app's own activity ([#410](https://github.com/gdelataillade/alarm/pull/410)) and a snooze action on the alarm notification ([#411](https://github.com/gdelataillade/alarm/pull/411)).

## 🧰 Toolbox

<p>
  <b>Frontend</b><br/>
  <img src="https://skillicons.dev/icons?i=react,angular,ts,js,html,css,vite,materialui,tailwind,bootstrap,vue,vitest" alt="React, Angular, TypeScript, JavaScript, HTML, CSS, Vite, Material UI, Tailwind CSS, Bootstrap, Vue, Vitest" />
</p>
<p>
  <b>Backend</b><br/>
  <img src="https://skillicons.dev/icons?i=java,spring,hibernate,nodejs,postgres,mongodb,sqlite" alt="Java, Spring Boot, Hibernate, Node.js, PostgreSQL, MongoDB, SQLite" />
</p>
<p>
  <b>Mobile, desktop & games</b><br/>
  <img src="https://skillicons.dev/icons?i=flutter,dart,kotlin,cs,dotnet,godot" alt="Flutter, Dart, Kotlin, C#, .NET, Godot" />
</p>
<p>
  <b>Infra & tooling</b><br/>
  <img src="https://skillicons.dev/icons?i=docker,nginx,linux,bash,powershell,py,githubactions,git,cloudflare,vercel" alt="Docker, Nginx, Linux, Bash, PowerShell, Python, GitHub Actions, Git, Cloudflare, Vercel" />
  <br/>
  <img src="https://img.shields.io/badge/Proxmox_VE-E57000?style=flat-square&logo=proxmox&logoColor=white" alt="Proxmox VE" />
  <img src="https://img.shields.io/badge/Forgejo_Actions-FB923C?style=flat-square&logo=forgejo&logoColor=white" alt="Forgejo Actions" />
</p>

<details>
<summary><b>🇪🇸 Leer en español</b></summary>

<br/>

**Hola, soy Gonzalo**, desarrollador full stack en Palma de Mallorca. Construyo aplicaciones completas para web, escritorio y móvil, y también la infraestructura donde corren. Vengo de sistemas y redes, así que me gusta entender lo que pasa por debajo del framework. Aprendo rápido y me adapto a nuevas tecnologías.

**Cómo construyo:** arquitectura hexagonal (el dominio en el centro, la E/S en los bordes), Feature-Sliced Design en el frontend, SOLID aplicado de forma verificable, DRY sobre conocimiento y no sobre líneas parecidas, tests como parte de la funcionalidad, cero código muerto y decisiones documentadas en ADRs.

**Ahora mismo:** construyendo un juego sandbox 2D en Godot.

**Proyectos:** [Quotidia](https://gonzaloapps.es/apps/quotidia/) (planificador diario offline-first en Flutter + Kotlin), [License Generator](https://github.com/gonzapersonalsite/license-generator-docs) (emisión y verificación de licencias RSA-2048 en .NET 10 + Avalonia), [Gonzalo Apps](https://gonzaloapps.es/) (escaparate bilingüe con generador estático propio en Dart y gemelos `llms.txt`), [Portafolio](https://mi-portafolio-gonzalo.vercel.app/) (React + TypeScript bajo FSD, con sistema visual propio en CSS), [NutriManager](https://github.com/gonzapersonalsite/nutrimanager-docs) (gestión clínica para nutricionistas en .NET 8 + Avalonia), [Kanban Board](https://kanban-board-app-kappa.vercel.app/) y [Pokédex](https://pokedex-pokeapi-gonzalo.vercel.app/).

**Upstream:** dos pull requests aceptadas en el plugin de Flutter [alarm](https://github.com/gdelataillade/alarm): mostrar la alarma sonando en una actividad propia de la app ([#410](https://github.com/gdelataillade/alarm/pull/410)) y una acción de posponer en la notificación ([#411](https://github.com/gdelataillade/alarm/pull/411)).

¿Hablamos? → [Portfolio](https://mi-portafolio-gonzalo.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/gonzalo-martinez-garcia-dev) · [Gonzalo Apps](https://gonzaloapps.es/)

</details>
