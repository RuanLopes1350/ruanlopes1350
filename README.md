<div align="center">

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:0f0f0f,25:1a0a2e,50:16213e,75:0f3460,100:0f0f0f&height=200&section=header&text=RUAN%20LOPES&fontSize=60&fontColor=00fff5&fontAlignY=35&desc=Back-end%20%2F%20Full%20Stack&descAlignY=58&descSize=20)

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=500&size=22&duration=3000&pause=1000&color=FF00FF&center=true&vCenter=true&width=600&lines=%3E_+Node.js+%2B+TypeScript;%3E_+Docker+Swarm+%2B+Observabilidade;%3E_+Learning+by+Building" alt="Node.js, TypeScript, Docker Swarm" />

<a href="https://ruanlopes.is-a.dev/"><img src="https://img.shields.io/badge/-Portfólio-0d1117?style=for-the-badge&logo=googlechrome&logoColor=00fff5" alt="Portfólio" /></a>
<a href="https://www.linkedin.com/in/ruan-lopes-1350s"><img src="https://img.shields.io/badge/-LinkedIn-0d1117?style=for-the-badge&logo=linkedin&logoColor=ff00ff" alt="LinkedIn" /></a>
<a href="mailto:intel.spec.lopes@gmail.com"><img src="https://img.shields.io/badge/-E--mail-0d1117?style=for-the-badge&logo=gmail&logoColor=00fff5" alt="E-mail" /></a>

> 💬 *"Não busco reinventar a roda. Busco construir sistemas que funcionem."*

</div>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">

## 👨‍💻 `Sobre Mim`

Sou desenvolvedor back-end / full stack de Vilhena (RO), aberto a trabalho remoto, híbrido ou relocação. Gosto de acompanhar o sistema inteiro: da modelagem do banco até o cluster em que ele roda.

- 🎓 Análise e Desenvolvimento de Sistemas no IFRO (2024–2026)
- 🌎 Português nativo e inglês avançado (C1)

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">

## 💼 `Experiência`

### Analista de Sistemas, Infraestrutura · Grupo Netway `2026 – atual`
- Projetei e implantei um cluster Docker Swarm com 9 VMs distribuídas entre cidades de RO e MT
- Configurei Traefik, registry privado e armazenamento compatível com S3 (Garage)
- Criei a stack de observabilidade com Prometheus, Grafana, Loki e alertas por e-mail

### Desenvolvedor Júnior · FSLab / IFRO `2025 – 2026`
- Pipelines de ETL em Python com Apache Airflow para o portal de transparência IFRO Dados
- Data warehouse em PostgreSQL com SQL puro
- Dashboards responsivos e acessíveis em Next.js e TypeScript

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">

## 🦅 `Ecossistema Hermes`

> **Gateway multi-tenant de e-mails transacionais**, em uso em projetos meus e de outro desenvolvedor.

<div align="center">
<table>
<tr>
<td width="33%" align="center"><a href="https://github.com/RuanLopes1350/hermes-api"><img src="https://raw.githubusercontent.com/RuanLopes1350/hermes-front/refs/heads/main/public/API.png" width="100%" alt="hermes-api" /><br><b>⚙️ API</b></a></td>
<td width="33%" align="center"><a href="https://github.com/RuanLopes1350/hermes-front"><img src="https://raw.githubusercontent.com/RuanLopes1350/hermes-front/refs/heads/main/public/FRONTEND.png" width="100%" alt="hermes-front" /><br><b>💻 Painel</b></a></td>
<td width="33%" align="center"><a href="https://github.com/RuanLopes1350/hermes-client"><img src="https://raw.githubusercontent.com/RuanLopes1350/hermes-front/refs/heads/main/public/SDK.png" width="100%" alt="hermes-client" /><br><b>📦 SDK</b></a></td>
</tr>
</table>
</div>

- Envio assíncrono com workers BullMQ/Redis, separado da resposta HTTP
- API Keys com hash Argon2id e tokens sensíveis cifrados com AES-256-GCM
- Webhooks assinados com HMAC-SHA256 e rotação de chaves sem downtime
- Templates MJML com edição ao vivo no painel
- SDK com suporte a ESM e CJS, retentativas e erros tipados

[![npm](https://img.shields.io/npm/v/@ruanlopes1350/hermes-client?style=flat-square&logo=npm&label=hermes-client&color=ff00ff&labelColor=0d1117)](https://www.npmjs.com/package/@ruanlopes1350/hermes-client)

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">

## 🚀 `Outros Projetos`

<table>
<tr>
<td width="50%" valign="top">

### [🛰️ SICAM](https://github.com/RuanLopes1350/sicam-api)

Cartas-imagem de desmatamento a partir de satélite, com detecção por ΔNDVI. Em desenvolvimento para o Batalhão de Polícia Ambiental. ([front](https://github.com/RuanLopes1350/sicam-front))

`Fastify` `Next.js` `PostgreSQL` `BullMQ` `MapLibre`

</td>
<td width="50%" valign="top">

### [🖥️ fs-ssh](https://github.com/RuanLopes1350/fs-ssh)

Cliente SSH/SFTP para Windows, Linux e macOS, com identidade visual por conexão e dados apenas locais.

`Tauri` `Rust` `React` `SQLite`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [🎵 Amphion](https://github.com/RuanLopes1350/amphion)

App desktop que baixa áudio e vídeo do YouTube e normaliza o volume (EBU R128), com fila em tempo real.

`Tauri` `Rust` `React`

</td>
<td width="50%" valign="top">

### [🏋️ Spotter](https://github.com/RuanLopes1350/spotter-mobile)

App Android de treinos que conecta alunos e personal trainers, com chat e gráficos de evolução. ([API](https://github.com/RuanLopes1350/spotter-api))

`Kotlin` `Jetpack Compose` `TypeScript`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [🎉 IFRO Events](https://github.com/RuanLopes1350/mural-api)

Plataforma de divulgação de eventos institucionais, com exibição em totem e QR Code. ([front](https://github.com/RuanLopes1350/mural-front))

`Express` `MongoDB` `Jest` `Swagger`

</td>
<td width="50%" valign="top">

### 🤖 Bot para WhatsApp

Em uso em grupos há mais de um ano: moderação, mídia, stickers e várias instâncias separadas.

`Node.js` `Baileys`

</td>
</tr>
</table>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">

## ⚡ `Tech Stack`

<div align="center">

**Back-end e Front-end**

<img src="https://go-skill-icons.vercel.app/api/icons?i=ts,js,nodejs,express,fastify,nextjs,react,tailwind,python,rust,kotlin&theme=dark" alt="TypeScript, JavaScript, Node.js, Express, Fastify, Next.js, React, Tailwind, Python, Rust, Kotlin" />

**Dados e Filas**

<img src="https://go-skill-icons.vercel.app/api/icons?i=postgres,redis,mongodb,sqlite&theme=dark" alt="PostgreSQL, Redis, MongoDB, SQLite" />

**Infraestrutura e Ferramentas**

<img src="https://go-skill-icons.vercel.app/api/icons?i=docker,traefik,prometheus,grafana,linux,git,github,gitlab&theme=dark" alt="Docker, Traefik, Prometheus, Grafana, Linux, Git, GitHub, GitLab" />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0f0f,25:1a0a2e,50:16213e,75:0f3460,100:0f0f0f&height=120&section=footer" alt="" />

</div>
