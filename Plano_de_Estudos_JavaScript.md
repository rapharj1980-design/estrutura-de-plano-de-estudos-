# Plano de Estudos --- Alfabetização em JavaScript

**Objetivo:** consolidar a lógica e a escrita de JavaScript, aprender a
integrar JavaScript com HTML e, posteriormente, trabalhar com dados e
banco de dados em projetos práticos.

**Metodologia:** aulas curtas, progressivas e práticas. O aluno tenta
resolver os exercícios antes de receber a solução. O professor corrige,
explica o raciocínio e só avança quando houver domínio suficiente do
tópico.

------------------------------------------------------------------------

## 1. Ponto de partida --- diagnóstico inicial

O diagnóstico foi realizado por meio de perguntas curtas de
interpretação de código.

### Conteúdos demonstrados

  -----------------------------------------------------------------------
  Conteúdo                            Resultado observado
  ----------------------------------- -----------------------------------
  Variáveis e atribuição              Reconhece o uso básico

  Tipos de dados                      Compreende diferenças iniciais
                                      entre texto, números e booleanos

  Operadores aritméticos e comparação Boa interpretação em exemplos

  `if`, `else if` e `else`            Interpreta condições simples

  `&&` e `||`                         Compreende a lógica básica

  Funções, parâmetros e `return`      Interpreta exemplos simples

  Arrays e índices                    Identifica elementos e índices

  `length` e `push()`                 Reconhece o uso básico

  Objetos e propriedades              Acessa propriedades com notação de
                                      ponto

  Métodos de string                   Reconhece `toUpperCase()`

  Laço `for`                          Entendeu a sequência após
                                      explicação guiada; precisa praticar
                                      de forma independente

  DOM e `textContent`                 Interpreta alteração de texto em
                                      elemento HTML

  Eventos `click` e                   Interpreta um exemplo simples
  `addEventListener`                  
  -----------------------------------------------------------------------

### Avaliação geral

**Nível de partida: básico em desenvolvimento.**

O diagnóstico mostrou boa capacidade de interpretar exemplos e
acompanhar a lógica quando ela é explicada passo a passo. Ainda não
comprova autonomia para escrever programas completos sem apoio. Por
isso, a próxima fase deve priorizar prática de escrita, previsão da
execução, depuração e pequenos desafios.

> Importante: acertar perguntas de leitura de código é um bom sinal, mas
> não equivale a dominar a programação. O domínio será verificado por
> exercícios escritos pelo aluno, sem copiar a solução.

------------------------------------------------------------------------

## 2. Regras de funcionamento das aulas

1.  Trabalhar um conceito por vez.
2.  Apresentar uma explicação curta e um exemplo pequeno.
3.  Propor **uma pergunta ou exercício por vez**.
4.  Dar tempo para o aluno raciocinar e responder.
5.  Corrigir em português, mostrando exatamente onde está o erro.
6.  Não antecipar a solução antes da tentativa do aluno.
7.  Se houver dificuldade, reduzir o problema e praticar novamente.
8.  Só avançar quando o aluno demonstrar que entendeu e consegue aplicar
    o conceito.
9.  Retomar conteúdos anteriores em exercícios cumulativos.
10. Priorizar exemplos ligados a situações reais, especialmente catálogo
    de peças, orçamento e atendimento da MCELL.

### Critério para concluir um tópico

Um tópico será considerado consolidado quando o aluno conseguir:

-   explicar com suas palavras o que o código faz;
-   prever o resultado de um exemplo;
-   escrever uma solução pequena sem copiar;
-   corrigir um erro simples com orientação mínima.

Se ainda houver dificuldade, o tópico recebe aulas adicionais. Não é
necessário cumprir uma quantidade fixa de aulas.

------------------------------------------------------------------------

## 3. Plano de aulas --- JavaScript fundamental

Cada tópico pode ocupar uma ou várias aulas. A numeração abaixo é uma
trilha planejada, não uma obrigação de avançar em ritmo fixo.

