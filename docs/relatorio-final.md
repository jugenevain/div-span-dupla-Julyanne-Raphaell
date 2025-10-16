# Relatório Final – Dupla Raphaell Reiff & Julyanne Lauriano Genevain

## O que aprendemos
- A principal diferença visual e estrutural entre `<div>` (block), que sempre quebra a linha e ocupa a largura total, e `<span>` (inline), que flui com o texto.
- Como a propriedade `display: inline-block` funciona como uma solução híbrida, permitindo que um elemento permaneça na linha mas aceite dimensões como `width` e `height`.
- A importância de seletores CSS corretos e como um simples erro de digitação pode impedir a aplicação de estilos a um elemento.
- A utilidade prática dos LLMs para acelerar o desenvolvimento, gerar código base, criar cenários de teste e, principalmente, para depurar e explicar erros de forma didática.

## Diferenças entre LLMs

### Google Gemini (LLM #1)
- **Forte na Estruturação:** Excelente para criar a base de um projeto, com separação correta de arquivos (`.html`/`.css`) e uso de código semântico desde o início.
- **Foco no Didatismo:** Gerou comentários muito claros no CSS para explicar visualmente o Box Model, o que foi ótimo para o aprendizado inicial.

### Copilot (LLM #2)
- **Especialista em Depuração:** Sua capacidade de analisar o `codigo-com-bugs.html`, identificar todos os 4 problemas e fornecer a versão corrigida com explicações foi o ponto alto.
- **Ágil para Experimentação:** Mostrou-se muito eficiente na criação de arquivos únicos para testar conceitos específicos, como o `inline-para-block` e o layout com Flexbox.

## Erros comuns e correções

1. **Aplicar `width` em um elemento `inline`**
    - **Antes:** Um `<span>` com `width: 400px` no CSS não tinha seu tamanho alterado.
    - **Depois:** Ao adicionar `display: inline-block;`, o `<span>` passou a respeitar a largura definida.

2. **Seletor de CSS incorreto**
    - **Antes:** O estilo era definido para a classe `.caixa-bloka`, mas no HTML o elemento usava a classe `.caixa-bloco`.
    - **Depois:** O nome da classe no CSS foi corrigido para `.caixa-bloco`, e o estilo foi aplicado corretamente.

## Prints/links

- **Link para a base do projeto:** `../01-base/index.html`
- **Link para o comparativo visual:** `../02-experimentos/comparativo.html` (arquivo não presente no ZIP, mas criado pela Pessoa B).
- **Link para o código com bugs:** `../03-bugs-e-correcoes/codigo-com-bugs.html`
- **Link para o código corrigido:** `../03-bugs-e-correcoes/correcoes.html`

### Prints: Antes e Depois da Correção

Aqui está a prova visual do processo de depuração. Usamos um LLM para analisar uma página com erros intencionais de CSS e corrigi-la.

#### Antes: Página com Bugs

A imagem abaixo mostra o layout quebrado, com elementos fora de posição e estilos não aplicados, conforme o arquivo `codigo-com-bugs.html`.

![Tela da página com bugs visíveis](prints/paginacombug.png)

#### Depois: Página Corrigida pelo LLM

Após o prompt de correção, o LLM ajustou o CSS, e a página passou a ser renderizada corretamente, como visto no arquivo `correcoes.html`.

![Tela da página corrigida pelo LLM](prints/paginacorrigida.png)