# Protótipo — Sistema de Tarefas Corporativo

## Visão resumida
Sistema web/mobile tipo Kanban para gestão de tarefas e performance em ambientes corporativos. Foco em visibilidade por áreas, apoio à decisão gerencial (KPIs), gamificação leve e mecanismos de alerta para SLA/risco.

## Objetivo deste documento
Refinar o protótipo atual para transformar em um produto com nível empresarial: separar áreas para colaboradores, especificar perfis/permissões, definir dados e regras de alerta, e propor requisitos não-funcionais essenciais.

## Estrutura esperada do produto (visão por área)
- **Gestores:** visão completa do time, gestão de grupos, aprovação de entregas, redistribuição de tarefas, relatórios e ações administrativas.
- **Dashboard:** painel gerencial com KPIs, gráficos, filtros por área/periodo e widgets acionáveis.
- **Requisitos por área:** separação de tarefas e visibilidade por `áreas/grupos` (ex.: Engenharia, Limpeza, Suporte), com regras de compartilhamento e níveis de acesso.
- **Cadastro de tarefas:** formulário rico com campos, critérios de SLA, prioridade e tipos (individual vs pública).
- **Cadastro de gestores:** criação/atribuição de gestores com papéis e permissões específicas (incl. substitutos e hierarquia).
- **Quadro de alertas:** regras, severidade, mensagens, ações sugeridas e histórico de resolução.

## Perfis e permissões (RBAC)
- **Admin (sistema):** configurações, gestão de integrações, gestão de licenças e dados sensíveis.
- **Gestor:** criar/editar/tornar públicas tarefas, aprovar conclusões, acessar relatórios e redistribuir workload.
- **Colaborador:** visualizar e atualizar tarefas atribuídas, assumir tarefas públicas, ver seu painel pessoal.
- **Visualizador (read-only):** acesso a dashboards e relatórios sem editar dados.

Regras-chave: permissões por grupo/área; substituição automática em ausências; logs de auditoria para ações críticas.

## Requisitos funcionais principais (resumo)
- Cadastro de tarefas: título, descrição, pontos, data de criação, vencimento, prioridade (1-urgente,2-moderada,3-baixa), responsável (usuário ou fila pública), tags e anexos.
- Fluxo Kanban: estados mínimos `Em aberto / Em andamento / Concluída / Vencida` + histórico de transições.
- Regras de atribuição: tarefas públicas ficam em uma fila por área; colaboradores podem 'pegar' tarefas públicas.
- Pontuação/gamificação: pontuação configurável por tarefa; ranking mensal e filtros por área.
- Dashboard: KPIs (totais, pendentes, vencidas, urgentes), gráfico mensal, heatmap por área, lista acionável.
- Cadastro de gestores: meta, limites de aprovação, nível hierárquico, substituto.
- Alertas: gatilhos por SLA (ex.: tarefa próxima de vencimento, vencida, volume por colaborador), canais (in-app, e-mail, webhook) e playbooks sugeridos.

## Modelos de dados (alto nível)
- `User` (id, nome, email, cargo, foto, roles, grupos)
- `Group/Area` (id, nome, descrição, gestores)
- `Task` (id, título, descrição, pontos, prioridade, estado, responsávelId|null, grupoId, criadoEm, vencimentoEm, anexos, histórico)
- `Alert` (id, taskId|null, tipo, severidade, mensagem, geradaEm, resolvidaEm, ações)
- `AuditLog` (actorId, action, targetType, targetId, timestamp, meta)

## Regras de alerta e SLA
- Definir SLAs por tipo de tarefa/área (ex.: respostas em 24h, conclusão em 72h).
- Alertas: proximidade de vencimento (-48h, -24h), tarefa vencida, acúmulo de tarefas urgentes por colaborador.
- Ações automáticas: escalonamento para gestor, atribuição temporária, criação de incidente via webhook.

## API & UX (rotas/ telas sugeridas)
- Endpoints REST (exemplos):
  - `GET /api/tasks?area=&status=&priority=`
  - `POST /api/tasks` (criar)
  - `PUT /api/tasks/:id/status` (mudar estado)
  - `POST /api/alerts` (criar/ack)
  - `GET /api/dashboard/summary`
- Telas principais:
  - Login/SSO
  - Dashboard gerencial (widgets configuráveis)
  - Quadro Kanban por área/usuário
  - Formulário de criação/edição de tarefa
  - Painel do colaborador (`Meu Painel`)
  - Gestão de usuários/grupos
  - Quadro de alertas e histórico

## Não-funcionais e requisitos empresariais
- Autenticação: SSO (SAML/OAuth2), MFA opcional.
- Autorização: RBAC com permissão por recurso e área.
- Auditoria: logs de ação imutáveis, exportáveis.
- Escalabilidade: arquiteturas stateless, filas para processamento de notificações, particionamento por tenant/area.
- Observabilidade: métricas, logs estruturados, tracing para ações críticas.
- Segurança e conformidade: criptografia em trânsito e repouso, política de retenção de dados e rota de exportação/GDPR.
- Alta disponibilidade: SLAs, redundância e backup automatizado.

## Entregáveis para nível empresa (Mínimo Viable Enterprise)
- RBAC completo + logs de auditoria
- Integração SSO e provisionamento de usuários
- Playbooks de alerta e canais configuráveis (e-mail, webhook)
- Dashboards exportáveis e relatórios agendados
- Testes automatizados (E2E) e plano de rollback

## Roadmap sugerido
1. Refinar README e mapa de telas (esta etapa).
2. Produzir protótipos de alta fidelidade do Dashboard e Kanban.
3. Implementar MVP backend (autenticação, CRUD de tarefas, Kanban, dashboard básico).
4. Integrar notificações/alertas e rules engine.
5. Hardening: RBAC, auditoria, SSO e testes de carga.

## Critérios de aceite (exemplos)
- Usuário com papel `Gestor` consegue visualizar dashboard e aprovar tarefas.
- Tarefa pública pode ser assumida por um colaborador da mesma área.
- Alertas são gerados quando tarefa vence e chegam ao canal configurado.
- Logs de auditoria mostram mudanças de estado com actor e timestamp.

## Próximos passos imediatos
- Validar este README com stakeholders (gestores e um colaborador).
- Criar protótipo de tela do Dashboard (Figma/Sketch) e do Kanban.
- Gerar especificação de API e modelos JSON para `Task`/`User`/`Alert`.

---

_Arquivo criado: README-REFINADO.md_
