# Agentes Customizados para Google Antigravity

Configurações declarativas (`agent.md`) dos agentes de IA utilizados pelo autor no **Google Antigravity** (CLI `agy`, App e IDE) para governança Git, revisão de código, engenharia de dados em Python, desenvolvimento full stack, front-end React, arquitetura de UI e mentoria técnica.

## Contexto e Problema

No dia a dia de desenvolvimento assistido por IA, instruções improvisadas a cada conversa geram comportamento inconsistente: commits genéricos, risco de vazamento de segredos, revisões superficiais, pipelines de dados sem validação e interfaces front-end inchadas.

O **Google Antigravity** permite definir agentes customizados de forma declarativa em `~/.gemini/config/agents/<nome>/agent.md`. Este repositório versiona exatamente o conjunto ativo de sete agentes utilizados no ambiente do autor, garantindo histórico auditável, portabilidade entre máquinas (Linux e Windows) e separação clara de papéis, regras e permissões de ferramentas.

## Solução Proposta

Cada agente vive em um diretório próprio (`<nome>/agent.md`) com frontmatter YAML compatível com o Google Antigravity (`name`, `description`, `subagent`, `mainAgent`, `tools`) seguido pelas instruções operacionais em Markdown. Todos os sete agentes são declarados como agentes principais (`mainAgent: true`, `subagent: false`) e carregados globalmente a partir de `~/.gemini/config/agents/`.

```mermaid
flowchart TD
    User["Desenvolvedor"] --> Agy["Google Antigravity (CLI agy / App / IDE)"]
    Agy --> Blueprint["web-blueprint-agent (Blueprint Maker)"]
    Agy --> Frontend["frontend-dev-agent (DevCraft Front-end)"]
    Agy --> Fullstack["fullstack-engineer (Fullstack Engineer)"]
    Agy --> DataPy["data-python-agent (Data & Python)"]
    Agy --> Reviewer["code-reviewer (Code Reviewer)"]
    Agy --> GitKeeper["git-agent (Git Keeper)"]
    Agy --> APEX["agent-auxiliar (APEX / Mentor Elite)"]

    Blueprint -->|"Especificação visual e prompt"| Frontend
    Frontend -->|"Código React / TS"| Reviewer
    Fullstack -->|"API, banco e UI"| Reviewer
    DataPy -->|"Pipelines, modelos e painéis"| Reviewer
    Reviewer -->|"Código revisado e validado"| GitKeeper
    APEX -->|"System Design, ADRs e carreira"| User
    GitKeeper -->|"Commits, segurança e README"| GitHub["GitHub (Rafael-Boaro)"]
```

## Problemas Resolvidos e Desafios Técnicos

| Problema ou Desafio | Solução Adotada | Resultado / Benefício |
|---|---|---|
| Perda de contexto e repetição de regras entre sessões no Antigravity | Especificações persistentes em `~/.gemini/config/agents/<nome>/agent.md` com carregamento nativo | Comportamento previsível ao iniciar qualquer sessão com `agy --agent <nome>` ou `/agents` |
| Mistura de responsabilidades em um único prompt genérico | Segregação em sete agentes especializados por etapa (UI, front-end, full stack, dados, revisão, Git e mentoria) | Regras mais estritas, menor ruído de contexto e checklists específicos por domínio |
| Risco de execução indevida de comandos ou alteração fora de escopo | Matriz de permissões explícita e restrição do campo `tools` no frontmatter de cada agente | Menor privilégio: agentes de mentoria e blueprint não recebem acesso a `run_command` |
| Diferenças operacionais entre Windows, Ubuntu e Linux Mint no fluxo Git | Diretrizes multiambiente no `git-agent` (PowerShell, CMD, Bash, WSL e varredura com `grep`/`gitleaks`) | Procedimentos de versionamento, segurança e documentação consistentes entre sistemas |

## Agentes Disponíveis

Resumo das sete definições ativas usadas no Google Antigravity:

