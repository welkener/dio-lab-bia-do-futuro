🤖 Finn — Educador Financeiro Inteligente

Finn é um agente de IA Generativa voltado para educação financeira, desenvolvido como solução final do laboratório “BIA do Futuro” da Digital Innovation One (DIO).

O projeto apresenta uma solução funcional que integra documentação, dados, prompts e código, avançando sobre o template original e consolidando um agente totalmente operacional.

🎯 Objetivo do Projeto

O objetivo central é desenvolver um agente inteligente capaz de:

Interpretar dados financeiros e o perfil do usuário;

Atuar como um educador financeiro, e não apenas como um mecanismo de resposta;

Fornecer orientações contextualizadas, claras e didáticas;

Demonstrar, na prática, a aplicação da IA Generativa em um domínio real.

🧠 Sobre o Agente: Finn

O Finn foi projetado para funcionar como um educador financeiro digital, com foco em:

Análise contextual de informações financeiras;

Comunicação simples e acessível;

Geração de recomendações acionáveis;

Apoio à tomada de decisão consciente.

O agente utiliza dados mockados e regras de negócio para simular cenários próximos ao uso real.

📁 Estrutura do Repositório
📁 lab-agente-financeiro/
│
├── 📄 README.md
│
├── 📁 data/                          # Dados mockados utilizados pelo agente
│   ├── historico_atendimento.csv     # Histórico de atendimentos (CSV)
│   ├── perfil_investidor.json        # Perfil do cliente (JSON)
│   ├── produtos_financeiros.json     # Produtos disponíveis (JSON)
│   └── transacoes.csv                # Histórico de transações (CSV)
│
├── 📁 docs/                          # Documentação do projeto
│   ├── 01-documentacao-agente.md     # Caso de uso e arquitetura
│   ├── 02-base-conhecimento.md       # Estratégia de dados
│   ├── 03-prompts.md                 # Engenharia de prompts
│   ├── 04-metricas.md                # Avaliação e métricas
│   └── 05-pitch.md                   # Roteiro do pitch
│
├── 📁 src/                           # Código-fonte da aplicação
│   └── app.py                        # Aplicação Streamlit do Finn
│
├── 📁 assets/                        # Imagens e diagramas (pasta vazia)
│   └── ...
│
└── 📁 examples/                      # Exemplos e referências (pasta vazia)
    └── README.md


A organização prioriza a separação entre documentação, dados e implementação, facilitando o uso, manutenção e evolução.

🔄 Fluxo de Funcionamento do Agente (Mermaid)

O diagrama a seguir representa o fluxo lógico, desde a entrada do usuário até a resposta final:

flowchart TD
    A[Usuário] --> B[Entrada / Pergunta]
    B --> C[Análise de Contexto Financeiro]
    C --> D[Consulta aos Dados Mockados]
    D --> E[Regras de Negócio Financeiras]
    E --> F[IA Generativa]
    F --> G[Geração de Resposta Educacional]
    G --> H[Resposta ao Usuário]

🛠️ Tecnologias e Conceitos Utilizados

IA Generativa (LLMs)

Engenharia de Prompts

Simulação de dados financeiros

Arquitetura orientada a produto

Desenvolvimento de agentes inteligentes

🚀 Execução do Projeto
1. Clonar o repositório:
git clone https://github.com/welkener/dio-lab-bia-do-futuro.git

2. Navegar até o diretório do projeto:
cd dio-lab-bia-do-futuro

3. Instalar dependências necessárias:
pip install streamlit pandas requests

4. Executar a aplicação localizada em src/:
py -m streamlit run .\src\app.py


📚 Contexto Acadêmico

Este projeto foi desenvolvido como parte de um laboratório prático da DIO, com foco em:

Aplicação de IA Generativa em cenários reais;

Estruturação de um repositório com padrão profissional;

Entrega de uma solução completa envolvendo documentação + dados + código.
