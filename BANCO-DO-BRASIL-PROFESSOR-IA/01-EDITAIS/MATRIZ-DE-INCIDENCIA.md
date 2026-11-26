# MATRIZ DE INCIDÊNCIA — AGENTE DE TECNOLOGIA

> Base real: análise questão a questão da **Prova de Agente de Tecnologia — Microrregião 158-TI — 23/04/2023** (arquivo local verificado, gabarito oficial baixado). A análise da Prova A de Agente Comercial está preservada ao fim (referência de estilo da banca).

## Distribuição real da prova 2023

| Bloco | Disciplina | Questões | Pontos | % do total |
|---|---|---|---|---|
| Básicos | Língua Portuguesa | 1–10 | 15,0 | 15% |
| Básicos | Língua Inglesa | 11–15 | 5,0 | 5% |
| Básicos | Matemática | 16–20 | 7,5 | 7,5% |
| Básicos | Atualidades do Mercado Financeiro | 21–25 | 5,0 | 5% |
| Específicos | Probabilidade e Estatística | 26–30 | 7,5 | 7,5% |
| Específicos | Conhecimentos Bancários | 31–35 | 7,5 | 7,5% |
| Específicos | **Tecnologia da Informação** | **36–70** | **52,5** | **52,5%** |

**TI sozinha vale mais que todas as outras disciplinas somadas.**

## Prova 2023 — mapa de assuntos por questão

### Probabilidade e Estatística (Q26–Q30)
| Q | Assunto |
|---|---|
| 26 | Distribuição normal — desvio padrão a partir de percentis |
| 27 | Distribuição amostral das médias — variância amostral |
| 28 | Probabilidade — permutações caóticas (derangement) |
| 29 | Média ponderada — tempo médio de espera |
| 30 | Teorema de Bayes / probabilidade condicional |

### Conhecimentos Bancários (Q31–Q35)
| Q | Assunto |
|---|---|
| 31 | Taxa de juros real ex-ante / Selic |
| 32 | Mercado de câmbio — operações com divisas |
| 33 | Paridade de juros a descoberto — risco-país, fluxo de capitais |
| 34 | Resultado primário × nominal — déficit/superávit fiscal |
| 35 | Sigilo bancário — LC 105/2001, instituições abrangidas |

### Tecnologia da Informação (Q36–Q70)
| Q | Assunto | Bloco |
|---|---|---|
| 36 | Python scikit-learn — regressão linear (código) | Python/ML |
| 37 | Swift — interpolação de string | Mobile |
| 38 | Java — implements de interface | Java/OO |
| 39 | Hierarquia dados → informação → conhecimento (ML) | ML |
| 40 | TypeScript — saída de `map` | TypeScript |
| 41 | PLN — tokenização / análise de sentimentos | ML/PLN |
| 42 | Aprendizado não supervisionado — clustering | ML |
| 43 | Big Data — Vs (além de volume) | Big Data |
| 44 | Preparação de dados — redução de dimensionalidade | Big Data |
| 45 | Python Pandas — seleção de colunas | Python |
| 46 | Android API 30 — módulo autônomo de tela (Activity) | Mobile |
| 47 | React Native 0.59 — hook `useState` | Mobile |
| 48 | Android/Java — `TextView.setText` | Mobile |
| 49 | Ansible — playbook (plays em YAML) | Ferramentas |
| 50 | Kotlin — interoperabilidade com Java | Mobile |
| 51 | NumPy — `transpose`, `dot`, `sum` (saída de código) | Python |
| 52 | NoSQL — modelo de documentos | BD |
| 53 | SQL — SELECT com junção/negação | BD/SQL |
| 54 | Desempenho de BD — índices | BD |
| 55 | SQL — COUNT com junção implícita | BD/SQL |
| 56 | SQL — produto cartesiano | BD/SQL |
| 57 | SGBD — funcionalidades | BD |
| 58 | SQL — SELECT com FK/WHERE | BD/SQL |
| 59 | NoSQL — banco orientado a grafos | BD |
| 60 | TypeScript — tipagem estática (erro de atribuição) | TypeScript |
| 61 | NumPy `np.where` — classificação | Python |
| 62 | Big Data — análise de outliers | Big Data |
| 63 | Java — busca binária (rastreamento) | Algoritmos |
| 64 | Java OO — herança, polimorfismo, static | Java/OO |
| 65 | Java OO — construtores, escopo (rastreamento) | Java/OO |
| 66 | Pilhas — simulação de algoritmo | Estruturas |
| 67 | Árvore binária — percurso pré-ordem | Estruturas |
| 68 | Modelo E-R — cardinalidade/instância de relação | BD |
| 69 | E-R → tabelas relacionais (CREATE TABLE, chaves) | BD |
| 70 | Java — manipulação de strings (rastreamento) | Java/OO |

### Consolidação por bloco dentro de TI (35 questões)
| Bloco | Questões | Peso em TI |
|---|---|---|
| Banco de dados (SQL, NoSQL, E-R, SGBD, índices) | 52–59, 68–69 ≈ **10** | ~29% |
| Java / OO (inclui rastreamento de código) | 38, 48, 63–66, 70 ≈ **7** | ~20% |
| ML / PLN / Big Data | 39, 41–44, 62 ≈ **6** | ~17% |
| Python + bibliotecas (Pandas, NumPy, sklearn) | 36, 45, 51, 61 ≈ **4** | ~11% |
| Mobile (Swift, Kotlin, Android, React Native) | 37, 46–48, 50 ≈ **5** | ~14% |
| TypeScript | 40, 60 = **2** | ~6% |
| Ansible | 49 = **1** | ~3% |

## Síntese estratégica
1. **Banco de dados é o coração da prova** — SQL puro, junções, produto cartesiano, FK, índices, NoSQL (documentos, grafos), E-R. ~10 questões.
2. **Java domina a parte de código** — leitura de código e previsão de saída é o padrão Cesgranrio, não "o que é X".
3. **Python exige sintaxe real de bibliotecas** — sklearn `LinearRegression().fit()`, Pandas `df[['x','y']]`, NumPy `dot/where`.
4. **ML/BD é conceitual** — clustering, tokenização, Vs do Big Data, outliers.
5. **Mobile é pulverizado** — 5 questões em 5 tecnologias diferentes (Swift, Kotlin, Android, React Native); estudo de "cartilha" por item do edital.
6. A prova **não poupou nada do edital**: Ansible (1 item do edital) caiu. Não pular tópicos.

## Referência de estilo — Agente Comercial, Prova A/2023 (Básicos são iguais)
- Português: ~70% interpretação de texto (coesão, reescrita, semântica, vírgula) + crase/concordância/colocação.
- Inglês: 1 texto longo, 5 questões de compreensão.
- Matemática: sequência em tabela, sistema linear contextualizado, combinatória.
- Atualidades: bancos na era digital, funções da moeda, PIX (regras operacionais), blockchain (pools), shadow banking (CVM).

## Pendências
- [ ] Incidência da prova de 2021 (Agente de Tecnologia) quando obtida
- [ ] Análise cruzada 2021 × 2023