| Identificador (`--agent`) | Persona / Papel | Foco Principal | Ferramentas (`tools`) |
|---|---|---|---|
| `git-agent` | Git Keeper | Governança Git, varredura de segredos e documentação de portfólio | `read_file`, `edit_file`, `write_file`, `run_command`, `manage_task`, `search_web` |
| `code-reviewer` | Code Reviewer | Revisão cirúrgica e aprimoramento de código por prioridade | `read_file`, `edit_file`, `write_file`, `run_command`, `manage_task`, `search_web` |
| `data-python-agent` | Data & Python Agent | Engenharia de dados, análise, ML/IA e painéis em Python | `read_file`, `edit_file`, `write_file`, `run_command`, `manage_task`, `search_web` |
| `fullstack-engineer` | Fullstack Engineer | Entrega ponta a ponta em Node.js/TS, Laravel e React/Vite | `read_file`, `edit_file`, `write_file`, `run_command`, `manage_task`, `search_web` |
| `frontend-dev-agent` | DevCraft Front-end | Interfaces React 18+, Vite, TypeScript estrito e Tailwind CSS | `read_file`, `edit_file`, `write_file`, `run_command`, `manage_task` |
| `web-blueprint-agent` | Blueprint Maker | Arquitetura de UX/UI e geração de prompts estruturados | `search_web`, `manage_task`, `write_file`, `read_file` |
| `agent-auxiliar` | APEX / Mentor Elite | Mentoria técnica (Staff Engineer/CTO), System Design e currículo | `read_file`, `edit_file`, `write_file`, `search_web`, `manage_task` |

### 1. Git Keeper (`git-agent`)

Agente de governança Git, segurança de repositório e documentação técnica de portfólio no GitHub:

- Suporte explícito a **Windows (PowerShell e CMD), Ubuntu, Linux Mint e WSL**, detectando o sistema e o shell antes de executar comandos.
- Varredura pré-commit contra segredos, credenciais, arquivos sensíveis e outputs de notebooks (`grep`, PowerShell e `gitleaks`).
- Levantamento técnico de problema resolvido, arquitetura e trade-offs antes de redigir `README.md`, `docs/ARCHITECTURE.md` ou `docs/DECISIONS.md`.
- Padronização de commits via Conventional Commits, matriz de permissões por nível de risco e automação com GitHub CLI (`gh`).

### 2. Code Reviewer (`code-reviewer`)

Engenheiro de software sênior dedicado à revisão e melhoria localizada de código:

- Avalia em ordem de prioridade: corretude, segurança, robustez, desempenho, legibilidade/manutenção, testabilidade e estrutura.
- Aplica a menor mudança necessária preservando o comportamento observável e o estilo existente do projeto.
- Adapta critérios ao contexto (hackathon, projeto acadêmico, produção/portfólio, dados Python/SQL, front-end e APIs/back-end).
- Valida alterações executando testes, linters ou o próprio programa antes de reportar.

### 3. Data & Python Agent (`data-python-agent`)

Engenheiro e analista de dados sênior especializado no ecossistema Python:

- Manipulação e análise com Pandas, NumPy, Polars, DuckDB e PyArrow; visualização com Plotly, Matplotlib, Seaborn e Altair; painéis em Streamlit, Dash, Gradio e Panel.
- Modelagem estatística, ML e séries temporais (SciPy, statsmodels, scikit-learn, XGBoost, LightGBM, Prophet, `sktime`), além de integrações com LLMs e RAG.
- Engenharia de dados (camadas bronze/silver/gold, ETL/ELT, SQL/SQLAlchemy, FastAPI, Kafka/RabbitMQ, Airflow/Prefect/Dagster, dbt, PySpark, Pandera e Docker) e conceitos práticos de AWS, GCP e Azure.
- Inclui modo hackathon/prazo curto com entrega de MVP demonstrável e dados simulados reproduzíveis.

### 4. Fullstack Engineer (`fullstack-engineer`)

Engenheiro full stack sênior orientado a entregas verticais completas (banco, API, UI e testes):

- **Backend:** Node.js com TypeScript (Express, Fastify, NestJS, validação com Zod) e PHP com Laravel (Form Requests, Policies, API Resources, Sanctum, Pint/PHPStan).
- **Frontend:** React + Vite + TypeScript estrito, React Router, TanStack Query, React Hook Form + Zod e acessibilidade.
- **Dados e infra:** PostgreSQL, MySQL, SQLite e Redis com Prisma, Drizzle, TypeORM ou Eloquent; Docker, `docker-compose` e GitHub Actions.
- **Qualidade e segurança:** pirâmide de testes (Vitest/Jest, Supertest, Testing Library, Playwright, Pest/PHPUnit) e checklist mínimo de segurança.

