# Aula — React Hooks: Introdução ao useEffect

## Objetivos da aula

Ao final desta aula você será capaz de:

- Entender o que é o Hook `useEffect`;
- Compreender quando utilizar o `useEffect`;
- Diferenciar `useState` de `useEffect`;
- Executar ações quando um estado mudar;
- Executar ações quando um componente for carregado.

---

# Relembrando o useState

Na aula anterior aprendemos que o `useState` serve para armazenar informações que podem mudar.

Por exemplo:

- quantidade de curtidas;
- contador;
- tema da aplicação;
- menu aberto ou fechado;
- usuário logado.

O `useState` responde à seguinte pergunta:

> **"Qual informação eu quero guardar?"**

Mas surge um novo problema...

---

# E quando eu quiser fazer alguma coisa?

Imagine um contador.

Quando ele chegar em **10**, você quer mostrar um alerta.

Ou imagine um formulário.

Sempre que o usuário alterar o nome, você quer atualizar o título da aba do navegador.

Ou ainda:

Sempre que o carrinho mudar, você quer salvá-lo no navegador.

Perceba que agora não queremos apenas guardar uma informação.

Queremos **executar uma ação**.

É exatamente para isso que existe o `useEffect`.

---

# O que é o useEffect?

O `useEffect` é um Hook que executa uma função quando alguma condição acontece.

Na maioria das vezes, ele é utilizado para:

- reagir à mudança de um estado;
- executar um código quando a página é carregada;
- buscar informações em uma API;
- alterar o título da aba;
- salvar informações no Local Storage.

---

# Uma definição simples

Enquanto o `useState` guarda informações...

O `useEffect` observa essas informações.

Sempre que elas mudam, ele pode executar alguma ação.

---

# Uma analogia

Imagine um supermercado.

Existe um estoque.

```text
Arroz: 15 unidades
```

Esse estoque é o **useState**.

Agora imagine um funcionário responsável por verificar o estoque.

Sempre que a quantidade mudar, ele observa.

Se o estoque ficar muito baixo, ele faz um novo pedido ao fornecedor.

Esse funcionário é o **useEffect**.

Ele não se importa **quem** vendeu o arroz.

Ele apenas percebe:

> "O estoque mudou. Preciso fazer alguma coisa."

---

# Sintaxe

```jsx
useEffect(() => {

    // código

}, []);
```

O primeiro parâmetro é uma função.

O segundo parâmetro é um array de dependências.

É esse array que informa ao React **quando** o efeito deve ser executado.

---

# Executando quando um estado muda

```jsx
import { useState, useEffect } from "react";

function Contador() {

    const [contador, setContador] = useState(0);

    useEffect(() => {

        console.log("O contador mudou.");

    }, [contador]);

    return (
        <>
            <h1>{contador}</h1>

            <button onClick={() => setContador(contador + 1)}>
                +
            </button>
        </>
    );

}
```

Sempre que o contador mudar, a mensagem será exibida no console.

---

# Exemplo: Mostrar um alerta

```jsx
useEffect(() => {

    if (contador === 10) {

        alert("Você chegou a 10!");

    }

}, [contador]);
```

Sempre que o contador mudar, o React verifica se ele chegou em 10.

---

# Exemplo: Alterar o título da aba

```jsx
useEffect(() => {

    document.title = `Cliques: ${contador}`;

}, [contador]);
```

Agora, cada clique altera o título da aba do navegador.

---

# Exemplo: Atualizar o relógio

Imagine que você tenha um relógio na tela.

O horário muda.

Sempre que ele mudar, você pode atualizar alguma informação utilizando um `useEffect`.

---

# Exemplo: Buscar dados de uma API

Quando a página abre, você deseja carregar uma lista de produtos.

```jsx
useEffect(() => {

    buscarProdutos();

}, []);
```

Esse é um dos usos mais comuns do `useEffect`.

---

# Entendendo o array de dependências

O segundo parâmetro do `useEffect` é um array.

Ele informa ao React quando executar aquele efeito.

---

## Array vazio

```jsx
useEffect(() => {

}, []);
```

Executa apenas uma vez.

Normalmente utilizado para:

- carregar informações;
- buscar dados;
- configurar alguma biblioteca.

