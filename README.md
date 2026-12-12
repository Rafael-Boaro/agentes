# Agentes Inteligentes de Suporte ao Desenvolvimento e Performance

Configurações declarativas e instruções operacionais de agentes autônomos de Inteligência Artificial para governança Git, desenvolvimento front-end, arquitetura de interfaces e mentoria técnica.

## Contexto e Problema

Ao usar agentes de IA no dia a dia de desenvolvimento, instruções improvisadas geram comportamento inconsistente: commits genéricos, risco de vazamento de segredos, componentes front-end inchados e respostas rasas de mentoria.

Este repositório centraliza em versão controlada cinco definições declarativas de agentes (`agent.md`), cada um com escopo, permissões e critérios de qualidade bem delimitados.

## Solução Proposta

Cada agente vive em seu próprio diretório (`<nome>/agent.md`) com frontmatter YAML (`name`, `description`, `tools`) e regras operacionais em Markdown:

```mermaid
flowchart TD
    User[Desenvolvedor / Estudante] --> APEX[APEX - Mentor Elite]
    User --> GitKeeper[Git Keeper - Gerenciador Git]
    User --> Blueprint[Blueprint Maker - Arquiteto UI]
    User --> Frontend[DevCraft - Desenvolvedor React]
    User --> DIOAgent[DIO Agent - Mentor DIO]

    Blueprint -->|Especificações e Prompts| Frontend
    APEX --> Arch[System Design e Refatoração]
    APEX --> Career[Currículo e Posicionamento]
    GitKeeper --> GitFlow[Commits, Branches e Remoto]
    GitKeeper --> Quality[READMEs, .gitignore e Segurança]
    DIOAgent --> Learning[Planos de Estudo e Desafios]
    Frontend --> Code[Componentes React e Tailwind]
```

## Agentes Disponíveis

### 1. Git Keeper (`git-agent`)

Agente focado em governança de código, versionamento e gestão de repositórios Git e GitHub no ambiente Linux:

- Auditoria prévia de arquivos antes de qualquer commit.
- Varredura automatizada contra vazamento de segredos e credenciais.
- Padronização de histórico via Conventional Commits em passos atômicos.
- Documentação técnica completa de projetos com foco em portfólio.
- Integração e automação com GitHub CLI (`gh`).

### 2. Mentor Elite / APEX (`agent-auxiliar`)

Agente de mentoria técnica e performance (estilo Staff Engineer / CTO):

- Revisão crítica de escolhas arquiteturais e System Design.
- Análise de complexidade assintótica (Big O) e práticas de Clean Code.
- Auditoria de currículo com foco no framework XYZ (impacto quantificável).
- Orientação voltada a Engenharia de Dados, Backend e IA.

### 3. Mentor DIO (`dio-agent`)

Mentor educacional de IA voltado a estudantes de tecnologia da plataforma DIO:

- Condução pedagógica baseada em Problem-Based Learning sem entrega direta de soluções prontas.
- Suporte estruturado para Desafios de Código e Desafios de Projeto.
- Elaboração e acompanhamento de planos de estudo personalizados.
- Orientação sobre carreiras de IA e revisão de portfólio.

### 4. DevCraft Front-end (`frontend-dev-agent`)

Engenheiro de software front-end focado em interfaces modernas, componentizadas e acessíveis:

- Desenvolvimento em React 18+, Vite, TypeScript estrito e Tailwind CSS.
- Abordagem Mobile-First, semântica HTML e acessibilidade (a11y).
- Separação entre camada de apresentação, tipos e dados (`mocks`).
- Componentes modulares de baixa complexidade (arquivos abaixo de 150 linhas).

### 5. Blueprint Maker (`web-blueprint-agent`)

Arquiteto de UX/UI e engenheiro de prompts especializado em interfaces web:

- Transformação de ideias iniciais em especificações visuais e técnicas detalhadas.
- Definição de paleta de cores, tipografia, seções e jornadas utilizando nomenclatura do Tailwind CSS.
- Geração de prompts estruturados para orientar agentes desenvolvedores front-end.