### Módulo 1 --- Fundamentos e escrita de código

**Objetivo:** escrever instruções básicas e compreender como os valores
são armazenados e utilizados.

-   [ ] Aula 01 --- Revisão de `let` e `const`, atribuição e atualização
    de variáveis.
-   [ ] Aula 02 --- Tipos primitivos: `string`, `number` e `boolean`.
-   [ ] Aula 03 --- Conversão de tipos e diferenças entre texto e
    número.
-   [ ] Aula 04 --- Operadores aritméticos.
-   [ ] Aula 05 --- Comparações: `>`, `<`, `>=`, `<=`, `===` e `!==`.
-   [ ] Aula 06 --- Diferença entre atribuição `=` e comparação `===`.
-   [ ] Aula 07 --- Interpolação com template literals:
    `` `Olá, ${nome}` ``.
-   [ ] Aula 08 --- Exercício prático: calcular o valor de um orçamento.

**Critério de conclusão:** criar um pequeno programa que receba valores
em variáveis, faça cálculos e apresente um resultado formatado.

### Módulo 2 --- Condições e lógica

**Objetivo:** fazer o programa tomar decisões.

-   [ ] Aula 01 --- Estrutura `if` e `else`.
-   [ ] Aula 02 --- `else if` e múltiplas possibilidades.
-   [ ] Aula 03 --- Operador lógico `&&` (E).
-   [ ] Aula 04 --- Operador lógico `||` (OU).
-   [ ] Aula 05 --- Operador lógico `!` (NÃO).
-   [ ] Aula 06 --- Condições combinadas e ordem de avaliação.
-   [ ] Aula 07 --- Exercício prático: desconto para cliente e regras de
    orçamento.

**Critério de conclusão:** escrever uma sequência de decisões com mais
de uma condição, explicando por que cada caminho é executado.

### Módulo 3 --- Laços de repetição

**Objetivo:** repetir instruções e controlar a execução de um laço.

-   [ ] Aula 01 --- Entender a estrutura do `for`.
-   [ ] Aula 02 --- Inicialização, condição e incremento.
-   [ ] Aula 03 --- Acompanhar cada volta do laço, passo a passo.
-   [ ] Aula 04 --- Contadores e acumuladores.
-   [ ] Aula 05 --- Introdução ao `while`.
-   [ ] Aula 06 --- Comparação entre `for` e `while`.
-   [ ] Aula 07 --- Exercício prático: percorrer uma lista de peças.

**Critério de conclusão:** escrever um laço, prever todas as repetições
e explicar quando e por que ele termina.

### Módulo 4 --- Funções

**Objetivo:** organizar o código em blocos reutilizáveis.

-   [ ] Aula 01 --- Declarar e chamar funções.
-   [ ] Aula 02 --- Parâmetros e argumentos.
-   [ ] Aula 03 --- `return` e diferença entre retornar e exibir com
    `console.log`.
-   [ ] Aula 04 --- Variáveis locais e escopo básico.
-   [ ] Aula 05 --- Funções com condições.
-   [ ] Aula 06 --- Funções com cálculos.
-   [ ] Aula 07 --- Exercício prático: calcular orçamento, mão de obra e
    desconto.

**Critério de conclusão:** criar funções próprias, receber dados por
parâmetros e retornar resultados corretos.

### Módulo 5 --- Arrays e objetos

**Objetivo:** armazenar e organizar conjuntos de informações.

-   [ ] Aula 01 --- Criar arrays e acessar elementos por índice.
-   [ ] Aula 02 --- `length`, `push()` e atualização de elementos.
-   [ ] Aula 03 --- Percorrer arrays com `for`.
-   [ ] Aula 04 --- Introdução a métodos como `includes()` e
    `indexOf()`.
-   [ ] Aula 05 --- Criar objetos e propriedades.
-   [ ] Aula 06 --- Ler, alterar e adicionar propriedades.
-   [ ] Aula 07 --- Arrays de objetos.
-   [ ] Aula 08 --- Exercício prático: catálogo de peças da MCELL.