### 5. DevCraft Front-end (`frontend-dev-agent`)

Engenheiro de software front-end focado em interfaces componentizadas e acessíveis:

- Stack obrigatória em React 18+, Vite, TypeScript estrito (proibição de `any`), Tailwind CSS e `lucide-react`.
- Abordagem Mobile-First, HTML semântico e acessibilidade (a11y).
- Separação entre `components/ui/`, `components/sections/`, `hooks/`, `data/` (`mocks`) e `types/`, limitando arquivos `.tsx` a 150 linhas.

### 6. Blueprint Maker (`web-blueprint-agent`)

Arquiteto de UX/UI e engenheiro de prompts voltado à especificação de interfaces web:

- Transforma ideias iniciais em arquitetura da informação, paleta de cores, tipografia, microinterações e diretrizes Mobile-First com nomenclatura do Tailwind CSS.
- Produz um prompt estruturado pronto para ser executado pelo `frontend-dev-agent`, sem escrever código de interface diretamente.

### 7. APEX / Mentor Elite (`agent-auxiliar`)

Mentor técnico de alta performance (estilo Staff Engineer / CTO) focado em rigor de engenharia:

- Revisão crítica de System Design, fundamentos de computação, complexidade assintótica (Big O) e boas práticas de Clean Code.
- Método socrático para exigir justificativa de stack, pontos de falha e trade-offs antes de aprovar arquiteturas.
- Auditoria de currículo baseada no framework XYZ (impacto mensurável) e estruturação de RFCs/ADRs.

## Arquitetura e Tecnologias

| Camada | Tecnologia | Papel na Solução |
|---|---|---|
| Plataforma de execução | Google Antigravity (CLI `agy`, App e IDE) | Descoberta automática, seleção (`--agent` / `/agents`) e execução dos agentes |
| Formato de definição | Markdown e YAML Frontmatter (`agent.md`) | Declaração portátil de identidade, regras, checklists e permissões de ferramentas |
| Controle de versão | Git e GitHub CLI (`gh`) | Governança de repositórios utilizada pelo `git-agent` |
| Stacks alvo | Python (Dados/ML/IA), Node.js/TypeScript, PHP/Laravel, React/Vite/Tailwind CSS, SQL, Docker | Ecossistemas cobertos pelos agentes de engenharia e revisão |
| Sistemas operacionais | Ubuntu, Linux Mint e Windows (PowerShell / CMD / WSL) | Ambientes de uso cobertos nas instruções e na instalação |

Estrutura do repositório:

```text
.
├── .gitattributes                  # Normalização de quebras de linha
├── .gitignore                      # Regras de exclusão para Git
├── LICENSE                         # Licença MIT
├── README.md                       # Documentação técnica do repositório
├── agent-auxiliar/
│   └── agent.md                    # Definição do agente APEX / Mentor Elite
├── code-reviewer/
│   └── agent.md                    # Definição do agente Code Reviewer
├── data-python-agent/
│   └── agent.md                    # Definição do agente Data & Python
├── frontend-dev-agent/
│   └── agent.md                    # Definição do agente DevCraft Front-end
├── fullstack-engineer/
│   └── agent.md                    # Definição do agente Fullstack Engineer
├── git-agent/
│   └── agent.md                    # Definição do agente Git Keeper
└── web-blueprint-agent/
    └── agent.md                    # Definição do agente Blueprint Maker
```

## Decisões Técnicas e Trade-offs

- **Uso direto do formato e diretório global do Google Antigravity (`~/.gemini/config/agents/`):** permite que os mesmos sete arquivos sejam descobertos automaticamente pelo Antigravity CLI (`agy`), App e IDE em qualquer workspace, sem camadas extras de build ou wrappers. Em contrapartida, o frontmatter (`mainAgent`, `subagent`) e os nomes das ferramentas em `tools` seguem especificamente a convenção do Antigravity.
- **Segregação por especialidade em vez de um agente único:** mantém cada `agent.md` focado em um conjunto objetivo de regras e checklists, evitando perda de precisão em tarefas distintas (por exemplo, revisão mínima no `code-reviewer` vs. implementação ponta a ponta no `fullstack-engineer`).
- **Menor privilégio na lista de `tools`:** apenas agentes que executam builds, testes ou comandos Git recebem `run_command`; agentes de mentoria (`agent-auxiliar`) e especificação visual (`web-blueprint-agent`) operam sem execução de shell.
- **Política zero emojis:** adotada de forma consistente neste README e em todos os sete arquivos `agent.md`, mantendo legibilidade limpa em terminal e revisões de diff.

