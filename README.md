# André Luis

**Desenvolvedor Full Stack · Vue/Nuxt, TypeScript, Supabase/Postgres e Python (FastAPI)**  
Caçapava, SP · [LinkedIn](https://www.linkedin.com/in/andreluisdasilvadavid/) · andreluisdasilvadavid@gmail.com

Construo aplicações web de ponta a ponta: interface, banco com regras de acesso, testes automatizados e CI/CD. Meu projeto principal foi feito para uma cliente real e já está no ar. Desenvolvo com assistentes de IA (Claude Code e Codex), mas cada mudança passa por testes, CI e revisão antes de entrar na `main`.
### Agora
- **Construindo:** a versão 1.1 da [Agenda da Rachel](https://github.com/AndreLuisdev1/nail-designer-plataform) e o [app de estudos para concursos](https://github.com/AndreLuisdev1/app-estudos-concurso)
- **Aberto a:** vagas de desenvolvedor Full Stack

## Projetos em destaque

### [Agenda da Rachel](https://github.com/AndreLuisdev1/nail-designer-plataform): agendamento online para uma nail designer
A cliente escolhe o serviço e marca um horário livre sem trocar mensagens. A dona cuida da agenda, dos serviços e das clientes num painel com senha e TOTP.
- O banco calcula os horários livres e impede reserva dupla com lock e uma restrição `EXCLUDE`, provadas por um teste de concorrência entre sessões reais
- RLS em todas as tabelas, LGPD (exclusão de conta com anonimização da ficha) e backup diário criptografado
- 287 testes Vitest, 115 testes Playwright com axe e 683 verificações pgTAP, rodando no CI a cada pull request
- **Stack:** Nuxt 4, Vue 3, TypeScript, Tailwind v4, shadcn-vue, Supabase (Postgres, RLS, Edge Functions), Cloudflare Workers, GitHub Actions
Site no ar: [Ver o site](https://rachelferreira-nails.rachel-ferreira-nails.workers.dev) 

### [App de estudos para concursos](https://github.com/AndreLuisdev1/app-estudos-concurso): PWA de questões com gamificação *(em desenvolvimento)*
Quem estuda sobe os próprios materiais (PDFs, edital, provas anteriores). O app mostra questões no estilo da banca, cada uma com gabarito e o trecho do material que a sustenta, e acompanha o desempenho por matéria.
- Busca semântica nos materiais com pgvector, citações conferidas por código e estudo offline (PWA)
- Meta diária, sequência de dias e conquistas no estilo Duolingo, com as regras aplicadas no servidor
- Testes com pgTAP, Vitest, Deno e Playwright, e pull requests com CI obrigatório
- **Stack:** Nuxt 4, Vue 3, TypeScript, Tailwind v4, Chart.js, Supabase (Postgres, pgvector, Edge Functions em Deno)

### [Math Solver](https://github.com/AndreLuisdev1/math-solver-plataform): calculadora com resolução passo a passo *(em desenvolvimento)*
Editor visual de fórmulas que mostra cada etapa do cálculo, com resultados exatos (frações) e histórico salvo.
- Parser próprio, sem `eval`, com testes do motor de cálculo e testes de navegador no Playwright
- CI com varredura de segredos (gitleaks), auditoria de dependências e entrega das imagens Docker
- **Stack:** Vue 3, MathLive, Python (FastAPI), PostgreSQL (JSONB), Docker Compose, GitHub Actions

### [Cine.Pass](https://github.com/AndreLuisdev1/event-ticket-platform): venda e validação de ingressos de cinema *(em revisão)*
Projeto anterior, escrito à mão, com áreas separadas para cliente e organizador, reserva de assentos, QR Code e integração com a API do TMDB.
- **Stack:** Python (FastAPI), MySQL, JWT, React 19, TypeScript, Material UI, Docker

## Tecnologias
- **Front-end:** Vue 3, Nuxt 4, React, Next, TypeScript, Tailwind CSS, shadcn-vue, Material UI
- **Back-end e dados:** Supabase, PostgreSQL (RLS, pgTAP, pgvector), Python com FastAPI, Java com Spring, C# com .NET, PHP com Laravel, MySQL
- **Qualidade e entrega:** Vitest, Playwright, axe, GitHub Actions, Docker, Cloudflare Workers, Vercel

## Como trabalho com IA
Uso o Claude Code e o Codex como pares de programação, com regras do projeto versionadas (`CLAUDE.md` e `AGENTS.md`), skills e revisões de segurança e de LGPD. A IA escreve rascunhos. A `main` só aceita pull request com testes e CI verdes, e eu reviso e decido o que entra.

---
*English: Full stack developer (Vue/Nuxt, TypeScript, Supabase, FastAPI) based in Brazil. Open to opportunities. Reach me on [LinkedIn](https://www.linkedin.com/in/andreluisdasilvadavid/).*
