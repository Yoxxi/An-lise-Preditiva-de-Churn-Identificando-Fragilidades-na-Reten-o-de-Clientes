# Análise Preditiva de Churn: Estratégias para Retenção de Clientes

Este projeto visa identificar os principais fatores que levam à rotatividade de clientes (Churn) em uma empresa de telecomunicações. A análise foca em transformar dados brutos em inteligência de negócio para apoiar decisões estratégicas de retenção.

📝 Contexto do Problema
O custo de aquisição de um novo cliente (CAC) é significativamente maior do que o custo de manutenção de um cliente atual. O objetivo desta análise foi investigar padrões comportamentais e financeiros no dataset de telecomunicações para responder: Por que os clientes estão saindo e como podemos prever esse movimento?

🛠️ Ferramentas e Tecnologias
Python 3.x: Linguagem base para a análise.

Pandas: Manipulação, limpeza e tradução dos dados.

Matplotlib & Seaborn: Criação de visualizações estatísticas e análise exploratória (EDA).

Jupyter Notebook: Ambiente de desenvolvimento e documentação dos passos.

📊 Metodologia Aplicada
Limpeza e Tratamento: Conversão de tipos de dados (como a coluna TotalCharges para numérico) e tradução de variáveis para facilitar a interpretação do negócio.

Análise Exploratória (EDA): Investigação da relação entre variáveis categóricas (Contrato, Método de Pagamento, Serviços) e a taxa de cancelamento.

Identificação de Pontos Críticos: Cruzamento de dados para isolar os perfis de clientes com maior probabilidade de Churn.

💡 Principais Insights
Insight 1: O Risco do Contrato Mensal. Clientes com contratos de renovação mensal apresentam uma taxa de churn drasticamente superior aos de contratos anuais. O modelo "mês a mês" serve como uma porta de saída facilitada para o cliente.

Insight 2: Gargalo no Método de Pagamento. O uso de "Electronic Check" (Cheque Eletrônico) está correlacionado com os maiores índices de evasão, sugerindo problemas na experiência de pagamento ou falta de automatização.

Insight 3: Vulnerabilidade na Fibra Óptica. Surpreendentemente, clientes de fibra óptica (serviço premium) apresentam alto churn quando combinados com contratos de curto prazo, indicando que a qualidade do serviço ou o preço podem não estar retendo esses usuários de alto valor.