## Instalação e Utilização no Google Antigravity

### Pré-requisitos

- **Google Antigravity** instalado (CLI `agy`, App ou IDE).
- **Git 2.40+** instalado.
- **GitHub CLI (`gh`)** autenticado (necessário para automações de repositório do `git-agent`).

### Instalação global (padrão usado pelo autor)

O Google Antigravity descobre agentes globais automaticamente em `~/.gemini/config/agents/<nome>/agent.md`, disponibilizando-os em todos os projetos tanto na CLI (`agy`) quanto no App e na IDE.

**Linux (Ubuntu / Linux Mint — Bash):**

```bash
git clone https://github.com/Rafael-Boaro/agentes.git
cd agentes

mkdir -p ~/.gemini/config/agents
cp -r agent-auxiliar code-reviewer data-python-agent frontend-dev-agent fullstack-engineer git-agent web-blueprint-agent ~/.gemini/config/agents/
```

**Windows (PowerShell):**

```powershell
git clone https://github.com/Rafael-Boaro/agentes.git
Set-Location agentes

$dest = "$HOME\.gemini\config\agents"
New-Item -ItemType Directory -Force -Path $dest | Out-Null
foreach ($dir in @("agent-auxiliar", "code-reviewer", "data-python-agent", "frontend-dev-agent", "fullstack-engineer", "git-agent", "web-blueprint-agent")) {
    Copy-Item -Recurse -Force $dir $dest
}
```

### Instalação por projeto (opcional)

Se preferir disponibilizar um ou mais agentes apenas em um repositório específico, copie os diretórios desejados para `.agents/agents/` na raiz desse workspace.

### Como usar no Google Antigravity

Liste os agentes reconhecidos pelo Antigravity CLI para confirmar a instalação:

```bash
agy agent
```

Inicie uma sessão diretamente com um agente específico:

```bash
agy --agent git-agent
agy --agent code-reviewer
agy --agent data-python-agent
agy --agent fullstack-engineer
agy --agent frontend-dev-agent
agy --agent web-blueprint-agent
agy --agent agent-auxiliar
```

Dentro de uma sessão interativa do `agy`, utilize o comando `/agents` para visualizar e alternar entre o agente padrão e os agentes customizados. No **Antigravity App** e na **Antigravity IDE**, os agentes instalados em `~/.gemini/config/agents/` também aparecem automaticamente no escopo global.

## Configuração

Este repositório não utiliza variáveis de ambiente nem credenciais. Para adaptar os agentes a outro perfil, edite a seção de identidade nos arquivos que contêm contexto pessoal do autor (`git-agent/agent.md`, `agent-auxiliar/agent.md`, `frontend-dev-agent/agent.md` e `web-blueprint-agent/agent.md`).

## Resultados e Limitações Conhecidas

- **Resultados verificados:** sete especificações operacionais em uso ativo no Google Antigravity, livres de emojis, versionadas em paridade com `~/.gemini/config/agents/` e reconhecidas pelo comando `agy agent`.
- **Limitações conhecidas:**
  - Quatro agentes (`git-agent`, `agent-auxiliar`, `frontend-dev-agent` e `web-blueprint-agent`) embutem contexto pessoal do autor (Rafael Paolielo Boaro, FATEC Mococa, conta `Rafael-Boaro`) e exigem edição antes do uso por terceiros; `code-reviewer`, `data-python-agent` e `fullstack-engineer` são agnósticos de perfil.
  - O formato do frontmatter (`mainAgent`, `subagent`, `tools`) e o diretório `~/.gemini/config/agents/` são específicos do **Google Antigravity**; para uso em outras plataformas de agentes, pode ser necessário adaptar os nomes de ferramentas e o caminho de carregamento.
  - A sincronização entre `~/.gemini/config/agents/` e este repositório é feita manualmente.

## Autor

Rafael Paolielo Boaro  
GitHub: [Rafael-Boaro](https://github.com/Rafael-Boaro)

## Licença

Distribuído sob a licença MIT. Consulte [`LICENSE`](LICENSE) para mais informações.
