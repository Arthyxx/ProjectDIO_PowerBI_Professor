# 🎓 Data Warehouse – Universidade + Power BI  
### 🚀 Projeto de Integração MySQL + Power BI

Este repositório contém o desenvolvimento de um **Data Warehouse (DW)** acadêmico, integrando dados de um banco MySQL (via XAMPP) ao **Power BI Desktop**, para análise de desempenho de cursos, professores e matrículas universitárias.

---

## 🧠 Objetivo do Projeto
O projeto tem como objetivo criar uma base analítica capaz de responder perguntas como:

- Quantos alunos estão matriculados por curso e por professor?  
- Qual a média de alunos por turma?  
- Qual a taxa de ocupação das vagas disponíveis?  
- Como está a distribuição de matrículas entre departamentos?

---

## 🧩 Estrutura do Banco de Dados (DW)

### 📚 Tabelas Dimensionais
| Dimensão | Descrição |
|-----------|------------|
| **dimAluno** | Informações dos alunos (ID, nome, curso, faixa etária, etc.) |
| **dimCurso** | Lista de cursos ofertados (nome, departamento, nível, etc.) |
| **dimDepartamento** | Departamentos acadêmicos responsáveis pelos cursos |
| **dimDisciplina** | Disciplinas e suas cargas horárias |
| **dimProfessor** | Professores, identificadores e nomes |
| **dimTempo** | Datas e períodos letivos para análise temporal |

### 📦 Tabelas Fato
| Fato | Descrição |
|------|------------|
| **fatoMatricula** | Registra as matrículas dos alunos nas disciplinas |
| **fatoOferta** | Dados sobre turmas, vagas oferecidas e preenchidas |

---

## ⚙️ Processo de ETL
1. **Extração** dos dados do banco operacional (`universidade`).
2. **Transformação** em um modelo dimensional (`universidade_dw`).
3. **Carga** das tabelas no Power BI via conector MySQL.
4. **Criação de medidas DAX** para análise de desempenho.

---

## 📊 Painel Analítico – Power BI

### Página 1: **Visão Geral**
- Cartões de **Total de Matrículas**, **Taxa de Ocupação Média**, **Qtd. Professores**, **Qtd. Cursos**  
- Gráfico de barras: **Matrículas por Departamento**  

### Página 2: **Desempenho por Professor**
| Visual | Campos |
|--------|--------|
| 📋 **Tabela** | Professor × Disciplina × Média Alunos por Turma × Taxa de Ocupação % |
| 📊 **Gráfico de barras horizontais** | Contagem de Professor por Campus |
| 📊 **Cartão de contexto** | Matriculas por Professor |

> 💡 Medidas principais:
> ```DAX
> Matrículas por Professor = COUNTROWS(fatoMatricula)
> Média Alunos por Turma = DIVIDE([Vagas Preenchidas], [Qtd. Turmas])
> Taxa de Ocupação % = DIVIDE([Vagas Preenchidas], [Vagas Previstas], 0)
> ```
> *(Formatadas como percentual e com 0 casas decimais no Power BI.)*

---

## 🧠 Insights Principais
- Professores com maior número de matrículas também concentram maior taxa de ocupação.  
- A média geral de alunos por turma é de **~17,8 alunos**.  
- A taxa média de ocupação é de **78 %**, indicando bom aproveitamento de vagas.  
- Departamentos com mais disciplinas ofertadas tendem a manter melhor equilíbrio de turmas.

---

## 🧰 Tecnologias Utilizadas
- **MySQL / MariaDB (via XAMPP)**  
- **Power BI Desktop (Power Query + DAX)**  
- **Workbench / phpMyAdmin**  
- **Modelagem Dimensional (Star Schema)**  

---

## 📂 Estrutura do Repositório
```
📁 ProjectDIO_PowerBI_Professor/
 ┣ 📊 powerbi_dashboard.pbix # Relatório Power BI
 ┗ 📘 README.md             # Documentação do projeto
```

---

## 👨‍💻 Autor
**Arthur Gonçalves**  
Estudante de Análise e Desenvolvimento de Sistemas – Estácio  
Projeto desenvolvido como parte dos estudos de **Big Data e Business Intelligence**  

📎 [LinkedIn](https://www.linkedin.com/in/arthur-gonçalves-3957a4233/) • [GitHub](https://github.com/Arthyxx)

