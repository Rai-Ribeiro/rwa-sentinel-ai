# RWA Sentinel & Compliance AI Constitution

## Core Principles

### I. TypeScript-First & High-Velocity
Todo o desenvolvimento será realizado em TypeScript e Next.js para maximizar a agilidade e a segurança de tipos. O uso de Rust/Anchor está explicitamente fora do escopo do MVP para priorizar a entrega da camada de inteligência e UX dentro do prazo de 27 dias.

### II. Spec-Driven Development (SSD)
A intenção precede a sintaxe. Nenhuma implementação de código deve ocorrer sem que a especificação (`spec.md`) e o plano técnico (`plan.md`) tenham sido validados e estejam em sincronia. O código é efêmero; a especificação é o produto real.

### III. Progressive Disclosure UX
A interface deve seguir o padrão de "revelação progressiva". Dados críticos de decisão (Score de Risco e Status de Prova de Reserva) devem estar "above the fold". Detalhes técnicos e grafos de fluxo devem ser acessíveis apenas via drill-down para reduzir a carga cognitiva.

### IV. Institution-Grade Security
A segurança é prioridade máxima para ativos regulamentados (RWAs). Chaves de API (Helius, Token Terminal) nunca devem ser expostas no client-side; toda lógica sensível deve residir em Supabase Edge Functions.

### V. Freshness & Observability
Blockchain é um "dado vivo". Todo componente de UI deve sinalizar sua recência com badges de status ("LIVE", "Atualizado há X min") e feedbacks de latência (skeletons e spinners) para processos de análise pesados.

## Technology & Design Standards

| Camada | Stack Recomendada |
| --- | --- |
| Frontend | Next.js (App Router), Tailwind CSS, Shadcn/UI |
| Dashboards | Tremor.so para métricas financeiras padronizadas (fees, revenue, multiples) |
| Backend | Supabase (Auth, Postgres, Edge Functions, Realtime) |
| Solana Data | Helius Unified API e `@solana/web3.js` |

### Compliance Standards
Aderência estrita à Solana Incident Response Network para reporte de riscos.  
Implementação de Prova de Reserva (PoR) transparente para ativos como XAUm e USDPT.

## Development Workflow (SSD Lifecycle)
1. Governança: Atualização deste arquivo para mudanças de diretriz.
2. Especificação: Definição do "O Quê" em `spec.md`.
3. Plano Técnico: Definição da stack e arquitetura em `plan.md`.
4. Tarefas: Quebra em lista acionável no `tasks.md`.
5. Execução: Implementação técnica validada contra a constituição.

## Governance
Esta Constituição precede qualquer outra prática ou sugestão da IA. Mudanças estruturais exigem atualização deste documento. O Codex deve verificar a conformidade com estes princípios em cada resposta e Pull Request.

**Version**: 1.0.0 | **Ratified**: 2026-04-13 | **Last Amended**: 2026-04-13
