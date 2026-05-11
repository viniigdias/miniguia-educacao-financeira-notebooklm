# 📒 Miniguia de Estudos: Educação Financeira Pessoal com NotebookLM

> **Desafio de Projeto — DIO | Bootcamp IA & Ferramentas de Aprendizagem Ativa**  
> Uso da Inteligência Artificial como ferramenta de curadoria, síntese e revisão de conhecimento.

---

## 📌 Sumário

1. [Contexto e Objetivos](#1-contexto-e-objetivos)
2. [Curadoria de Fontes](#2-curadoria-de-fontes)
3. [Engenharia de Prompts e Cicatrizes](#3-engenharia-de-prompts-e-cicatrizes)
4. [Miniguia de Estudo — Entrega Final](#4-miniguia-de-estudo--entrega-final)
   - 4.1 [Resumos Estruturados](#41-resumos-estruturados)
   - 4.2 [Glossário de Conceitos](#42-glossário-de-conceitos)
   - 4.3 [Prompts Reutilizáveis](#43-prompts-reutilizáveis)
5. [Reflexões Finais](#5-reflexões-finais)

---

## 1. Contexto e Objetivos

### Por que Educação Financeira Pessoal?

A maioria dos brasileiros não aprende sobre finanças na escola. Segundo dados do Banco Mundial, o Brasil ocupa posições baixas nos rankings globais de alfabetização financeira — o que se reflete em altos índices de endividamento, falta de reserva de emergência e dependência exclusiva da Previdência Social para aposentadoria.

Este caderno temático foi criado para preencher essa lacuna de forma prática, usando o **NotebookLM** como ferramenta de leitura ativa, síntese e geração de perguntas para consolidar o aprendizado.

### 🎯 Objetivos de Estudo

| # | Objetivo | Indicador de Conclusão |
|---|----------|----------------------|
| 1 | Compreender os fundamentos do orçamento pessoal | Conseguir montar um orçamento próprio usando o método 50-30-20 |
| 2 | Entender o conceito e a importância da reserva de emergência | Calcular o valor ideal da minha reserva |
| 3 | Conhecer os principais tipos de investimento para iniciantes | Diferenciar Tesouro Direto, CDB, LCI e fundos de investimento |
| 4 | Aprender sobre juros compostos e sua aplicação | Simular crescimento de patrimônio ao longo do tempo |
| 5 | Desenvolver mentalidade financeira de longo prazo | Entender o conceito de independência financeira (FIRE) |

---

## 2. Curadoria de Fontes

Foram selecionadas **5 fontes abertas e gratuitas**, todas disponíveis publicamente e em português, com foco em iniciantes.

---

### 📄 Fonte 1 — Série "Vida e Dinheiro" (Banco Central do Brasil)

- **Tipo:** PDF oficial  
- **Origem:** Banco Central do Brasil — Programa de Educação Financeira  
- **Link:** [https://www.bcb.gov.br/pre/pef/port/serie_vida_e_dinheiro.pdf](https://www.bcb.gov.br/pre/pef/port/serie_vida_e_dinheiro.pdf)  
- **Por que escolhi:** É material governamental, gratuito, escrito em linguagem acessível. Cobre planejamento financeiro, crédito, poupança e investimentos do ponto de vista do cidadão brasileiro.

---

### 📄 Fonte 2 — "Caderno de Educação Financeira: Gestão de Finanças Pessoais" (Banco Central)

- **Tipo:** PDF  
- **Origem:** Banco Central do Brasil  
- **Link:** [https://www.bcb.gov.br/content/cidadaniafinanceira/documentos_cidadania/Cuidando_do_seu_dinheiro_Gestao_de_Financas_Pessoais/caderno_cidadania_financeira.pdf](https://www.bcb.gov.br/content/cidadaniafinanceira/documentos_cidadania/Cuidando_do_seu_dinheiro_Gestao_de_Financas_Pessoais/caderno_cidadania_financeira.pdf)  
- **Por que escolhi:** Material denso e completo sobre diagnóstico financeiro, fluxo de caixa, dívidas e planejamento de metas. Excelente para estruturar a base conceitual.

---

### 📄 Fonte 3 — Guia do Investidor Iniciante (Comissão de Valores Mobiliários — CVM)

- **Tipo:** PDF  
- **Origem:** CVM — Comissão de Valores Mobiliários (órgão regulador oficial)  
- **Link:** [https://www.investidor.gov.br/publicacao/GuiaInvestidor/Guia_do_Investidor.pdf](https://www.investidor.gov.br/publicacao/GuiaInvestidor/Guia_do_Investidor.pdf)  
- **Por que escolhi:** Publicação oficial da CVM voltada para quem está começando no mundo dos investimentos. Explica risco, liquidez, rentabilidade e os principais produtos do mercado.

---

### 📄 Fonte 4 — "10 Passos para a Aposentadoria Financeira" (Tesouro Nacional)

- **Tipo:** Artigo/PDF  
- **Origem:** Portal do Tesouro Direto  
- **Link:** [https://www.tesourodireto.com.br/conheca/quero-aprender.htm](https://www.tesourodireto.com.br/conheca/quero-aprender.htm)  
- **Por que escolhi:** Foco no investimento em renda fixa pelo Tesouro Direto, com exemplos práticos, simulações e passo a passo para o pequeno investidor.

---

### 📄 Fonte 5 — "Finanças Pessoais: O Que Você Precisa Saber" (Nuclea / B3 Educação)

- **Tipo:** Texto/Artigo aberto  
- **Origem:** B3 Educação  
- **Link:** [https://educacaofinanceira.com.br/](https://educacaofinanceira.com.br/)  
- **Por que escolhi:** Portal educacional da B3 com artigos práticos, calculadoras e guias sobre orçamento, dívidas, crédito e investimentos — ideal para complementar os PDFs mais densos.

---

## 3. Engenharia de Prompts e Cicatrizes

Esta seção documenta **como** as perguntas foram elaboradas no NotebookLM, as variações testadas, os resultados obtidos e as dificuldades encontradas.

---

### 🔬 Experimento 1 — Pergunta sobre Orçamento Pessoal

**Prompt v1 (genérico — resultado fraco):**
```
O que é orçamento pessoal?
```
> ❌ **Problema:** A resposta foi muito superficial, listando apenas a definição sem relacionar com as fontes carregadas ou com exemplos práticos.

**Prompt v2 (com contexto e pedido de método):**
```
Com base nos materiais do Banco Central carregados, explique o conceito de orçamento pessoal
e descreva o método 50-30-20, indicando em quais documentos esse método é mencionado.
```
> ✅ **Resultado:** O NotebookLM localizou a referência ao método nos documentos e gerou uma explicação com citações diretas dos PDFs do Banco Central. Apresentou a divisão: 50% para necessidades, 30% para desejos e 20% para poupança/investimentos.

**Aprendizado (cicatriz):** Prompts vagos produzem respostas genéricas. Sempre especifique **qual fonte** consultar e **qual formato** de resposta você espera.

---

### 🔬 Experimento 2 — Pergunta sobre Reserva de Emergência

**Prompt v1:**
```
Por que preciso de reserva de emergência?
```
> ❌ **Problema:** Resposta didática mas sem ancoragem nos documentos. Parecia gerada "de cabeça" sem consultar as fontes.

**Prompt v2 (pedindo cálculo e referência):**
```
Segundo os materiais da CVM e do Banco Central, como calcular o valor ideal de uma
reserva de emergência? Dê um exemplo numérico para uma pessoa com renda de R$ 3.000,00 mensais.
```
> ✅ **Resultado:** O NotebookLM cruzou as duas fontes e apresentou: reserva ideal = 3 a 6 meses de despesas fixas. Para o exemplo dado, entre R$ 9.000 e R$ 18.000. Citou a página do caderno do Banco Central.

**Aprendizado (cicatriz):** Pedir **exemplos numéricos** aumenta muito a qualidade e a utilidade prática da resposta.

---

### 🔬 Experimento 3 — Comparação entre Tipos de Investimento

**Prompt v1:**
```
Quais são os melhores investimentos para iniciantes?
```
> ❌ **Problema:** A pergunta "melhores" é subjetiva — a IA não conseguiu responder com precisão e trouxe uma lista genérica sem contexto.

**Prompt v2 (comparativo com critérios):**
```
Compare Tesouro Direto, CDB e LCI em termos de liquidez, risco e rentabilidade,
usando o Guia do Investidor da CVM como referência principal.
```
> ✅ **Resultado:** Tabela comparativa clara com as três dimensões, com referência explícita às páginas do guia da CVM. Notei que o NotebookLM destacou que LCI tem isenção de IR para pessoa física — detalhe que eu não teria lembrado.

**Prompt v3 (aprofundamento):**
```
Para um investidor com perfil conservador, horizonte de 2 anos e R$ 500 disponíveis por mês,
qual sequência de produtos seria recomendada pelas fontes carregadas?
```
> ✅ **Resultado melhorado:** Sequência: (1) Reserva de emergência em Tesouro Selic ou CDB com liquidez diária → (2) CDB de médio prazo → (3) LCI/LCA para diversificação com benefício fiscal. Altamente útil e prático.

---

### 🔬 Experimento 4 — Juros Compostos

**Prompt:**
```
Explique o conceito de juros compostos com uma analogia simples e mostre
como eles funcionam em um investimento de R$ 1.000 com rendimento de 1% ao mês por 12 meses.
```
> ✅ **Resultado:** A analogia da "bola de neve" foi usada com uma tabela mostrando o crescimento mês a mês. Valor final: ~R$ 1.126,83. Mencionou o conceito de "tempo no mercado" vs "timing de mercado".

**Cicatriz:** O NotebookLM não realiza cálculos automaticamente — ele descreve como seria o cálculo. Para simulações precisas, use uma calculadora financeira separada.

---

### 🔬 Experimento 5 — Dificuldade com Perguntas Muito Abertas

**Prompt problemático:**
```
Me ensine tudo sobre finanças pessoais.
```
> ❌ **Problema:** Resposta enorme, desorganizada, sem foco. O NotebookLM tentou cobrir tudo e acabou cobrindo nada bem.

**Solução encontrada:** Fragmentar o estudo em tópicos específicos e fazer uma pergunta por sessão. Usar o NotebookLM como um "professor Socrático" — fazendo perguntas pontuais e pedindo para ele elaborar sobre pontos específicos.

---

## 4. Miniguia de Estudo — Entrega Final

---

### 4.1 Resumos Estruturados

#### 🏦 Módulo 1 — Fundamentos do Orçamento Pessoal

O orçamento pessoal é o mapeamento de todas as receitas e despesas de um período, geralmente mensal. Sua principal função é revelar para onde o dinheiro vai — pois a maioria das pessoas superestima suas economias e subestima seus gastos.

**Método 50-30-20:**
- **50%** da renda líquida → Necessidades (moradia, alimentação, transporte, saúde)
- **30%** da renda líquida → Desejos (lazer, restaurantes, assinaturas)
- **20%** da renda líquida → Poupança e Investimentos

**Passos práticos:**
1. Listar todas as fontes de renda (salário, freelas, aluguéis)
2. Categorizar todos os gastos dos últimos 3 meses
3. Identificar "vazamentos" — pequenos gastos recorrentes invisíveis
4. Definir metas financeiras e alocar o 20% estrategicamente

---

#### 🛡️ Módulo 2 — Reserva de Emergência

A reserva de emergência é o alicerce de qualquer planejamento financeiro. Sem ela, qualquer imprevisto (demissão, doença, carro quebrado) se transforma em dívida.

**Quanto guardar:**
- Empregado CLT com estabilidade: **3 a 4 meses** de despesas fixas
- Autônomo, freelancer ou empresário: **6 a 12 meses** de despesas fixas

**Onde guardar:**
- Prioridade: **liquidez diária** (resgate em 24h ou menos)
- Opções recomendadas: Tesouro Selic, CDB com liquidez diária, conta remunerada
- ❌ Não usar para a reserva: poupança tradicional (rendimento abaixo da inflação), fundos com carência, ações

**Regra de ouro:** A reserva de emergência não é investimento — é seguro. Não busque rentabilidade nela, busque liquidez e segurança.

---

#### 📈 Módulo 3 — Introdução aos Investimentos

**Triângulo do investimento:**  
Todo investimento envolve três variáveis que nunca coexistem plenamente:
- **Segurança** (baixo risco de perda)
- **Liquidez** (facilidade de resgatar)
- **Rentabilidade** (quanto rende)

> *"Investimento com alta segurança + alta liquidez + alta rentabilidade ao mesmo tempo não existe."*

**Principais produtos para iniciantes:**

| Produto | Risco | Liquidez | IR? | Observação |
|---------|-------|----------|-----|------------|
| Tesouro Selic | Muito baixo | Alta (D+1) | Sim | Ideal para reserva de emergência |
| CDB | Baixo | Variável | Sim | Protegido pelo FGC até R$ 250k |
| LCI / LCA | Baixo | Média | **Não** | Isenção de IR para PF |
| Fundo DI | Muito baixo | Alta | Sim | Cobrado come-cotas |
| Ações | Alto | Alta | Sim | Somente após reserva constituída |

---

#### ⏳ Módulo 4 — Juros Compostos: O Oitavo Maravilha

Juros compostos são juros que incidem sobre o capital **mais os juros já acumulados**. Com o tempo, o crescimento se torna exponencial — não linear.

**Fórmula:** `M = C × (1 + i)^n`
- M = montante final
- C = capital inicial
- i = taxa de juros por período
- n = número de períodos

**Simulação prática:**

| Cenário | Capital Inicial | Aporte Mensal | Taxa | Prazo | Resultado |
|---------|----------------|---------------|------|-------|-----------|
| Conservador | R$ 0 | R$ 300/mês | 0,8%/mês | 10 anos | ~R$ 55.000 |
| Moderado | R$ 1.000 | R$ 500/mês | 1%/mês | 10 anos | ~R$ 115.000 |
| Agressivo | R$ 5.000 | R$ 1.000/mês | 1,2%/mês | 20 anos | ~R$ 1.200.000 |

**Lição:** O tempo é o ingrediente mais poderoso. Começar com pouco, cedo, supera começar com muito, tarde.

---

#### 🔥 Módulo 5 — Mentalidade de Longo Prazo e Independência Financeira

**Independência Financeira (IF)** é o ponto em que seus investimentos rendem o suficiente para cobrir seus gastos sem precisar trabalhar.

**Regra dos 4% (Rule of 4%):** Para se aposentar, acumule um patrimônio equivalente a 25× suas despesas anuais. Com 4% de retirada anual, o patrimônio tende a durar indefinidamente.

**Exemplo:** Despesas mensais de R$ 5.000 → Despesas anuais = R$ 60.000 → Patrimônio necessário = R$ 1.500.000

**Hábitos de quem constrói riqueza:**
1. Paga a si mesmo primeiro (investe antes de gastar)
2. Aumenta renda antes de aumentar estilo de vida
3. Evita dívidas com juros altos (cartão rotativo, cheque especial)
4. Investe regularmente, independente do cenário de mercado
5. Aprende continuamente sobre finanças

---

### 4.2 Glossário de Conceitos

| Termo | Definição |
|-------|-----------|
| **Ativo** | Algo que coloca dinheiro no seu bolso (imóvel alugado, ação, título) |
| **Passivo** | Algo que tira dinheiro do seu bolso (carro, dívida, cartão de crédito) |
| **Liquidez** | Facilidade e velocidade de converter um ativo em dinheiro sem perda |
| **Rentabilidade** | Quanto um investimento rendeu em determinado período |
| **Risco** | Probabilidade de perda total ou parcial do capital investido |
| **CDI** | Taxa de referência dos empréstimos entre bancos; base para calcular rendimentos de renda fixa |
| **Selic** | Taxa básica de juros da economia brasileira, definida pelo Banco Central |
| **IPCA** | Índice de Preços ao Consumidor Amplo; mede a inflação oficial do Brasil |
| **FGC** | Fundo Garantidor de Créditos; garante depósitos bancários até R$ 250.000 por instituição |
| **Tesouro Direto** | Programa do governo para venda de títulos públicos a pessoas físicas pela internet |
| **CDB** | Certificado de Depósito Bancário; empréstimo do investidor ao banco com rendimento acordado |
| **LCI / LCA** | Letras de Crédito Imobiliário/Agronegócio; isentas de IR para pessoa física |
| **Diversificação** | Estratégia de distribuir investimentos em diferentes ativos para reduzir risco |
| **Juros Compostos** | Juros calculados sobre o capital mais os juros já acumulados (crescimento exponencial) |
| **Aporte** | Valor investido periodicamente (mensal, trimestral, etc.) |
| **Reserva de Emergência** | Recurso guardado para imprevistos, com alta liquidez |
| **Patrimônio Líquido** | Total de ativos menos total de passivos (dívidas) |
| **Independência Financeira** | Condição em que rendimentos passivos cobrem todas as despesas de vida |
| **FIRE** | *Financial Independence, Retire Early* — movimento de aposentadoria antecipada por acúmulo acelerado |
| **Orçamento** | Planejamento das receitas e despesas de um período futuro |
| **Fluxo de Caixa** | Registro de entradas e saídas de dinheiro em determinado período |

---

### 4.3 Prompts Reutilizáveis

Esta seção reúne os prompts mais eficazes testados durante o projeto, organizados por finalidade. Use-os em futuras revisões no NotebookLM ou em qualquer IA de linguagem.

---

#### 🔄 Prompts de Revisão e Síntese

```
Resuma os principais conceitos sobre [TÓPICO] presentes nos materiais carregados,
organizando em: (1) Conceito central, (2) Por que importa, (3) Como aplicar na prática.
```

```
Crie um resumo em formato de bullet points com os 5 pontos mais importantes
sobre [TÓPICO] que um iniciante precisa saber.
```

```
Compare [CONCEITO A] e [CONCEITO B] em uma tabela com as colunas:
definição, vantagens, desvantagens e quando usar cada um.
```

---

#### 🧪 Prompts de Aprofundamento

```
Explique [CONCEITO] como se eu tivesse 16 anos e nunca tivesse ouvido sobre finanças.
Use uma analogia do cotidiano.
```

```
Quais são os erros mais comuns que iniciantes cometem em [ÁREA], segundo os materiais?
Como evitá-los?
```

```
Para uma pessoa com renda de R$ [VALOR], despesas de R$ [VALOR] e objetivo de [META],
qual seria o plano de ação recomendado pelos materiais carregados?
```

---

#### 📝 Prompts de Avaliação e Autoconhecimento

```
Gere 5 perguntas de revisão sobre [TÓPICO] com nível crescente de dificuldade
(básico → intermediário → avançado). Depois, apresente as respostas corretas.
```

```
Crie um quiz de 10 perguntas de múltipla escolha sobre [MÓDULO] com gabarito comentado.
```

```
Liste os pré-requisitos de conhecimento para entender [CONCEITO AVANÇADO]
e indique em quais documentos posso encontrar cada um desses pré-requisitos.
```

---

#### 🗂️ Prompts de Organização do Conhecimento

```
Crie um mapa mental em formato de texto sobre [TÓPICO], com tópico central,
3 a 5 subtópicos e pelo menos 2 detalhes por subtópico.
```

```
Quais termos técnicos aparecem neste material que precisam ser definidos para
um leitor iniciante? Crie um glossário ordenado alfabeticamente.
```

```
Identifique as contradições ou divergências entre os diferentes materiais carregados
sobre o tema [TÓPICO]. Como reconciliá-las?
```

---

## 5. Reflexões Finais

### O que funcionou bem

- Usar o NotebookLM como **interlocutor ativo** (não como buscador passivo) foi a grande virada. Perguntar "por que" e "como aplicar" produziu respostas muito melhores do que "o que é".
- Carregar **fontes oficiais e complementares** (Banco Central + CVM + B3) permitiu cruzamento de informações e validação cruzada.
- Pedir **exemplos numéricos** sempre tornou o conteúdo mais concreto e memorável.

### O que pode melhorar

- O NotebookLM **não realiza cálculos** — para simulações financeiras, usar planilhas ou calculadoras dedicadas.
- Prompts muito longos ou com múltiplas perguntas simultâneas tendem a gerar respostas superficiais. **Uma pergunta por vez** é mais eficaz.
- Quanto mais específico o contexto pessoal dado no prompt (renda, objetivos, prazo), mais útil e personalizada a resposta.

### Próximos passos de estudo

- [ ] Estudar Imposto de Renda sobre investimentos
- [ ] Aprofundar em ações e fundos imobiliários (FIIs)
- [ ] Entender análise fundamentalista básica
- [ ] Simular cenários de aposentadoria com diferentes aportes

---

<div align="center">

**Projeto desenvolvido como parte do Bootcamp DIO**  
*Educação Financeira + IA = Aprendizagem que transforma*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Conectar-blue?style=flat&logo=linkedin)](https://linkedin.com)
[![GitHub](https://img.shields.io/badge/GitHub-Portfólio-black?style=flat&logo=github)](https://github.com)

</div>