---

## Observando um estado

```jsx
useEffect(() => {

}, [contador]);
```

Executa sempre que `contador` mudar.

---

## Observando vários estados

```jsx
useEffect(() => {

}, [contador, tema]);
```

Executa quando qualquer um deles mudar.

---

## Sem array

```jsx
useEffect(() => {

});
```

Executa em toda renderização.

Na maioria das situações, isso não é desejado.

---

# useState x useEffect

## useState

Guarda informações.

Exemplo:

```jsx
const [contador, setContador] = useState(0);
```

---

## useEffect

Executa ações.

Exemplo:

```jsx
useEffect(() => {

    console.log(contador);

}, [contador]);
```

---

# Quando NÃO usar useEffect

Nem toda mudança na interface precisa de um `useEffect`.

Exemplo:

```jsx
<h1 className={contador >= 10 ? "text-green-600" : "text-black"}>
    {contador}
</h1>
```

Não há necessidade de utilizar um efeito.

A própria renderização resolve esse problema.

Sempre pergunte:

> **Estou apenas mudando a aparência da interface?**

Se sim, normalmente basta utilizar `useState`.

---

# Quando usar useEffect

Utilize quando precisar executar alguma ação.

Por exemplo:

- mostrar um alerta;
- alterar o título da aba;
- salvar informações;
- buscar dados de uma API;
- iniciar um temporizador;
- adicionar um evento ao navegador.

---

# Exemplo real

Imagine um carrinho de compras.

```jsx
const [carrinho, setCarrinho] = useState([]);
```

Sempre que o carrinho mudar, queremos salvá-lo.

```jsx
useEffect(() => {

    localStorage.setItem(
        "carrinho",
        JSON.stringify(carrinho)
    );

}, [carrinho]);
```

Não importa quem alterou o carrinho.

Sempre que ele mudar, ele será salvo.

---

# Exercício 1

## Contador Inteligente

Crie um contador.

Quando chegar em:

- 10 → mostrar um alerta.
- 20 → alterar o título da aba.
- 30 → mostrar uma mensagem abaixo do contador.

Utilize `useEffect`.

---

# Exercício 2

## Perfil

Crie um estado chamado:

```jsx
nome
```

Mostre um campo de texto.

Sempre que o usuário digitar, atualize:

- o título da aba;
- uma mensagem de boas-vindas.

---

# Exercício 3

## Tema

Crie um botão que alterne entre:

- Claro
- Escuro

Sempre que o tema mudar:

- altere o título da aba para:

```text
Tema Claro
```

ou

```text
Tema Escuro
```

Utilize `useEffect`.

---

# Desafio Final

## Continuação do Projeto da Cafeteria ☕

Agora que o projeto já possui um painel de vendas utilizando `useState`, vamos adicionar comportamentos utilizando `useEffect`.

---

## Requisitos

Utilize o contador de cafés vendidos criado na aula anterior.

Implemente os seguintes comportamentos:

- quando chegar em **10 cafés vendidos**, mostrar um alerta;
- quando chegar em **25 cafés**, alterar o título da aba para:

```text
Grão • 25 cafés vendidos
```

- quando chegar em **50 cafés**, exibir uma mensagem de parabéns abaixo do painel.

---

## Desafio Extra

Sempre que o contador mudar:

- registre o valor no Console;
- atualize o título da aba;
- exiba uma mensagem diferente para múltiplos de 10.

---

# Critérios de avaliação

O projeto deverá demonstrar o uso correto de:

- `useState`;
- `useEffect`;
- Eventos (`onClick`);
- Renderização condicional;
- Organização do código.

Também serão considerados:

- clareza do código;
- boas práticas;
- reutilização de componentes.

---

# Resumo

## useState

Guarda informações.

Pergunta respondida:

> **O que eu quero armazenar?**

---

## useEffect

Executa ações.

Pergunta respondida:

> **O que eu quero fazer quando alguma informação mudar?**

---

## Regra de ouro

Sempre pergunte:

**Essa informação precisa apenas aparecer na tela?**

➡️ Use `useState`.

**Preciso executar alguma ação quando ela mudar?**

➡️ Use `useEffect`.

Esses dois Hooks trabalham juntos na maior parte das aplicações React.
