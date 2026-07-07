# Aula — React Hooks: Introdução ao useState

## Objetivos da aula

Ao final desta aula você será capaz de:

- Entender o que é um Hook no React;
- Compreender o conceito de Estado (State);
- Utilizar o Hook `useState`;
- Atualizar informações na interface de forma dinâmica;
- Criar componentes interativos utilizando eventos.

---

# O que são Hooks?

Hooks são funções especiais do React que permitem adicionar funcionalidades aos componentes.

Antes dos Hooks, componentes funcionais apenas recebiam dados e exibiam informações na tela.

Com os Hooks, eles passaram a ser capazes de:

- armazenar informações;
- reagir às ações do usuário;
- controlar formulários;
- consumir APIs;
- muito mais.

Nesta aula estudaremos o Hook mais importante do React:

## useState

---

# O que é Estado (State)?

Estado é qualquer informação que **pode mudar** durante a execução da aplicação.

Alguns exemplos:

- quantidade de itens no carrinho;
- número de curtidas;
- nome digitado em um formulário;
- tema claro ou escuro;
- menu aberto ou fechado;
- usuário logado.

Sempre que alguma dessas informações muda, a interface também precisa mudar.

É exatamente isso que o `useState` faz.

---

# O problema das variáveis comuns

Imagine o seguinte código:

```jsx
let contador = 0;

function App() {

    function aumentar() {
        contador++;
    }

    return (
        <>
            <h1>{contador}</h1>

            <button onClick={aumentar}>
                +
            </button>
        </>
    );

}
```

O valor da variável realmente aumenta.

Mas a tela continua mostrando **0**.

Por quê?

Porque o React **não observa variáveis comuns**.

Ele só atualiza a interface quando um **estado** é alterado.

---

# Conhecendo o useState

Sintaxe:

```jsx
const [valor, setValor] = useState(valorInicial);
```

Exemplo:

```jsx
const [contador, setContador] = useState(0);
```

Observe que temos duas variáveis:

```jsx
contador
```

É o valor atual.

E

```jsx
setContador()
```

É a função responsável por alterar esse valor.

Sempre que chamamos essa função, o React atualiza automaticamente a interface.

---

# Exemplo completo

```jsx
import { useState } from "react";

function Contador() {

    const [contador, setContador] = useState(0);

    function aumentar() {

        setContador(contador + 1);

    }

    return (

        <>
            <h1>{contador}</h1>

            <button onClick={aumentar}>
                +
            </button>
        </>

    );

}

export default Contador;
```

Cada clique aumenta o contador e atualiza a tela.

---

# Entendendo a sintaxe

```jsx
const [contador, setContador] = useState(0);
```

Podemos interpretar assim:

> Crie um estado chamado **contador**, com valor inicial **0**, e me forneça uma função chamada **setContador** para alterá-lo.

---

# Alterando o estado

Sempre utilize a função criada pelo React.

Correto:

```jsx
setContador(contador + 1);
```

Errado:

```jsx
contador++;
```

ou

```jsx
contador = contador + 1;
```

Essas alterações não atualizam a interface.

---

# Renderização automática

Sempre que um estado muda:

- o React executa novamente o componente;
- recalcula o JSX;
- atualiza somente as partes da tela que realmente mudaram.

Essa é uma das maiores vantagens do React.

Você altera apenas os dados.

O React cuida da atualização da interface.

---

# Exemplos reais de uso

## Curtidas

```text
❤️ Curtidas: 32
```

---

## Carrinho de compras

```text
🛒 Itens: 5
```

---

## Menu

```text
☰ Aberto

↓

☰ Fechado
```

---

## Tema

```text
🌞 Claro

↓

🌙 Escuro
```

---

## Modal

```text
Modal Aberto

↓

Modal Fechado
```

---

# Eventos

Na maioria das vezes, alteramos estados através de eventos.

Exemplo:

```jsx
<button onClick={aumentar}>
```

Outros eventos comuns:

```jsx
onClick

onChange

onSubmit

onKeyDown

onMouseEnter
```

---

# Exercício 1

## Contador

Crie um componente contendo:

- contador;
- botão +;
- botão -;
- botão Reset.

O contador nunca poderá ficar abaixo de zero.

---

# Exercício 2

## Botão Curtir

Crie um botão:

```text
❤️ Curtidas: 0
```

Cada clique aumenta uma curtida.

Quando chegar em 100 curtidas, o texto deve ficar vermelho.

---

# Exercício 3

## Interruptor

Crie um botão que alterne entre:

```text
Ligado
```

e

```text
Desligado
```

Também altere a cor do botão.

---

# Exercício 4

## Tema Claro / Escuro

Crie um botão capaz de alternar entre:

- Tema Claro
- Tema Escuro

A página deverá mudar:

- cor do fundo;
- cor do texto.

---

# Desafio Final

## Continuação do Projeto da Cafeteria ☕

Este desafio é uma continuação do projeto da cafeteria **Grão**, desenvolvido nas aulas anteriores com o **Professor Leonardo Souza**.

O objetivo é aproveitar a estrutura já criada (componentes, props e organização do projeto) para adicionar interatividade utilizando **apenas o Hook `useState`**.

Não crie um projeto novo. Continue desenvolvendo o projeto existente.

---

## Requisitos

Adicione ao projeto um **Painel de Vendas** contendo:

- contador de cafés vendidos;
- botão **Vender Café**;
- botão **Cancelar Venda**;
- botão **Fechar Caixa**.

---

## Regras

O contador deve iniciar em:

```text
0
```

Ao clicar em **Vender Café**:

- aumentar o contador em 1.

Ao clicar em **Cancelar Venda**:

- diminuir o contador em 1;
- o contador nunca poderá ficar abaixo de 0.

Ao clicar em **Fechar Caixa**:

- o contador deve voltar para 0.

---

## Alterações visuais

Utilizando apenas o `useState`, faça a interface reagir ao valor do contador.

Por exemplo:

- quando chegar em 10 cafés vendidos, alterar a cor do contador;
- quando chegar em 25 cafés, aumentar o tamanho da fonte;
- quando chegar em 50 cafés, alterar a cor de fundo do painel.

Você pode utilizar outras ideias, desde que a interface reaja ao valor do estado.

> **Importante:** nesta atividade **não utilize `useEffect`**. Todas as mudanças devem acontecer apenas utilizando `useState` e renderização condicional.

---

## Critérios de avaliação

O projeto deverá demonstrar o uso correto de:

- Componentes;
- Props;
- Eventos (`onClick`);
- `useState`;
- Renderização condicional;
- Organização do código.

Também serão considerados:

- clareza do código;
- boas práticas de nomenclatura;
- organização dos componentes;
- criatividade nas alterações visuais.

---

# Resumo

## useState

O `useState` serve para armazenar informações que podem mudar durante a execução da aplicação.

Sempre que um estado é alterado:

- o React atualiza a interface automaticamente;
- o componente é renderizado novamente;
- apenas os elementos necessários são atualizados.

---

## Regra de ouro

Sempre que uma informação:

- pode mudar;
- precisa aparecer na tela;

ela provavelmente deve ser armazenada utilizando **useState**.

Na próxima aula aprenderemos o **useEffect**, responsável por executar ações quando essas informações mudam.
