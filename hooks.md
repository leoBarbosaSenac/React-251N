# Aula — Hooks no React: `useState` e `useEffect`

## Objetivos da aula

Ao final desta aula você será capaz de:

- Entender o que é um Hook no React;
- Utilizar o `useState` para armazenar informações;
- Utilizar o `useEffect` para executar ações quando algo mudar;
- Compreender a diferença entre renderizar uma interface e executar uma ação;
- Criar componentes mais interativos.

---

# O que são Hooks?

Hooks são funções especiais do React que permitem adicionar funcionalidades aos componentes.

Antes dos Hooks, apenas componentes escritos como classes conseguiam armazenar informações e reagir a mudanças. Hoje, componentes funcionais fazem tudo isso utilizando Hooks.

Os Hooks mais utilizados são:

- `useState`
- `useEffect`
- `useRef`
- `useContext`

Nesta aula veremos os dois primeiros.

---

# useState

## O que é?

O `useState` permite que um componente **guarde informações**.

Essas informações são chamadas de **estado (state)**.

Sempre que o estado muda, o React atualiza a tela automaticamente.

---

## Sintaxe

```jsx
const [valor, setValor] = useState(valorInicial);
```

Exemplo:

```jsx
const [contador, setContador] = useState(0);
```

Neste caso:

- `contador` → valor atual
- `setContador()` → função responsável por alterar esse valor

---

## Exemplo simples

```jsx
import { useState } from "react";

function Contador() {

    const [contador, setContador] = useState(0);

    return (
        <>
            <h1>{contador}</h1>

            <button
                onClick={() => setContador(contador + 1)}
            >
                Aumentar
            </button>
        </>
    );

}

export default Contador;
```

Sempre que o botão for clicado:

- o estado é atualizado;
- o React renderiza novamente o componente;
- a tela mostra o novo valor.

---

# Por que não usar uma variável comum?

Imagine:

```jsx
let contador = 0;

function clicar() {
    contador++;
}
```

O valor realmente muda.

Porém o React **não sabe** que ele mudou.

Resultado:

A interface continua mostrando o valor antigo.

O React só atualiza a tela quando usamos um estado (`useState`).

---

# Exemplos reais de uso do useState

- Número de curtidas
- Carrinho de compras
- Tema claro/escuro
- Menu aberto ou fechado
- Campo de pesquisa
- Login do usuário
- Modal aberto
- Lista de tarefas

Sempre que alguma informação pode mudar durante o uso da aplicação, normalmente utilizamos `useState`.

---

# useEffect

## O que é?

O `useEffect` executa uma ação quando alguma coisa acontece.

Ele não serve para desenhar a interface.

Ele serve para executar efeitos colaterais (*side effects*).

---

## Sintaxe

```jsx
useEffect(() => {

}, []);
```

---

## Exemplo

```jsx
import { useEffect } from "react";

useEffect(() => {

    console.log("Página carregada!");

}, []);
```

Esse código executa apenas uma vez, quando o componente é carregado.

---

## Observando mudanças

```jsx
useEffect(() => {

    console.log("O contador mudou.");

}, [contador]);
```

O React entende:

> Sempre que `contador` mudar, execute esse código.

---

## Exemplo completo

```jsx
import { useState, useEffect } from "react";

function Contador() {

    const [contador, setContador] = useState(0);

    useEffect(() => {

        if (contador === 5) {

            alert("Você clicou cinco vezes!");

        }

    }, [contador]);

    return (

        <button
            onClick={() => setContador(contador + 1)}
        >
            Cliques: {contador}
        </button>

    );

}

export default Contador;
```

Quando o usuário chegar ao quinto clique, um alerta será exibido.

---

# Quando usar useEffect?

Alguns exemplos reais:

### Buscar dados de uma API

```jsx
useEffect(() => {

    buscarProdutos();

}, []);
```

---

### Alterar o título da página

```jsx
useEffect(() => {

    document.title = `Carrinho (${quantidade})`;

}, [quantidade]);
```

---

### Salvar informações no navegador

```jsx
useEffect(() => {

    localStorage.setItem("tema", tema);

}, [tema]);
```

---

### Mostrar uma mensagem

```jsx
useEffect(() => {

    if (nivel === 10) {

        alert("Você subiu de nível!");

    }

}, [nivel]);
```

---

### Registrar informações

```jsx
useEffect(() => {

    console.log("Usuário logado.");

}, []);
```

---

# Diferença entre useState e useEffect

