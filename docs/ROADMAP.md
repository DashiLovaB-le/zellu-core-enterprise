# Roadmap — Zēllu

> **Fonte única de status do produto.** Se algo está pendente, está aqui. Se não está aqui, não está planejado.
> **Última revisão:** 2026-12-14

Detalhes de _como_ fazer cada item ficam nos planos em [`planos/`](./planos/). Este arquivo só diz **o quê**, **em que ordem** e **em que estado**.

---

## Como manter este arquivo

- Ao concluir um item, mova-o para **Concluído** com a data (AAAA-MM) e o artefato principal (arquivo, migration ou PR).
- Item novo entra em **Agora**, **Próximo** ou **Depois**, nunca em um arquivo de TODO separado.
- Trabalho grande ganha um plano em `planos/` e uma linha aqui apontando para ele.
- Atualize a data de **Última revisão** no topo sempre que mexer.
- Não numere fases: a numeração antiga (Fases 0–24) conflitava entre documentos. Use temas.

---

## Agora — débitos que bloqueiam piloto

| Item                                                                          | Contexto                                                                                                                                                                                                   | Estado                    |
| ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------- |
| Corrigir testes quebrados em `src/lib/__tests__/prioridades-producao.test.ts` | `IA pede ZDR` procura `data_collection: "deny"` em `llm-config.server.ts`, mas o cliente OpenRouter foi extraído; `migration 010 força RLS` procura o arquivo antigo (hoje `011_hardening_sessao_rls.sql`) | 🔴 3 falhas em 2026-12-14 |
| Self-test de RLS no Postgres falhando                                         | `RLS no Postgres > self-test de FORCE RLS e isolamento` retorna erro com env de service role: verificar se as migrations recentes estão no remoto                                                          | 🔴                        |
| Aplicar migrations `018`–`023` no Supabase remoto                             | Leads da landing, fatores de trabalho, relatório mensal RH, tamanho da empresa                                                                                                                             | ⚪ a confirmar            |
| Histórico `supabase_migrations` local × remoto (000–007)                      | Desalinhado; risco de `repair` × benefício baixo                                                                                                                                                           | ⚪ débito aceito          |
| Secrets do GitHub: `APP_URL`, `CRON_SECRET`                                   | Necessários para `retention.yml` e `monthly-report.yml`                                                                                                                                                    | ⚪ a confirmar            |
| Env de produção na Vercel                                                     | Resend, `LEADS_TO_EMAIL`, URLs canônicas — ver [`tecnico/DEPLOY-PLAYBOOK.md`](./tecnico/DEPLOY-PLAYBOOK.md)                                                                                                | ⚪ a confirmar            |
| UI Admin para convidar o 1º manager de uma empresa                            | Hoje é operação manual via API/script                                                                                                                                                                      | 🟡 gap operacional        |

## Próximo — produto e qualidade

| Item                                              | Contexto                                                                                                                                         | Estado            |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------- |
| Teste de percepção "enterprise" com pessoas reais | Antigo 16.4                                                                                                                                      | ⏳                |
| Proposta comercial final                          | Rascunho em [`comercial/PROPOSTA-COMERCIAL.md`](./comercial/PROPOSTA-COMERCIAL.md); landing pública já cumpre parte                              | 🟡                |
| Poses de Pipoca e Zeca                            | Chico e Amora completos (9 poses, incl. `concern`); Pipoca/Zeca usam fallback. Plano: [`planos/CHAT-PERSONAGEM.md`](./planos/CHAT-PERSONAGEM.md) | ⏳ aguarda assets |
| Ícones de ação "soft" (edit, check, close…)       | Ainda Material Symbols                                                                                                                           | ⏳                |
| Ampliar E2E além do smoke                         | Hoje só `e2e/smoke.spec.ts` (login, cookie, headers, disclaimer)                                                                                 | ⏳                |
| Mais testes nas áreas críticas                    | k-anonimato RH, detecção de crise, permissões/RLS                                                                                                | ⏳                |
| Monitoramento além de `system_logs`               | Alertas de erro em produção                                                                                                                      | ⏳                |

## Depois — evolução

| Item                                                 | Contexto                                                                                                                                                               |
| ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Motor de Inteligência Emocional (ML + IA generativa) | Desbloqueado: as prioridades de produção que o bloqueavam foram entregues. Plano: [`planos/MOTOR-INTELIGENCIA-EMOCIONAL.md`](./planos/MOTOR-INTELIGENCIA-EMOCIONAL.md) |
| White-label por empresa                              | Hoje uma marca por deploy (`src/lib/branding.ts`)                                                                                                                      |
| Notificações push                                    | Prioridade alta dentro de expansão                                                                                                                                     |
| Modo offline (cache local)                           | Média                                                                                                                                                                  |
| Integração com calendário corporativo                | Média                                                                                                                                                                  |
| App nativo                                           | Baixa                                                                                                                                                                  |

## Marcos

| Marco                                      | Alvo original | Estado                           |
| ------------------------------------------ | ------------- | -------------------------------- |
| MVP funcional                              | jul/2026      | ✅                               |
| Pronto para piloto (isolamento B2B + LGPD) | ago/2026      | ✅ no código; deploy a confirmar |
| Beta com primeiros clientes                | set/2026      | ⏳ redefinir data                |
| 100 usuários ativos                        | out/2026      | ⏳ redefinir data                |
| 10 empresas clientes                       | dez/2026      | ⏳ redefinir data                |

---

## Concluído

### 2026-10

- Pergunta diária de fatores de trabalho no check-in + seção no painel RH, com guias "Como agir" (`019`–`021`)
- Resumo mensal do RH por e-mail no dia 1 (`022`, `monthly-report.yml`)
- Landing refeita respondendo às dúvidas do RH, com tamanho da empresa no lead (`023`)
- Relatórios PDF do RH com cabeçalho, rodapé e marca d'água
- Remoção do mapa espacial e de three.js
- Correção da CVE-2026-102989 (`@tanstack/react-start`)

### 2026-08 a 2026-09

- Leads da landing persistidos no banco (`018`)
- Tour de produto companion + RH (`017`)
- Quatro companions (Amora, Chico, Pipoca, Zeca) com voz, quick replies e fallback; Chico e Amora com poses
- Convites por e-mail (Resend) e cancelamento de convite
- Sessão httpOnly, headers de segurança, rate limit, FORCE RLS (`011`)
- Memória curada do companion (`010`)
- Painel RH operacional: equipes editáveis, ficha do colaborador, pizzas de humor, export CSV/PDF (`013`–`016`)
- Prioridades de produção (isolamento B2B, auth, crise, LGPD, k-anonimato) — ver [`historico/2026-08-PRIORIDADES-PRODUCAO.md`](./historico/2026-08-PRIORIDADES-PRODUCAO.md)

### Até 2026-08

- Fases 0–15: fundação, white label, modos companion/manager, chat IA, check-in, bem-estar, timeline, dashboard emocional, insights, preventiva, plano de cuidado, gamificação, painel RH, portal admin — ver [`historico/2026-08-FASES-0-16.md`](./historico/2026-08-FASES-0-16.md)