**Critério de conclusão:** criar uma lista de objetos de produtos e
percorrê-la para apresentar informações.

### Módulo 6 --- Strings, depuração e organização

**Objetivo:** manipular textos e aprender a investigar erros.

-   [ ] Aula 01 --- `toUpperCase()` e `toLowerCase()`.
-   [ ] Aula 02 --- `trim()`, `includes()` e `replace()`.
-   [ ] Aula 03 --- Interpolação de strings.
-   [ ] Aula 04 --- Leitura de mensagens de erro no console.
-   [ ] Aula 05 --- Identificação de erros de sintaxe e lógica.
-   [ ] Aula 06 --- Organização do código e nomes de variáveis.
-   [ ] Aula 07 --- Exercício de correção de código com defeitos
    intencionais.

**Critério de conclusão:** manipular textos e localizar erros simples
sem depender diretamente de uma solução pronta.

------------------------------------------------------------------------

## 4. Plano de aulas --- JavaScript integrado ao HTML

**Objetivo:** fazer o JavaScript interagir com elementos reais de uma
página.

### Módulo 7 --- DOM

-   [ ] Aula 01 --- O que é DOM e como o navegador representa o HTML.
-   [ ] Aula 02 --- `getElementById()`.
-   [ ] Aula 03 --- `querySelector()` e seletores.
-   [ ] Aula 04 --- Alterar conteúdo com `textContent`.
-   [ ] Aula 05 --- Alterar estilos e classes.
-   [ ] Aula 06 --- Criar e remover elementos.
-   [ ] Aula 07 --- Exercício: atualizar informações de uma peça na
    página.

### Módulo 8 --- Eventos e formulários

-   [ ] Aula 01 --- `addEventListener()`.
-   [ ] Aula 02 --- Evento `click`.
-   [ ] Aula 03 --- Evento `input`.
-   [ ] Aula 04 --- Capturar valores de campos com `.value`.
-   [ ] Aula 05 --- Evento `submit` e prevenção do envio padrão com
    `preventDefault()`.
-   [ ] Aula 06 --- Validação básica de formulários.
-   [ ] Aula 07 --- Exercício: formulário de orçamento MCELL.

**Critério de conclusão:** construir uma página com formulário que
capture dados, valide entradas, calcule um orçamento e apresente o
resultado sem recarregar a página.

------------------------------------------------------------------------

## 5. Plano de aulas --- dados e integração com banco

**Objetivo:** compreender o caminho dos dados entre a página, o
JavaScript e um serviço de dados.

### Módulo 9 --- Dados, JSON e comunicação

-   [ ] Aula 01 --- Estruturas de dados e formato JSON.
-   [ ] Aula 02 --- Converter objetos para JSON e JSON para objetos.
-   [ ] Aula 03 --- Introdução a requisições HTTP.
-   [ ] Aula 04 --- `fetch()` e Promises.
-   [ ] Aula 05 --- `async` e `await`.
-   [ ] Aula 06 --- Tratamento de erros em requisições.
-   [ ] Aula 07 --- Consumir uma API de teste.

### Módulo 10 --- Banco de dados e aplicação prática

-   [ ] Aula 01 --- Diferença entre front-end, back-end e banco de
    dados.
-   [ ] Aula 02 --- Como uma aplicação acessa dados com segurança.
-   [ ] Aula 03 --- Introdução a endpoints e API REST.
-   [ ] Aula 04 --- Integração com um serviço como Supabase.
-   [ ] Aula 05 --- Consultar registros.
-   [ ] Aula 06 --- Inserir e atualizar registros.
-   [ ] Aula 07 --- Tratar carregamento, erros e respostas.
-   [ ] Aula 08 --- Projeto prático: catálogo e orçamento com dados
    persistidos.

