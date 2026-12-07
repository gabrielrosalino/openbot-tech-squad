---
name: tech-stack-selection
description: Seleciona linguagens, frameworks, bancos e serviços de forma justificada e proporcional ao problema. Use em projetos novos, ao adicionar componente relevante ou quando o usuário não especificou a stack.
---

# Tech Stack Selection

## Ordem de prioridade dos critérios
1. **Restrições explícitas do usuário** (stack existente, empresa, hospedagem) — inegociáveis sem o usuário.
2. **Stack já existente no projeto** — consistência vence novidade.
3. **Adequação ao problema** (tempo real, CPU-bound, mobile, ML, etc.).
4. **Maturidade e ecossistema** (manutenção ativa, segurança, docs, comunidade).
5. **Operabilidade** (o SRE consegue implantar, observar e manter?).
6. **Custo** (licença, infra, serviços gerenciados).

## Defaults da squad (quando não há restrição)
| Necessidade | Default | Alternativas comuns |
|---|---|---|
| Web app full-stack | TypeScript · Next.js · PostgreSQL | Remix, SvelteKit |
| API de alta produtividade | TypeScript (Fastify/NestJS) ou Python (FastAPI) | Go, Kotlin/Spring |
| Serviços de alta performance/concorrência | Go | Rust, Java |
| Dados/ML/automação | Python | — |
| Mobile multiplataforma | React Native (Expo) | Flutter |
| Banco relacional | PostgreSQL | MySQL, SQLite (local/embarcado) |
| Cache/fila simples | Redis | — |
| Fila/eventos robustos | Serviço gerenciado do provedor (SQS/PubSub) | Kafka (só com volume que justifique) |
| Infra | Contêiner (Docker) + IaC (Terraform/OpenTofu) | Serverless para cargas esporádicas |
| CI/CD | GitHub Actions | GitLab CI |

## Procedimento
1. Liste requisitos que a stack precisa atender.
2. Compare 2–3 opções em tabela com os critérios acima.
3. Verifique licença e status de manutenção das dependências principais.
4. Registre em ADR. Informe o Orquestrador se a escolha gera custo recorrente (ele confirma com o usuário).

## Anti-padrões
- Escolher tecnologia por novidade.
- Misturar linguagens sem necessidade.
- Dependências abandonadas ou com licença incompatível (ex.: AGPL num produto fechado sem ciência do usuário).
