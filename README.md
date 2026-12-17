# 📊 Dashboards Power BI

Repositório com os dashboards de Power BI desenvolvidos durante o meu curso, reunindo projetos de análise de dados em diferentes áreas de negócio: vendas, produção e recursos humanos.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge)
![Status](https://img.shields.io/badge/status-em%20andamento-yellow?style=for-the-badge)

---

## 📑 Sumário

- [Sobre o repositório](#-sobre-o-repositório)
- [Projetos](#-projetos)
- [Tecnologias e conceitos](#-tecnologias-e-conceitos)
- [Estrutura de pastas](#-estrutura-de-pastas)
- [Como visualizar](#-como-visualizar)
- [Aprendizados](#-aprendizados)
- [Autora](#-autora)

---

## 🎯 Sobre o repositório

Este repositório documenta minha evolução prática em **Business Intelligence e visualização de dados** com Power BI. Cada dashboard foi construído a partir de uma base de dados diferente, passando por todo o fluxo de trabalho:

1. **Extração e tratamento** dos dados (Power Query)
2. **Modelagem** (relacionamentos entre tabelas)
3. **Criação de medidas** (DAX)
4. **Construção de visuais** e storytelling com dados
5. **Publicação** e documentação

---

## 🗂️ Projetos

| # | Dashboard | Área | Status |
|---|-----------|------|--------|
| 1 | [Dashboard de Vendas](./01-dashboard-vendas) | Comercial | ✅ Concluído |
| 2 | [Dashboard de Produção](./02-dashboard-producao) | Operações / Indústria | ✅ Concluído |
| 3 | [Dashboard de RH com IA](./03-dashboard-rh-ia) | Recursos Humanos | 🔜 Em breve |
| 4 | Dashboard 4 | A definir | 🔜 Em breve |

### 1️⃣ Dashboard de Vendas

Análise do desempenho comercial.

- **Objetivo:** acompanhar o desempenho de vendas ao longo do tempo.
- **Indicadores:** _(ex.: faturamento total, ticket médio, quantidade vendida, vendas por produto/região/vendedor)_
- **Principais insights:** _(descreva aqui o que o dashboard permite descobrir)_

![Dashboard de Vendas](./01-dashboard-vendas/imagens/vendas.png)

### 2️⃣ Dashboard de Produção

Monitoramento da produção e da eficiência operacional.

- **Objetivo:** acompanhar volumes produzidos, desempenho e possíveis gargalos.
- **Indicadores:** _(ex.: volume produzido, meta x realizado, eficiência, perdas/refugo)_
- **Principais insights:** _(descreva aqui)_

![Dashboard de Produçãos](./02-dashboard-producao/imagens/producao.png)

### 3️⃣ Dashboard de RH com IA

Análise de pessoas com apoio de recursos de Inteligência Artificial.

- **Objetivo:** analisar indicadores de RH e apoiar a tomada de decisão com recursos de IA.
- **Indicadores:** _(ex.: headcount, turnover, absenteísmo, distribuição por área/cargo)_
- **Recursos de IA utilizados:** _(ex.: Copilot, visuais de IA, Perguntas e Respostas, influenciadores principais)_
- **Principais insights:** _(descreva aqui)_

> 📸 _Adicione um print em `03-dashboard-rh-ia/imagens/`_

### 4️⃣ Dashboard 4 — _em breve_

Este projeto será adicionado assim que for concluído. 🚀

---

## 🛠️ Tecnologias e conceitos

- **Power BI Desktop**
- **Power Query (M)** — limpeza e transformação de dados
- **DAX** — medidas e colunas calculadas
- **Modelagem de dados** — tabelas fato e dimensão, relacionamentos
- **Design de dashboards** — layout, hierarquia visual, uso de cores
- **Recursos de IA do Power BI** — aplicados no dashboard de RH

---

## 📁 Estrutura de pastas

```
powerbi-dashboards/
├── 01-dashboard-vendas/
│   ├── dashboard-vendas.pbix
│   ├── dados/
│   └── imagens/
├── 02-dashboard-producao/
│   ├── dashboard-producao.pbix
│   ├── dados/
│   └── imagens/
├── 03-dashboard-rh-ia/
│   ├── dashboard-rh-ia.pbix
│   ├── dados/
│   └── imagens/
├── 04-dashboard-em-breve/
├── .gitignore
└── README.md
```

---

## 👀 Como visualizar

1. Clone o repositório:
   ```bash
   git clone https://github.com/amandamenezj/powerbi-dashboards.git
   ```
2. Instale o [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (gratuito, apenas Windows).
3. Abra o arquivo `.pbix` da pasta do projeto desejado.
4. Caso o Power BI peça para atualizar os dados, aponte para os arquivos na pasta `dados/` do respectivo projeto.

> 💡 Se preferir, confira os prints na pasta `imagens/` de cada projeto.

---

## 📚 Aprendizados

- Importação e tratamento de dados com Power Query
- Criação de medidas com DAX
- Construção de modelos de dados relacionais
- Escolha de visuais adequados para cada tipo de informação
- Aplicação de recursos de IA na análise de dados
- Boas práticas de design e storytelling com dados

---

## 👩‍💻 Autora

**Amanda**

- GitHub: [@amandamenezj](https://github.com/amandamenezj)
- LinkedIn: https://www.linkedin.com/in/amanda-menezes-bb5274303/



⭐ Se este repositório foi útil ou interessante para você, deixe uma estrela!

> **Nota:** os dados utilizados nestes projetos são fornecidos pelo curso para fins educacionais.
