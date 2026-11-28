# Assistente de Planejamento IA — GoalFlow

Assistente de planejamento pessoal e profissional desenvolvido com **Notion** e **Inteligência Artificial (Notion AI / ChatGPT)** como projeto prático da trilha de IA da **DIO**.

O **GoalFlow** transforma qualquer objetivo de estudo, carreira ou negócio em um plano estruturado com etapas claras, encaixe realista na rotina semanal, antecipação de obstáculos com Planos B e rituais de revisão periódica — tudo guiado por **Habilidades (Skills) reutilizáveis** que eliminam a necessidade de reescrever prompts a cada conversa.

---

## 1. O Problema que o Assistente Resolve e seu Diferencial

Muitos planejamentos falham por três motivos recorrentes:
1. **Objetivos vagos** que não definem prazo nem critério claro de conclusão.
2. **Cronogramas irreais** que ignoram o cansaço do dia a dia e colapsam no primeiro imprevisto.
3. **Retrabalho com IA**, onde o usuário precisa explicar o contexto e o formato desejado do zero em cada nova interação.

**Diferencial do GoalFlow:**
- **Arquitetura Relacional Enxuta:** Quatro bases de dados conectadas no Notion (`Objetivos`, `Plano de Ação`, `Rotina Semanal` e `Obstáculos & Planos B`) mantêm visão macro e execução diária sincronizadas.
- **Resiliência Anti-Desistência:** Cada risco previsto possui um gatilho claro e um **Plano B de 15 minutos** para preservar a constância mesmo em dias difíceis.
- **Habilidades Padronizadas (`@Skills`):** Cinco instruções modulares ensinam a IA a operar cada etapa do método diretamente sobre os dados do Planner.

---

## 2. Recursos Utilizados e Por Que Foram Escolhidos

| Ferramenta / Recurso | Papel no Projeto | Justificativa da Escolha |
| :--- | :--- | :--- |
| **Notion (Bases de Dados Relacionais)** | Estrutura central do Planner | Permite conectar objetivos, tarefas e planos de contingência com propriedades tipadas (`Data`, `Seleção`, `Caixa de seleção`, `Número` e `Relação bidirecional`) no plano gratuito. |
| **Notion AI** | Execução contextual das Habilidades | Lê diretamente o conteúdo e as bases da página ativa, aplicando revisões semanais e atualizando prioridades sem precisar copiar e colar grandes blocos de texto. |
| **ChatGPT (Portabilidade)** | Alternativa externa para geração e refinamento | Compatível com as mesmas instruções das 5 habilidades, garantindo que o método funcione em qualquer interface de IA. |
| **GitHub (`README.md`)** | Documentação e portfólio público | Versionamento claro da arquitetura, das instruções de prompt e das evidências visuais de execução. |

---

## 3. Estrutura do Planner no Notion

O Planner foi organizado na página principal **`Assistente de Planejamento IA - GoalFlow`** com quatro bases de dados integradas:

### 1. `1. Objetivos`
Centraliza as metas macro e seus critérios de conclusão.
- **Propriedades:** `Objetivo` (Título), `Área` (Seleção), `Prazo` (Data), `Status` (Seleção) e relações bidirecionais com `2. Plano de Ação` e `4. Obstáculos & Planos B`.

### 2. `2. Plano de Ação`
Quebra cada objetivo em entregáveis práticos ordenados no tempo.
- **Propriedades:** `Etapa / Tarefa` (Título), `Semana` (Seleção), `Objetivo Ligado` (Relação com `1. Objetivos`) e `Concluído` (Caixa de seleção).

### 3. `3. Rotina Semanal`
Mapeia a disponibilidade real de tempo para evitar sobrecarga.
- **Propriedades:** `Bloco / Dia` (Título), `Horário` (Texto), `Foco de Estudo` (Texto) e `Horas` (Número).

### 4. `4. Obstáculos & Planos B`
Antecipa gargalos e define respostas imediatas para manter o hábito ativo.
- **Propriedades:** `Obstáculo Previsto` (Título), `Gatilho (Sinal de Alerta)` (Texto), `Plano B (Alternativa)` (Texto) e `Objetivo Ligado` (Relação com `1. Objetivos`).

---

## 4. Biblioteca de Habilidades (`Skills`) e Instruções Aplicadas

As cinco habilidades abaixo estão documentadas na subpágina **`Biblioteca de Habilidades (Skills) - GoalFlow`** e podem ser acionadas para qualquer objetivo:

