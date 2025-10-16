# Log de Prompts e Respostas

## Passo 1: Geração Base

- **Pessoa Responsável: Raphaell Reiff
- **LLM Usado como Ferramenta:** Google Gemini
- **Data/Hora:** 15 de outubro de 2025, 19:51

---

### **Prompt 1: Definição curta**

- **Prompt Usado:** `Explique, em até 4 linhas, a diferença entre elementos block-level e inline-level, com 2 exemplos reais de cada e quando usar DIV e SPAN.`
- **Resumo da Resposta:** O LLM gerou uma explicação concisa e precisa, diferenciando `block` (ocupa toda a largura, quebra linha) de `inline` (ocupa espaço necessário, flui com o texto). Citou `<div>`/`<p>` e `<span>`/`<a>` como exemplos e resumiu o uso de `<div>` para estrutura e `<span>` para estilização de texto.

---

### **Prompt 2: MVP (base)**

- **Prompt Usado:** `Gere uma página mínima sobre “DIV x SPAN”: 3 cartões organizados com DIV (block) e textos/ícones com SPAN (inline). Use HTML semântico, CSS externo e comentários no código. Sem frameworks.`
- **Resumo da Resposta:** O LLM criou um arquivo `index.html` com estrutura semântica (`<header>`, `<main>`, `<section>`, `<div>`) e um `styles.css` externo. O código gerado é limpo, bem comentado, e demonstra claramente o comportamento de empilhamento das `<div>`s e o fluxo em linha dos `<span>`s.

---

### **Prompt 3: Box Model visível**

- **Prompt Usado:** `Ajuste o CSS para evidenciar content/padding/border/margin com cores e bordas. Explique em 3 linhas como cada camada afeta o layout.`
- **Resumo da Resposta:** O LLM modificou o `styles.css` aplicando cores, bordas e margens para visualizar o Box Model. Forneceu também uma explicação textual curta e clara, descrevendo o papel de cada uma das quatro camadas (content, padding, border, margin).


## Passo 2: Replicação e Melhoria

- **Pessoa Responsável:** Julyanne Lauriano Genevain
- **LLM Usado como Ferramenta:** Copilot
- **Data/Hora:** 16/10/2025 - 17h:18

---

### **Prompt 4: Experimento `inline-para-block`**

- **Prompt Usado:** `Crie um único arquivo HTML. Nele, demonstre como um elemento <span> (inline) pode ser forçado a se comportar como um elemento de bloco. Crie dois <span>s com textos de exemplo. O primeiro deve ter o comportamento padrão. O segundo deve ser modificado com CSS (display: block) para que ele tenha largura (width), altura (height) e margem vertical definidas, quebrando a linha. Use cores e bordas para a diferença ficar óbvia e comente o código CSS.`
- **Resumo da Resposta:** O LLM gerou um HTML com dois spans, onde o segundo, estilizado com 'display: block', se comportava como uma caixa, validando o objetivo do experimento.

---

### **Prompt 5: Experimento `comparativo.html`**

- **Prompt Usado:** `Crie um único arquivo HTML chamado comparativo.html. O objetivo é comparar visualmente o comportamento de div e span. Use Flexbox para criar um layout principal com duas colunas lado a lado. Na coluna da esquerda, coloque três elementos <div>. Na coluna da direita, coloque um parágrafo com três elementos <span>. Estilize tudo para deixar a diferença clara e adicione comentários no CSS.`
- **Resumo da Resposta:** O LLM criou corretamente um layout com duas colunas usando Flexbox. A coluna da esquerda mostrou os DIVs empilhados e a da direita mostrou os SPANs em linha, conforme solicitado.