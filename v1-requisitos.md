## Visão do produto
Aplicativo web/mobile estilo **Kanban** para empresas gerenciarem tarefas e desempenho **multiusuário**, com **gamificação por pontos**, **ranking mensal** e **painel gerencial** para apoiar decisões de **reconhecimento** e **dimensionamento de equipe** (entender necessidade de contratar mais pessoas com base em demanda vs capacidade).

## Objetivos
- Organizar e distribuir tarefas (individuais e públicas).
- Medir performance real por entregas (quantidade, pontos, prazos).
- Motivar colaboradores com reconhecimento (pontos, ranking, destaque mensal).
- Dar ao gestor indicadores para decidir entre **redistribuir**, **premiar**, **treinar** ou **contratar**.

## Perfis de usuário
### Requisitos
- **Gestor (Gerencial):** visão completa do time, tarefas e indicadores, cadastrar colaborar, criar grupo adicionando colaborador, premiar tarefas e aprovar tarefas que forem marcadas como completas.
- **Colaborador:** visão individual de tarefas, perfil e métricas pessoais, com ações de execução, pode somente ver tarefas de acordo com seu grupo/perfil, 

### Regra tarefas / grupo
- **Exemplo: Criação de grupos: grupo ajundante, grupo engenheiros, grupo limpeza, grupo de eletricistas, esses grupos iniciais o app vem com 2 grupos para ter acesso a criação de mais grupos precisa ter licença de uso.

---

## Módulo 1 — Gestão de tarefas (Kanban)
### Requisitos
- Criar tarefas e organizar em fluxo Kanban (ex: **Em aberto / Em andamento / Concluída / Vencida**).
- Atribuição de tarefa:
  - Para **um funcionário específico** (tarefa individual), ou
  - Para **lista pública** (visível para todos; qualquer colaborador pode “pegar”).
- Ações do colaborador:
  - Visualizar tarefas atribuídas.
  - **Sinalizar andamento** e **concluir tarefa**.
  - Ganhar **pontos** ao concluir.
  - Assumir tarefas públicas (“pegar tarefa”).
- Regras de prazo:
  - Tarefas não concluídas após a data de vencimento entram como **Vencidas**.
- Status suportados:
  - **Em aberto**, **Em andamento**, **Concluída**, **Vencida**.

---

## Módulo 2 — Cadastro de tarefa
### Requisitos
Campos obrigatórios da tarefa:
- **Título**
- **Detalhes**
- **Pontos da tarefa**
- **Data de cadastro**
- **Data de vencimento**
- **Nível de prioridade**
  - **1 = Urgente**
  - **2 = Moderada**
  - **3 = Aguardando momento**
- **Responsável**
  - Funcionário específico **ou** “Lista pública”
- **Status** (conforme módulo Kanban)

---

## Módulo 3 — Dashboard gerencial (Indicadores)
### Requisitos
Indicadores numéricos:
- **Total de tarefas cadastradas**
- **Total de grupos**
- **Total de tarefas concluídas**
- **Total de tarefas vencidas**
- **Total de urgentes em aberto**
- **Total de moderadas em aberto**

Visões e filtros:
- Lista de tarefas (todas / em aberto / concluídas / vencidas / públicas).
- Filtros por prioridade e período quando aplicável.

---

## Módulo 4 — Gráfico de tarefas por mês
### Requisitos
- Componente gráfico (barras ou linhas) mostrando **resumo mensal**.
- Métrica base: **quantidade de tarefas por mês** (ex.: criadas no mês; pode evoluir para concluídas no mês).
- Filtros:
  - **Período** (ex.: últimos 6/12 meses)
  - **Nível de prioridade** (1/2/3 ou todas)

---

## Módulo 5 — Ranking e reconhecimento
### Requisitos
- Ranking de colaboradores por:
  - **Quantidade de tarefas concluídas**
  - **Pontuação total**
- Ranking **mês a mês** (principal) e possibilidade de evoluir para ranking geral.
- Base de pontuação:
  - Pontos somam ao concluir tarefas (idealmente com recorte por mês para ranking mensal).

---

## Módulo 6 — Área do colaborador (Meu painel)
### Requisitos
- Ver todas as tarefas destinadas a ele (Kanban pessoal).
- Ver métricas pessoais:
  - **Total de pontos (acumulado)**
  - **Tarefas pendentes**
  - **Tarefas concluídas por semana**
- Interações:
  - Marcar status (em aberto / em andamento / concluída).
  - Assumir tarefas públicas.
  - Confirmar conclusão de tarefa.

---

## Módulo 7 — Perfil do colaborador
### Requisitos
Campos editáveis pelo colaborador:
- **Foto**
- **Nome**
- **Cargo**
- **Telefone**
- **E-mail**
- **Data de admissão**
- **Data de nascimento**

---

## Regras de gamificação
### Requisitos
- Tarefa concluída = soma de pontos ao colaborador.
- Ranking considera pontuação e quantidade de tarefas concluídas.
- Tarefas públicas podem ser assumidas por qualquer colaborador e também valem pontos.

---

## Insights para dimensionamento de equipe (capacidade vs demanda)
### Requisitos
- Gestor deve conseguir identificar sinais de sobrecarga via:
  - Crescimento de tarefas em aberto/vencidas
  - Acúmulo por prioridade (urgente/moderada)
  - Volume mensal vs entregas
- Produto deve apoiar decisão de:
  - Redistribuição de tarefas
  - Reconhecimento/premiação
  - Necessidade de contratar mais colaboradores (quando demanda excede capacidade de entrega)

---

## Escopo atual do protótipo
### Requisitos
- Versão inicial com 2 experiências principais:
  - **Gerencial:** KPIs + gráfico + ranking + lista de tarefas
  - **Colaborador:** perfil + métricas + tarefas mobiel + tarefas públicas de acordo com sua visibilidade de grupo + criar tarefa