### 1. Clarificador de Objetivos (`@ClarificarObjetivo`)
- **Função:** Transforma ideias genéricas em metas mensuráveis (SMART) com prazo e horas semanais definidas.
- **Instrução:**
  > Atue como especialista em planejamento estratégico. Quando receber um objetivo bruto, faça até 4 perguntas objetivas para identificar prazo final, horas semanais disponíveis, nível atual e critério concreto de sucesso. Em seguida, devolva o objetivo reescrito de forma clara, mensurável (SMART) e pronto para ser registado na base "1. Objetivos" do Notion.

### 2. Arquiteto de Plano de Ação (`@GerarPlanoAcao`)
- **Função:** Decompõe o objetivo clarificado em etapas sequenciais e entregáveis concretos.
- **Instrução:**
  > Com base no objetivo clarificado, divida a execução em etapas práticas, sequenciais e ordenadas por dependência. Para cada tarefa, informe: Etapa/Tarefa, Semana sugerida, Horas estimadas e Entregável concreto. Formate a saída em tabela compatível com a base "2. Plano de Ação" do Notion.

### 3. Adaptador de Rotina (`@AdaptarRotina`)
- **Função:** Distribui as tarefas nos blocos reais da semana respeitando margem de segurança.
- **Instrução:**
  > Cruze as tarefas da base "2. Plano de Ação" com a disponibilidade real informada na base "3. Rotina Semanal". Distribua os blocos respeitando uma margem de segurança de 20% para imprevistos e devolva um cronograma semanal realista com foco definido por dia.

### 4. Radar de Obstáculos e Plano B (`@AnteciparObstaculos`)
- **Função:** Identifica os principais riscos de interrupção e cria ações mínimas de 15 minutos.
- **Instrução:**
  > Analise o objetivo e a rotina do utilizador e liste os 5 principais obstáculos que podem interromper o plano. Para cada obstáculo, defina: Obstáculo Previsto, Gatilho (Sinal de Alerta) e Plano B (uma ação mínima de 15 minutos para não quebrar a constância), pronto para a base "4. Obstáculos & Planos B".

### 5. Revisor Semanal de Progresso (`@RevisarProgresso`)
- **Função:** Calcula a taxa de execução semanal, destaca vitórias, diagnostica gargalos e reprioriza o próximo ciclo.
- **Instrução:**
  > Receba o resumo das tarefas concluídas e pendentes da semana. Calcule a taxa de execução (%), destaque 2 vitórias concretas, identifique o principal gargalo da semana e reorganize apenas as tarefas essenciais para o ciclo seguinte na base "2. Plano de Ação".

---

## 5. Demonstração Prática (Estudo de Caso Fictício)

Para validar o assistente sem expor dados pessoais, foi utilizado um estudo de caso fictício:
- **Persona:** Lucas Andrade (analista administrativo em transição de carreira para Desenvolvimento Back-End Júnior).
- **Objetivo:** *Concluir formação em Python, Git e SQL e publicar 3 projetos no GitHub* em 6 meses, estudando 1h30 nos dias úteis e 3h aos sábados.

### Teste da Habilidade `@RevisarProgresso` na Notion AI
Ao final da primeira semana, com 1 de 3 etapas concluídas e o acionamento do Plano B em um dia de cansaço extremo, a habilidade `@RevisarProgresso` diagnosticou:
- **Taxa de execução:** `33,3%` (1 de 3 tarefas concluídas).
- **Vitórias destacadas:** Conclusão da revisão de fundamentos em Python e manutenção da constância via Plano B (15 minutos de revisão conceitual).
- **Gargalo identificado:** Cansaço após o expediente nos dias úteis.
- **Ação automática no Planner:** Priorização do repositório GitHub e abertura de Pull Request como foco essencial do próximo ciclo na base `2. Plano de Ação`.

---

## 6. Evidências Visuais (Prints)

### Base de Dados: Plano de Ação Relacionado
![Base Plano de Ação](2.%20Plano%20de%20Ação.png)

### Base de Dados: Obstáculos & Planos B
![Base Obstáculos e Planos B](4.%20Obstáculos%20e%20Planos%20B.png)

### Biblioteca de Habilidades Reutilizáveis (`Skills`)
![Biblioteca de Habilidades](Biblioteca%20de%20Habilidades%20(Skills)%20-%20GoalFlow.png)

### Execução da Habilidade `@RevisarProgresso` via Notion AI
![Demonstração Notion AI](@RevisarProgresso.png)