| useState | useEffect |
|-----------|-----------|
| Guarda informações | Executa ações |
| Atualiza a interface | Reage às mudanças |
| Pode alterar a tela | Normalmente não altera a interface diretamente |

---

# Exemplo do dia a dia

Imagine um aplicativo de música.

O usuário aperta Play.

O que muda?

- A música atual.
- O botão muda para Pause.
- O tempo começa a contar.

A música atual pode ser armazenada com:

```jsx
useState()
```

Já iniciar a reprodução do áudio pode acontecer com:

```jsx
useEffect()
```

---

# Erros comuns

## Alterar o estado diretamente

Errado

```jsx
contador++;
```

Correto

```jsx
setContador(contador + 1);
```

---

## Esquecer as dependências do useEffect

Errado

```jsx
useEffect(() => {

    console.log(contador);

});
```

Esse código executará em toda renderização.

Melhor

```jsx
useEffect(() => {

    console.log(contador);

}, [contador]);
```

---

# Exercício Prático

## Sistema de Contador Inteligente

Crie um componente chamado **PainelContador**.

Ele deverá possuir:

### Interface

- Um título.
- Um contador.
- Botão **+1**
- Botão **-1**
- Botão **Zerar**

---

## Regras

O contador inicia em:

```text
0
```

Ao clicar em **+1**

- aumenta um.

Ao clicar em **-1**

- diminui um.

Ao clicar em **Zerar**

- volta para zero.

---

## useEffect

Quando o contador chegar em:

### 5

Mostrar

```
Você chegou a 5!
```

---

### 10

Mostrar

```
Parabéns! Você chegou a 10!
```

---

### 20

Trocar a cor do número para verde.

---

### 30

Trocar o fundo da página para amarelo.

---

### Sempre que o contador mudar

Mostrar no Console:

```
Contador atualizado: X
```

---

## Desafio Extra

Crie um botão:

```
Modo Escuro
```

Ao clicar:

- alterar a cor de fundo da página;
- alterar a cor do texto;
- alterar o texto do botão para:

```
Modo Claro
```

Utilize:

- `useState` para guardar o tema.
- `useEffect` para alterar o título da aba do navegador mostrando:

```
Tema Atual: Escuro
```

ou

```
Tema Atual: Claro
```

---

## Continuação do Projeto da Cafeteria ☕

Este exercício é uma continuação do projeto da cafeteria **Grão**, desenvolvido durante as aulas do **Professor Leonardo Souza**.

A ideia é aproveitar a estrutura que vocês já construíram (componentes, props e organização do projeto) para adicionar interatividade utilizando os Hooks **useState** e **useEffect**.

Não é necessário criar um projeto novo. Implemente as funcionalidades abaixo no projeto existente.

---

## Requisitos

Adicione à aplicação um **Painel de Controle** para a cafeteria contendo:

- Um contador de cafés vendidos;
- Um botão **Vender Café**;
- Um botão **Cancelar Venda**;
- Um botão **Fechar Caixa**.

---

## Regras

### Contador

- O contador deve iniciar em **0**.
- Ao clicar em **Vender Café**, o contador deve aumentar em **1**.
- Ao clicar em **Cancelar Venda**, o contador deve diminuir em **1**, mas nunca poderá ficar abaixo de **0**.
- Ao clicar em **Fechar Caixa**, o contador deve voltar para **0**.

---

## Utilizando useEffect

Implemente os seguintes comportamentos utilizando **useEffect**:

- Quando o contador chegar a **10 cafés vendidos**, exiba um alerta informando que a cafeteria atingiu a primeira meta de vendas.
- Quando o contador chegar a **25 cafés vendidos**, altere a cor do contador para verde.
- Quando o contador chegar a **50 cafés vendidos**, exiba uma mensagem de parabéns pela excelente quantidade de vendas.

Além disso, sempre que o contador for alterado, atualize o título da aba do navegador para o formato:

```
Grão • X cafés vendidos
```

Exemplo:

```
Grão • 18 cafés vendidos
```
Utilize obrigatoriamente:

- Componentes
- Props
- `useState`
- `useEffect`

---

# Resumo

## useState

✔ Guarda informações.

✔ Quando muda, a interface é atualizada.

---

## useEffect

✔ Executa ações.

✔ Observa mudanças.

✔ Muito utilizado para APIs, alertas, LocalStorage, timers e alteração do documento.

---

> **Regra de ouro**

Se a informação precisa aparecer na tela e pode mudar, utilize **useState**.

Se você precisa executar alguma ação quando essa informação mudar, utilize **useEffect**.
