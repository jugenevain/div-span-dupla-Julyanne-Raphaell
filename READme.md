# Trabalho: Diferenças entre Block-level e Inline-level (DIV vs. SPAN)

Este projeto demonstra as diferenças fundamentais entre elementos de bloco (`block-level`) e elementos em linha (`inline-level`) em HTML e CSS. O trabalho foi desenvolvido em dupla, utilizando LLMs como ferramentas de par-programação, geração de código e depuração, conforme proposto.

---

## 👥 Dupla

-   **Pessoa A:** Raphaell Reiff
-   **Pessoa B:** Julyanne Lauriano Genevain

---

## 🤖 Ferramentas (LLMs) Utilizadas

-   **LLM #1:** Google Gemini (utilizado pela Pessoa A na geração base).
-   **LLM #2:** Copilot (utilizado pela Pessoa B na replicação e experimentos).

---

## 📁 Estrutura do Projeto

O repositório está organizado da seguinte forma:

-   **/01-base/**: Contém a página HTML e CSS inicial gerada pelo LLM #1.
-   **/02-experimentos/**: Contém arquivos HTML que demonstram conceitos específicos, como a alteração da propriedade `display`.
-   **/03-bugs-e-correcoes/**: Contém uma página com erros intencionais (`codigo-com-bugs.html`) e a versão corrigida por um LLM (`correcoes.html`).
-   **/docs/**: Contém toda a documentação do processo, incluindo o log de prompts, a tabela comparativa de LLMs e o relatório final.

---

## 🚀 Como Executar

Para visualizar os exemplos, basta clonar o repositório e abrir os arquivos `.html` diretamente em um navegador web (Google Chrome, Firefox, etc.). Não há necessidade de instalar dependências.

---

## 📋 Divisão de Tarefas (Roteiro Assíncrono)

O trabalho seguiu o roteiro de 4 passos proposto:

### Passo 1: Geração Base (Pessoa A)
Raphaell (Pessoa A) utilizou o Google Gemini para gerar a estrutura inicial do projeto (`/01-base/`) a partir dos prompts documentados em `docs/prompt-log.md`.

### Passo 2: Replicação e Melhoria (Pessoa B)
Julyanne Lauriano Genevain (Pessoa B) replicou os prompts iniciais no Copilot para comparação e gerou os arquivos da pasta `/02-experimentos/` para aprofundar nos conceitos. As análises comparativas foram iniciadas em `docs/comparativo-llms.md`.

### Passo 3: Depuração de Código com LLM (Pessoa B)
Nesta etapa, foi criado um arquivo HTML (`codigo-com-bugs.html`) com 4 erros intencionais de CSS. O LLM Copilot foi utilizado para analisar e corrigir o código. O modelo conseguiu identificar e consertar todos os 4 problemas corretamente na primeira tentativa. O resultado final, com as correções e comentários explicativos, foi salvo no arquivo `correcoes.html`.

### Passo 4: Fechamento (Dupla)
A etapa final consistiu em preencher o `docs/relatorio-final.md` com as conclusões do projeto, finalizar a tabela comparativa e revisar este `README.md`. Com isso, o projeto foi concluído.