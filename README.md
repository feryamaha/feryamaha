<div align="center">
  <img width="100%" src="https://raw.githubusercontent.com/feryamaha/feryamaha/refs/heads/main/capa-linkedin-github-fernando.jpg" />
</div>

<h1 align="center">Fernando Moreira</h1>
<p align="center"><strong>Desenvolvedor Full-Stack Pleno | React/Next.js · Node.js · TypeScript | IA aplicada e agentes</strong></p>

<br/>

Desenvolvedor Full-Stack TypeScript com foco em arquitetura limpa, segurança por padrão (OWASP) e desenvolvimento assistido por IA com método próprio: harness, skills, workflows e agentes com governança e revisão humana. Disponível para trabalho remoto, início imediato.

- **Frontend-first** → UI sólida antes de complexidade desnecessária
- **Arquitetura em camadas** → UI → Hooks → Services → BFF
- **Performance real** → RSC híbrido, edge caching, bundle mínimo
- **Segurança aplicada** → CSP strict-dynamic, HSTS, COOP/COEP, validação runtime, OWASP
- **Experiência premium** → pixel perfect, acessibilidade, animações suaves

---

## Projetos em destaque

- **[Harvestin](https://github.com/feryamaha/Harvestin)** — agregador de vagas de 20+ fontes com matching de currículo
- **[MapHunter](https://github.com/feryamaha/MapHunter)** — leads B2B sem site, enriquecimento de CNPJ, exportação
- **[Cifra-Tom](https://github.com/feryamaha/Cifra-Tom)** — plataforma de cifras com banco, autenticação, PWA e testes E2E
- **[Portfólio](https://hub-fernando-dev.vercel.app)** — hub-fernando-dev.vercel.app

---

## + Mentalidade de Engenharia

> "Componentes são detalhes. O que escala é arquitetura."

- Modelagem de UI em **design system** (tokens, composição, semântica)
- **Next.js + React** com **App Router + RSC híbrido**
- **BFF** com Route Handlers + **validação Zod** em runtime
- Estruturas de cache → revalidate, incremental hydration
- **Edge-first**: deploy, SSR, APIs e proteção de credenciais
- **Automação de qualidade**: lint, Prettier, Git hooks, pipelines

---

## + Segurança (OWASP)

- CSP strict-dynamic (nonce)
- HSTS + HTTPS obrigatório
- COOP/COEP (isolamento de contexto)
- X-Frame-Options: DENY
- Runtime validation com **Zod**
- **API Keys isoladas (server-only)**
- **CSR limitado apenas ao que precisa**

> **Frontend ≠ "tela bonita"**
> Frontend moderno é **engenharia de superfície**: UX, estado, rede, cache, risco e produção.

---

## 🛡️ Nemesis Defender

Origem do meu método de governança de agentes.

Sistema de **enforcement determinístico** para desenvolvimento assistido por IA, escrito em **Rust**. Construído ao longo de ~1 ano dentro de um projeto real de produção, evoluindo de regras em markdown → AST linter automático → três camadas independentes.

- **Camada 1** — Pretool Hook: intercepta comandos antes da execução (hard-gate)
- **Camada 2** — Content Scanner: AST + denylist + decoder recursivo, 12 visitors
- **Camada 3** — eBPF Kernel LSM (Linux): bloqueio de syscalls no kernel

> A ideia central: **não confiar que o modelo vai obedecer.** A camada bloqueia mesmo que ele seja enganado ou erre. Validado por ~1 ano em produção real — zero incidente de exclusão de arquivos sem permissão. Portável para Cursor, Windsurf, VS Code, Claude Code e Codex.

---

## + De onde venho

Antes de software, foram **17 anos em metrologia 3D** — precisão milimétrica, GD&T avançado e engenharia reversa. Não é trivial: é a origem de como penso código. Contratos explícitos, tolerância zero a 
ambiguidade e qualidade verificável vieram do background de metrologia para a arquitetura e a segurança.

Cursando Engenharia de Software na Estácio.

---

## + Contato

- **Portfólio**: https://hub-fernando-dev.vercel.app/
- **LinkedIn**: https://www.linkedin.com/in/feryamaha/
- **Twitter/X**: https://x.com/_feryamaha
- **GitHub**: https://hub-fernando-dev.vercel.app/
- **Nemesis_Defender**: https://dashboard-nemesis-defender.vercel.app/

---

> **"Meu trabalho é fazer produtos que as pessoas amam usar e que os times conseguem manter."**
