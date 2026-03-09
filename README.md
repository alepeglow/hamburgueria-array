# Projeto Burguer

## Descrição
Aplicação front-end simples para listar hambúrgueres e demonstrar o uso de métodos de arrays em JavaScript: **forEach**, **map**, **reduce** e **filter**.

A interface possui quatro botões:
- **Mostrar tudo**: exibe todos os itens do cardápio
- **Mapear**: aplica desconto de 10% aos produtos e mostra os novos preços
- **Somar tudo**: calcula o valor total do cardápio
- **Filtrar**: exibe apenas os itens veganos

## Estrutura do projeto

```text
.
├── index.html
├── style.css
├── products.js
├── scripts.js
└── img/
```

## Tecnologias usadas
- HTML5
- CSS3
- JavaScript

## Como funciona

### `index.html`
Define a estrutura da página:
- um container com 4 botões
- uma lista (`ul`) onde os produtos são renderizados dinamicamente
- importação dos arquivos `products.js` e `scripts.js`

### `products.js`
Armazena os dados dos produtos em um array chamado `menuOptions`, com:
- `name`
- `price`
- `vegan`
- `src`

### `scripts.js`
Controla toda a lógica da aplicação:
- seleciona os elementos do DOM
- formata valores em real com `toLocaleString`
- renderiza os itens na tela
- aplica `map`, `reduce` e `filter`
- adiciona eventos de clique aos botões

### `style.css`
Define o visual da aplicação:
- fundo preto
- botões centralizados
- grid para os cards
- destaque de preço em verde
- uso da fonte Poppins

## Funcionalidades
- Renderização dinâmica dos hambúrgueres
- Aplicação de desconto com `map`
- Soma de preços com `reduce`
- Filtro de produtos veganos com `filter`
- Layout em grid para exibição dos cards

## Como executar
1. Baixe ou clone o projeto
2. Mantenha a estrutura de pastas, incluindo a pasta `img`
3. Abra o arquivo `index.html` no navegador

## Pontos positivos do código
- Separação simples entre estrutura, estilo, dados e lógica
- Bom uso didático dos métodos de arrays
- Código pequeno e fácil de entender
- Uso de template string para renderizar os cards


## Possíveis evoluções
- adicionar busca por nome
- filtrar por faixa de preço
- ordenar do menor para o maior valor
- adicionar carrinho
- consumir os produtos de uma API futuramente