**Atenção:** o navegador não deve receber credenciais secretas do banco.
A integração deve usar mecanismos seguros, como uma API ou as regras e
credenciais públicas apropriadas do serviço, com permissões corretamente
configuradas.

------------------------------------------------------------------------

## 6. Etapa posterior --- React

React será iniciado depois que os fundamentos de JavaScript, funções,
arrays, objetos, DOM conceitual, eventos e manipulação de dados
estiverem suficientemente consolidados.

### Módulo 11 --- Fundamentos de React

-   [ ] Aula 01 --- Para que serve React e como funciona uma aplicação.
-   [ ] Aula 02 --- Componentes.
-   [ ] Aula 03 --- JSX.
-   [ ] Aula 04 --- Props.
-   [ ] Aula 05 --- Estado com `useState`.
-   [ ] Aula 06 --- Eventos em React.
-   [ ] Aula 07 --- Renderização de listas e uso de `key`.
-   [ ] Aula 08 --- Formulários e validação.
-   [ ] Aula 09 --- Organização de componentes.
-   [ ] Aula 10 --- Projeto prático integrado ao catálogo MCELL.

------------------------------------------------------------------------

## 7. Projeto integrador --- MCELL

Ao longo da trilha, os exercícios podem evoluir para um sistema simples
de catálogo e orçamento.

**Funcionalidades planejadas:**

-   [ ] Listar peças e preços.
-   [ ] Pesquisar uma peça.
-   [ ] Selecionar produto e quantidade.
-   [ ] Calcular subtotal, mão de obra e desconto.
-   [ ] Cadastrar dados do cliente.
-   [ ] Validar formulário.
-   [ ] Exibir orçamento na página.
-   [ ] Salvar e consultar dados usando uma integração segura.
-   [ ] Evoluir a interface para React.

------------------------------------------------------------------------

## 8. Acompanhamento de progresso

Manter este arquivo como índice geral da trilha. Ao concluir cada aula,
atualizar a caixa correspondente. Criar um arquivo Markdown separado
para cada aula, por exemplo:

``` text
estudos-javascript/
├── README.md
├── modulo-01-fundamentos/
│   ├── aula-01-variaveis.md
│   ├── aula-02-tipos-de-dados.md
│   └── aula-03-conversao-de-tipos.md
├── modulo-02-condicoes/
├── modulo-03-repeticao/
├── modulo-04-funcoes/
├── modulo-05-arrays-e-objetos/
├── modulo-06-strings-e-depuracao/
├── modulo-07-dom/
├── modulo-08-eventos-e-formularios/
├── modulo-09-json-e-http/
├── modulo-10-banco-de-dados/
└── modulo-11-react/
```

### Modelo para registrar cada aula

Copie este modelo para o arquivo de cada aula:

``` markdown
# Módulo X — Aula Y: Título

## Objetivo
O que preciso aprender nesta aula?

## Explicação
Anotações e explicações em português.

## Exemplos
Código trabalhado durante a aula.

## Exercícios
1. Enunciado:
2. Minha tentativa:
3. Correção e explicação:

## Dificuldades encontradas
Registrar dúvidas e erros recorrentes.

## Revisão
O que aprendi e consigo explicar?

## Resultado
- [ ] Ainda preciso praticar
- [ ] Em desenvolvimento
- [ ] Consolidado

## Próximo passo
Qual será o próximo exercício ou aula?
```

------------------------------------------------------------------------

## 9. Registro inicial

-   **Trilha:** Alfabetização em JavaScript.
-   **Ponto de partida:** nível básico em desenvolvimento.
-   **Método:** uma pergunta ou exercício por vez.
-   **Ritmo:** controlado pelo domínio demonstrado, não por calendário.
-   **Próximo foco recomendado:** consolidar o `for`, escrevendo e
    explicando laços sem ajuda; depois iniciar exercícios de escrita de
    código com variáveis, condições e funções.
-   **Regra principal:** não avançar apenas porque o exemplo foi
    entendido. Avançar quando conseguir aplicar o conceito sozinho.
