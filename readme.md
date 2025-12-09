# Sistema de Recomendação de Investimentos — Análise com Carteira Simulada

Este projeto realiza uma **análise personalizada da carteira de investimentos** de um cliente, utilizando o arquivo **ativos.csv** como simulação dos ativos atuais.  
Com base nesses dados, o notebook **recomendacao.ipynb** avalia a composição da carteira, interpreta riscos, identifica oportunidades e gera uma **recomendação estruturada** alinhada ao perfil e ao objetivo informado.

---

## 💼 Objetivo do Projeto

O foco deste notebook é produzir **recomendações iniciais e contextualizadas** para melhorar a carteira do cliente.  
Ele foi desenhado para:

- Interpretar a carteira atual (dados de **ativos.csv**)  
- Identificar concentrações, riscos ou falta de diversificação  
- Gerar insights sobre distribuição ideal  
- Criar um **relatório final** com recomendações coerentes e justificadas  

O resultado é um documento claro, objetivo e útil tanto para consulta rápida quanto para decisões preliminares de investimento.

---

## 📊 O que o arquivo faz

Ao rodar o projeto, ele:

- Carrega e interpreta o arquivo **ativos.csv**, que representa a carteira real (ou simulada) do cliente  
- Avalia:
  - níveis de exposição por classe de ativo  
  - possíveis desequilíbrios  
  - concentração em setores ou emissores  
  - presença (ou ausência) de ativos defensivos  
- Analisa o objetivo informado pelo usuário (ex.: aumentar rentabilidade, reduzir risco, buscar equilíbrio, etc.)  
- Monta um **relatório de recomendação**, organizado em:
  - pontos fortes da carteira  
  - pontos de atenção  
  - ajustes sugeridos  
  - nova composição recomendada  
  - justificativas embasadas  

---

## 🧠 Utilidades e Aplicações

Este projeto pode ser utilizado para:

- Produzir recomendações rápidas para clientes  
- Realizar análises preliminares de portfólios  
- Guiar decisões iniciais de rebalanceamento  
- Montar relatórios de investimento para consultorias ou assessorias  
- Oferecer direcionamento estratégico antes de análises quantitativas mais profundas  

Ele funciona como uma ferramenta prática e automatizada para gerar **relatórios claros e acionáveis**.

---

## 🏗️ Como Funciona o Processo

1. **Leitura da carteira**  
   O notebook importa os dados do arquivo ativos.csv (quantidade, preço, classe ou qualquer estrutura presente).

2. **Processamento da carteira**  
   São avaliados peso, distribuição, risco básico e eventuais gargalos.

3. **Consideração do objetivo informado**  
   O usuário define um foco (conservador, equilibrado, arrojado, proteção, crescimento, etc.).

4. **Geração da recomendação**  
   O notebook elabora sugestões detalhadas baseadas na carteira atual e no objetivo.

5. **Criação do relatório final**  
   Incluindo insights, ajustes e justificativas claras.

---

## 🚀 Possíveis Expansões Futuras

- Cálculo de risco (volatilidade, Sharpe, beta etc.)  
- Geração automática de PDF do relatório  
- Visualizações interativas de alocação  
- Avaliação do impacto das recomendações na carteira otimizada

---

## 📄 Licença
Uso e modificação são livres.

