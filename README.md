# Calculadora - Meu primeiro codigo em React

## Sobre este projeto
Este projeto e a minha primeira calculadora feita com React.
A ideia foi aprender na pratica como criar componentes, controlar estado e montar uma interface funcional com botoes e visor.

## Como tudo comecou
No inicio, o projeto foi criado para eu entender a base de um app React:
- como o codigo comeca no arquivo principal
- como um componente App organiza a tela
- como separar partes menores em componentes reutilizaveis

Primeiro eu estruturei a tela da calculadora e so depois fui colocando a logica dos botoes.
A cada etapa, fui testando, corrigindo erros e melhorando o codigo.

## Estrutura do codigo
A aplicacao foi organizada assim:

- src/index.js: ponto de entrada da aplicacao
- src/App.js: componente principal com a logica da calculadora
- src/styles.js: estilos gerais da tela
- src/components/Input/index.js: componente do visor
- src/components/Input/styles.js: estilo do visor
- src/components/Button/index.js: componente de botao
- src/components/Button/styles.js: estilo dos botoes

## Como a aplicacao inicia
No arquivo src/index.js, o React cria a raiz da aplicacao e renderiza:
- estilos globais
- componente App

Ou seja, tudo comeca no index e segue para o App.

## Como montei a interface
No App eu usei:
- Container para centralizar tudo na tela
- Content para ser o corpo da calculadora
- Input para mostrar o valor atual no visor
- Rows para organizar os botoes em linhas

Assim consegui reproduzir o formato de uma calculadora comum.

## Estados usados na calculadora
No App foram criados 3 estados principais:

1. currentNumber
Guarda o numero atual que aparece no visor.

2. firstNumber
Guarda o primeiro numero quando uma operacao e escolhida.

3. operation
Guarda qual operacao foi selecionada, como + ou -.

Esses 3 estados foram a base para controlar os calculos.

## Funcoes implementadas
### handleOnClear
Limpa todos os estados e volta para o estado inicial.

### handleAddNumber
Adiciona numeros no visor.
Tambem evita que o numero comece com varios zeros.

### handleSumNumbers
Controla a soma em duas etapas:
- primeiro clique no + guarda o primeiro numero
- segundo momento soma com o numero atual

### handleMinusNumbers
Mesma ideia da soma, mas fazendo subtracao.

### handleEquals
Verifica a operacao salva e chama a funcao correta para finalizar o calculo.

## Componentes criados por mim
### Input
Recebe o valor por props e exibe no visor da calculadora.

### Button
Recebe:
- label: texto do botao
- onClick: funcao que roda ao clicar

Com isso, cada botao pode ter um comportamento diferente sem repetir codigo.

## Como terminei o projeto
Eu finalizei a primeira versao com:
- visor funcionando
- botoes numericos funcionando
- operacoes de soma e subtracao
- botao de limpar
- botao igual para calcular resultado

O principal objetivo foi completar um fluxo real de calculadora e entender bem o React basico.

## O que aprendi nesse primeiro codigo
- Criar componentes reutilizaveis
- Usar useState para controlar dados
- Passar funcoes por props
- Organizar layout com styled-components
- Corrigir erros de sintaxe e imports
- Evoluir o codigo por pequenas etapas

## Como executar o projeto
Na pasta do projeto, rode:

npm install
npm start

Para gerar build de producao:

npm run build

## Conclusao
Esse projeto marca meu inicio no React.
Mais do que "fazer funcionar", ele me ajudou a entender o raciocinio de componentes, estado e eventos.
Foi o primeiro passo para construir aplicacoes maiores com mais seguranca.