## Arquitetura e Tecnologias

| Camada | Tecnologia | Papel na Solução |
|---|---|---|
| Formato de definição | Markdown e YAML Frontmatter | Declaração portátil de personas, escopos e ferramentas |
| Especificação | `agent.md` / Harness de Agentes | Carregamento direto por CLIs compatíveis com agentes declarativos |
| Controle de versão | Git e GitHub CLI (`gh`) | Governança operacional utilizada pelo `git-agent` |
| Stacks alvo | React, Vite, TypeScript, Tailwind CSS, Python, SQL | Ecossistemas cobertos pelas instruções dos agentes |
| Ambiente alvo principal | Linux Mint / Bash | Ambiente operacional padrão do autor |

Estrutura do repositório:

```text
.
├── .gitattributes              # Normalização de quebras de linha
├── .gitignore                  # Regras de exclusão para Git
├── LICENSE                     # Licença MIT
├── README.md                   # Documentação técnica do repositório
├── agent-auxiliar/
│   └── agent.md                # Definição do agente APEX / Mentor Elite
├── dio-agent/
│   └── agent.md                # Definição do agente DIO Agent
├── frontend-dev-agent/
│   └── agent.md                # Definição do agente DevCraft Front-end
├── git-agent/
│   └── agent.md                # Definição do agente Git Keeper
└── web-blueprint-agent/
    └── agent.md                # Definição do agente Blueprint Maker
```

## Decisões Técnicas e Trade-offs

- **Estrutura declarativa em Markdown:** facilita leitura, revisão em pull requests e versionamento no Git sem acoplamento a um SDK específico.
- **Segregação de responsabilidades:** separa governança operacional (`git-agent`), mentoria técnica (`agent-auxiliar`), mentoria educacional (`dio-agent`), arquitetura de UI (`web-blueprint-agent`) e implementação front-end (`frontend-dev-agent`).
- **Comunicação técnica sem emojis:** adotada neste README e nos agentes técnicos (`git-agent`, `agent-auxiliar`, `frontend-dev-agent` e `web-blueprint-agent`) para manter clareza e legibilidade no terminal.

## Instalação e Utilização

Pré-requisitos: harness compatível com arquivos `agent.md`, Git 2.40+ e GitHub CLI (`gh`) autenticado para operações do `git-agent`.

Linux (Ubuntu / Linux Mint), em Bash:

```bash
git clone https://github.com/Rafael-Boaro/agentes.git
cd agentes

# Copiar os agentes para o diretório local esperado pelo harness compatível (ex.: Antigravity CLI)
mkdir -p ~/.agents/agents
cp -r agent-auxiliar dio-agent frontend-dev-agent git-agent web-blueprint-agent ~/.agents/agents/
```

## Configuração

O repositório não utiliza variáveis de ambiente nem credenciais. Para reutilizar os agentes em outro perfil, edite os dados pessoais e preferências diretamente dentro de cada `agent.md`.

## Resultados e Limitações Conhecidas

- **Resultados verificados:** cinco especificações operacionais completas, versionadas e em uso prático no fluxo de desenvolvimento e documentação do portfólio.
- **Limitações conhecidas:**
  - Os arquivos `agent.md` embutem contexto pessoal do autor (FATEC Mococa, conta `Rafael-Boaro`, Linux Mint), exigindo personalização antes do uso por terceiros.
  - O caminho de instalação `~/.agents/agents/` é específico do harness local adotado e pode variar conforme a ferramenta de agentes utilizada.
  - Diferentemente dos agentes técnicos e deste README, o arquivo `dio-agent/agent.md` ainda mantém 5 emojis em exemplos da sua persona pedagógica.

## Autor

Rafael Paolielo Boaro  
GitHub: [Rafael-Boaro](https://github.com/Rafael-Boaro)

## Licença

Distribuído sob a licença MIT. Consulte [`LICENSE`](LICENSE) para mais informações.
