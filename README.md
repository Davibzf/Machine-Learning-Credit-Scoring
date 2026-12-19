# 🧠 ML-CS — Machine Learning Credit Scoring

**Modelo supervisionado de classificação de risco de crédito utilizando Random Forest**

[![Python](https://img.shields.io/badge/Python-3.11.4-blue.svg)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.0.3-blue.svg)](https://pandas.pydata.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.3.0-orange.svg)](https://scikit-learn.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-green.svg)](https://jupyter.org/)
[![Licença](https://img.shields.io/badge/license-MIT-green)](LICENSE)

---

## 📋 Índice
- [Visão Geral](#-visão-geral)
- [Objetivos](#-objetivos)
- [Pipeline do Projeto](#-pipeline-do-projeto)
- [Resultados](#-resultados)
- [Tecnologias](#-tecnologias)
- [Como Executar](#-como-executar)
- [Estrutura do Código](#-estrutura-do-código)
- [Análise das Variáveis](#-análise-das-variáveis)
- [Aplicações](#-possíveis-aplicações)
- [Limitações](#-limitações)
- [Autor](#-autor)

---

## 🎯 Visão Geral

O **ML-CS (Machine Learning Credit Scoring)** é um projeto de **Machine Learning supervisionado** desenvolvido para prever o score de crédito de clientes a partir de dados financeiros, demográficos e comportamentais estruturados.

> **Contexto:** Instituições financeiras precisam avaliar rapidamente o perfil de crédito de clientes para tomada de decisão em empréstimos, financiamentos e concessão de limites.

### 📊 Fonte dos Dados
- Dataset público da plataforma **Kaggle**
- Simulação de cenário real do setor financeiro
- **100.000 registros** com 25 variáveis
- Classes alvo: **Poor** (Ruim), **Standard** (Médio), **Good** (Bom)

---

## 🎯 Objetivos

| Objetivo | Descrição |
|----------|-----------|
| **🤖 Automação** | Substituir análise manual por modelo preditivo |
| **📉 Redução de Risco** | Minimizar subjetividade na concessão de crédito |
| **🔍 Identificação de Padrões** | Descobrir variáveis mais relevantes para risco |
| **📚 Demonstração Técnica** | Portfólio em Data Science e ML |

---

## Pipeline reproduzível

- Separação por cliente entre treino e teste para evitar vazamento entre registros do mesmo cliente.
- Pré-processamento aprendido apenas no treino, com imputação e codificação one-hot de categorias desconhecidas.
- Random Forest com semente fixa, pesos de classe e paralelização.
- Acurácia, acurácia balanceada e relatório por classe calculados a cada execução. As métricas históricas da V1 não são comparáveis diretamente ao novo protocolo.

## Como executar

```bash
git clone https://github.com/Davibzf/Machine-Learning-Credit-Scoring.git
cd Machine-Learning-Credit-Scoring
pip install -r requirements.txt
jupyter notebook ML-CS.ipynb
```

## 📈 Análise das Variáveis

### Variáveis Utilizadas (24 features)

| Categoria | Variáveis |
|-----------|-----------|
| **Demográficas** | idade, profissao |
| **Financeiras** | salario_anual, divida_total, investimento_mensal, saldo_final_mes |
| **Comportamentais** | dias_atraso, num_pagamentos_atrasados, comportamento_pagamento |
| **Produtos** | num_contas, num_cartoes, num_emprestimos |
| **Crédito** | mix_credito, idade_historico_credito, taxa_uso_credito, juros_emprestimo |
| **Empréstimos** | emprestimo_carro, emprestimo_casa, emprestimo_pessoal, emprestimo_credito, emprestimo_estudantil |

### Distribuição das Classes
- **Good** (Bom): Clientes de baixo risco
- **Standard** (Médio): Risco moderado
- **Poor** (Ruim): Alto risco de inadimplência

---

## 🚀 Possíveis Aplicações

- 🏦 **Bancos e Fintechs**: Automação de análise de crédito
- 📱 **Sistemas de Decisão**: Score em tempo real para aprovações
- 📊 **Análise de Portfólio**: Segmentação de clientes por risco
- 🎓 **Educacional**: Estudo de casos em Data Science
- 📈 **Portfólio**: Demonstração de habilidades em ML

---

## ⚠️ Limitações e Considerações

### Limitações Técnicas
- ✅ Modelo treinado com dados públicos (não reflete cenário real completo)
- Pesos de classe aplicados; não houve validação independente
- ✅ Hiperparâmetros não otimizados (Random Forest padrão)
- Sem validação cruzada
- Pipeline único reutilizado nos novos dados

### Aviso Legal
> ⚖️ **Este projeto possui fins educacionais e demonstrativos.**  
> Não deve ser utilizado diretamente para decisões financeiras reais sem:
> - Validações regulatórias
> - Auditoria independente do modelo
> - Conformidade com LGPD e legislação bancária
> - Testes em ambiente controlado

---

## 📌 Melhorias Futuras

- [ ] **Otimização de hiperparâmetros** com GridSearchCV
- [ ] **Teste de outros algoritmos** (XGBoost, LightGBM)
- [ ] **Validação cruzada** para maior robustez
- [ ] **Balanceamento de classes** (SMOTE)
- [ ] **Interpretabilidade** com SHAP/LIME
- [ ] **API REST** para deploy do modelo
- [ ] **Persistência do modelo** com joblib/pickle
- [ ] **Salvar codificadores** para consistência em produção

---

## 👨‍💻 Autor

**Davi Bezerra Fraga**  
Estudante e entusiasta de **Backend, IA e Machine Learning**

| | |
|---|---|
| **📧 Email** | davibezerrafraga@gmail.com |
| **🔗 LinkedIn** | [https://www.linkedin.com/in/davizf/](https://www.linkedin.com/in/davizf/) |
| **🐙 GitHub** | [https://github.com/Davibzf](https://github.com/Davibzf) |
| **🌐 Portfólio** | [davibezerrafraga.vercel.app](https://davibezerrafraga.vercel.app) |

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

> ⭐ **Se este projeto foi útil para seus estudos, considere dar uma estrela no GitHub!**  
> 💬 *Feedback, sugestões e contribuições são sempre bem-vindos*

---

**📌 Status do Projeto:** Concluído (V1) — Manutenção e melhorias futuras conforme roadmap.
