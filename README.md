# 📊 Análise de Evasão de Clientes (Churn) – TelecomX-BR (fictício)

Este repositório contém a análise exploratória de dados (EDA) do projeto **Churn de Clientes da Telecom X**, com o objetivo de identificar os principais fatores associados ao cancelamento dos serviços por parte dos clientes e apoiar estratégias de retenção baseadas em dados.

## 🧠 Objetivo

Compreender os padrões de evasão (churn) dos clientes da Telecom X por meio da análise de dados demográficos, serviços contratados e histórico de pagamentos. O projeto busca responder: **quais fatores aumentam a probabilidade de um cliente deixar a empresa?**

---

## 🗂️ Estrutura do Projeto

- `challenge-telecomxbr.ipynb`: notebook com o passo a passo completo da análise de dados.
- `README.md`: este documento.

---

## ⚙️ Tecnologias e Bibliotecas Utilizadas

- **Python 3.10+**
- **Google Colab** (ambiente de execução)
- **Pandas** – Manipulação de dados
- **NumPy** – Operações numéricas
- **Matplotlib & Seaborn** – Visualizações gráficas
- **Requests** – Extração de dados via API

---

## 🔍 Etapas da Análise

1. **Coleta de Dados**  
   - Dados em formato JSON extraídos de uma API pública da Alura.

2. **Tratamento e Limpeza (ETL)**  
   - Normalização de dados aninhados.  
   - Conversão de tipos e remoção de valores ausentes.  
   - Tradução de colunas e valores para o português.  
   - Criação de novas variáveis, como fatura diária.

3. **Análise Exploratória de Dados (EDA)**  
   - Análises descritivas das variáveis.  
   - Comparações entre clientes que evadiram e os que permaneceram.  
   - Visualizações com gráficos de barras, roscas, boxplots e mapas de calor.

4. **Principais Descobertas**  
   - Clientes com contrato mensal e pagamento via boleto eletrônico são mais propensos a evadir.  
   - Serviços como segurança online e suporte técnico estão associados à maior retenção.  
   - Idosos e novos clientes apresentam maior risco de evasão.  
   - Contratos de longo prazo (anual ou bienal) têm baixíssima taxa de evasão.

5. **Recomendações Estratégicas**  
   - Investigar experiência com fibra óptica.  
   - Criar pacotes com serviços adicionais.  
   - Incentivar contratos de longo prazo.  
   - Desenvolver ações específicas para novos clientes e clientes idosos.

---

## ▶️ Como Executar o Projeto

> Este projeto foi desenvolvido e executado no **Google Colab**, sem necessidade de instalação local.

Caso deseje rodar localmente:

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/churn-telecomx.git
   cd churn-telecomx
   ```

2. Instale as dependências:
   ```bash
   pip install pandas matplotlib seaborn requests
   ```

3. Execute o notebook:
   - Abra o arquivo `.ipynb` em um ambiente Jupyter Notebook ou Google Colab.

---

## ❗ Possíveis Problemas

- **Erro de importação de dados via API**: verifique a conexão com a internet e o link da API.
- **Problemas com acentuação em visualizações**: use fontes que suportem UTF-8 ou configure corretamente o ambiente gráfico.

---

## 📌 Próximos Passos

- Aplicação de modelos preditivos para classificar clientes com alta chance de evasão.
- Criação de dashboards interativos para facilitar a tomada de decisões.

---

## 👤 Autor

Desenvolvido por **Vitor Paixão** – Estagiário de TI com foco em Data Science.  
Formação: Análise e Desenvolvimento de Sistemas – UNIASSELVI  
Certificação: Oracle + Alura (Programa ONE – Data Science)