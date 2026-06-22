# 🏥 Projeto Semantix - Análise da Distribuição de Leitos Hospitalares no Distrito Federal

## 📌 Objetivo

Este projeto tem como objetivo analisar a distribuição dos leitos hospitalares e da infraestrutura de saúde no Distrito Federal utilizando dados públicos disponibilizados pelo Ministério da Saúde.

Através da análise exploratória de dados (EDA), busca-se compreender a capacidade instalada da rede hospitalar, a disponibilidade de leitos destinados ao Sistema Único de Saúde (SUS) e a distribuição dos leitos de terapia intensiva (UTI), contribuindo para uma visão mais clara da estrutura de saúde disponível para a população.

---

# 1. Problema

O acesso à saúde é um dos principais desafios enfrentados pelos gestores públicos.

Mesmo em regiões relativamente desenvolvidas, podem existir diferenças significativas na distribuição de hospitais, leitos hospitalares e leitos de terapia intensiva.

Dessa forma, surge a seguinte questão:

**A distribuição dos recursos hospitalares no Distrito Federal atende adequadamente às necessidades da população?**

Responder essa pergunta é importante para identificar possíveis gargalos na infraestrutura de saúde e fornecer informações que possam apoiar futuras decisões de gestão e planejamento.

---

# 2. Justificativa do Uso de Dados

A análise de dados permite transformar informações brutas em conhecimento útil para tomada de decisão.

Por meio dos dados é possível:

* Identificar regiões e hospitais com maior ou menor concentração de leitos.
* Avaliar a disponibilidade de leitos destinados ao SUS.
* Identificar possíveis desigualdades na distribuição da infraestrutura hospitalar.
* Apoiar políticas públicas baseadas em evidências.
* Produzir indicadores relevantes para acompanhamento da saúde pública.

---

# 3. Fonte de Dados

## Hospitais e Leitos - Ministério da Saúde

Base pública contendo informações sobre:

* Estabelecimentos hospitalares
* Quantidade de leitos
* Leitos SUS
* Leitos de UTI
* Tipo de unidade hospitalar
* Natureza jurídica

Fonte:

https://dadosabertos.saude.gov.br/dataset/hospitais-e-leitos

---

# 4. Metodologia

O projeto foi desenvolvido seguindo as etapas abaixo:

## Coleta

Download dos arquivos públicos disponibilizados pelo Ministério da Saúde.

## Tratamento

* Padronização de colunas.
* Tratamento de valores ausentes.
* Conversão de tipos de dados.
* Consolidação dos hospitais.
* Validação de registros duplicados.

## Análise Exploratória

Foram realizadas análises para:

* Quantidade de hospitais.
* Distribuição por tipo de unidade.
* Distribuição por natureza jurídica.
* Quantidade de leitos.
* Quantidade de leitos SUS.
* Quantidade de leitos de UTI.
* Quantidade de leitos de UTI SUS.

## Visualização

Os resultados foram apresentados utilizando:

* Python
* Pandas
* Matplotlib
* PySpark
* Looker Studio

---

# 5. Ferramentas Utilizadas

* Python
* Pandas
* NumPy
* Matplotlib
* PySpark
* Jupyter Notebook
* GitHub
* Looker Studio

---

# 6. Principais Resultados

A análise identificou:

* 68 hospitais analisados no Distrito Federal.
* 46 Hospitais Gerais (67,6%).
* 22 Hospitais Especializados (32,4%).
* 43 hospitais privados.
* 19 hospitais públicos.
* 6 hospitais filantrópicos.

Os hospitais com maior quantidade de leitos SUS foram:

1. Hospital de Base do Distrito Federal – 888 leitos.
2. Hospital Regional de Ceilândia – 533 leitos.
3. HRSM – 523 leitos.
4. HRT Hospital Regional de Taguatinga – 435 leitos.
5. HRG – 428 leitos.

A análise demonstrou que, apesar da predominância de hospitais privados, a maior capacidade destinada ao SUS encontra-se concentrada nos hospitais públicos regionais.

---

# 7. Dashboard

Dashboard desenvolvido no Looker Studio para apresentação dos resultados e insights.

Link:

https://datastudio.google.com/reporting/ebda0eee-725e-47a2-a086-9b71f361d6ba

---

# 8. Estrutura do Projeto

```text
projeto-semantix-saude-df
│
├── README.md
├── data
│   ├── raw
│   └── processed
│
├── notebooks
│   └── eda_saude_df.ipynb
│
├── dashboard
│   └── link_looker_studio.txt
│
└── docs
    └── relatorio_insights.md
```

---

# 9. Autor

Anderson Átila Alves da Silva

📧 [anderson.a.alves92@gmail.com](mailto:anderson.a.alves92@gmail.com)

🔗 GitHub: https://github.com/andersonaalves92

🔗 LinkedIn: https://www.linkedin.com/in/andersonaatila
