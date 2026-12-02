# Aura Horlogerie

Boutique virtual multimarcas de alta relojoaria, desenvolvida com **HTML, CSS e JavaScript puro** (sem back-end). O projeto reúne um catálogo de 20 relógios de marcas internacionais, carrinho de compras, favoritos, modo escuro e uma animação interativa de um relógio "explodido" que reage à rolagem da página.

Projeto da disciplina **Desenvolvimento de Interfaces (2/2026)**, CEUB.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5.3-7952B3?logo=bootstrap&logoColor=white)

<!--
Adicione aqui uma captura de tela e o link da demonstração (GitHub Pages), por exemplo:
![Prévia do site](img/preview.png)
**Demonstração:** https://SEU-USUARIO.github.io/SEU-REPOSITORIO/
-->

## Funcionalidades

- **Animação no scroll:** relógio vetorial (SVG) em 5 camadas que se abre e se fecha conforme a rolagem, com textos que mudam por etapa e barra de progresso.
- **Catálogo dinâmico:** 20 produtos renderizados via JavaScript, organizados em vitrines (Lançamentos, Mais Comprados e Promoções).
- **Busca e filtros:** pesquisa em tempo real por nome, marca ou categoria, filtro por categoria e ordenação por preço ou nome.
- **Carrinho de compras:** ajuste de quantidades, subtotal, cupom de desconto e checkout simulado.
- **Favoritos:** lista de desejos em painel lateral.
- **Histórico de pedidos:** os pedidos confirmados ficam salvos e podem ser consultados.
- **Login e cadastro simulados:** o carrinho exige login e, se o visitante tentar comprar deslogado, o produto é adicionado automaticamente após a autenticação.
- **Modo claro e escuro:** a preferência é salva e compartilhada entre a loja e a tela de login.
- **Design responsivo:** layout adaptado para computador, tablet e celular com Bootstrap e `@media`.

## Tecnologias

| Tecnologia | Uso |
|---|---|
| HTML5 | Estrutura semântica (`nav`, `main`, `section`, `article`, `footer`) |
| CSS3 | Variáveis CSS, tema escuro, `position: sticky`, transições e responsividade |
| JavaScript (ES6+) | DOM, eventos, template strings, `localStorage` e animação por rolagem |
| Bootstrap 5.3.3 (CDN) | Grid, navbar, carrossel, offcanvas, modais e toast |
| SVG | Relógio vetorial desenhado à mão |

## Estrutura de arquivos

```
ProjetoDI/
├── index.html    # Página principal: navbar, animação SVG, carrossel, vitrines, modais e rodapé
├── login.html    # Login e cadastro, com tema sincronizado com a loja
├── style.css     # Identidade visual, tema claro/escuro, animação e responsividade
├── script.js     # Catálogo, busca, carrinho, favoritos, animação e sessão
└── README.md
```

## Como executar

Não é preciso instalar nada.

1. Clone o repositório:
   ```bash
   git clone https://github.com/pirao222/ProjetoDI.git
   cd ProjetoDI
   ```
2. Abra o `index.html` no navegador (ou use a extensão **Live Server** do VS Code).

> As imagens dos relógios e o Bootstrap são carregados da internet, então é necessário estar conectado.

## Como usar

1. Role a página inicial para ver o relógio se abrir e se fechar.
2. Use a lupa na navbar, a faixa de marcas ou os cartões de estilo para abrir o catálogo filtrado.
3. Clique em **Adicionar ao Carrinho**. Se não estiver logado, você será levado ao `login.html`: informe qualquer nome, e-mail e senha.
4. Depois do login, o produto escolhido já aparece no carrinho.
5. No carrinho, teste o cupom **`AURA10`** (10% de desconto) e finalize a compra.
6. Consulte o botão **Pedidos** na navbar para ver o histórico.

## Como funciona

### Animação do relógio

A seção da animação tem `300vh` de altura e o palco usa `position: sticky`, ficando fixo na tela enquanto o usuário rola. A cada evento de rolagem, o JavaScript calcula o progresso (de 0 a 1) com `getBoundingClientRect()` e aplica `Math.sin(progress * Math.PI)`. O resultado sobe de 0 a 1 e volta a 0, por isso o relógio se abre até a metade da rolagem e se fecha no final. Cada camada se desloca em `intensidade × distância`.

### Fluxo de compra

```
Adicionar ao carrinho ──► logado? ──sim──► carrinho ──► cupom ──► checkout ──► pedido salvo
                              │
                             não
                              ▼
        salva o produto em pendingCartProductId ──► login.html ──► volta à loja
                                                                      │
                              produto é adicionado automaticamente ◄──┘
```

### Dados salvos no `localStorage`

| Chave | Conteúdo |
|---|---|
| `auraCart` | Itens do carrinho |
| `auraFavorites` | Ids dos produtos favoritados |
| `auraTheme` | `dark` ou `light` |
| `auraOrders` | Histórico de pedidos |
| `userLoggedIn`, `userName`, `userEmail` | Sessão do usuário |
| `pendingCartProductId` | Produto que o visitante tentou comprar antes de fazer login |

## Identidade visual

Paleta **Creme** `#FFFDF2`, **Preto** `#000000` e **Vinho** `#6B0F1A`, escolhida com foco em contraste (WCAG AAA). Todas as cores ficam em variáveis CSS (`:root` e `body.dark-mode`), então a troca de tema consiste em alternar uma única classe no `body`.

## Limitações

Este é um projeto acadêmico de front-end:

- O login é **simulado**: qualquer dado é aceito e a senha não é verificada.
- Os pagamentos e pedidos **não vão para um servidor**: ficam apenas no navegador.
- Os dados do `localStorage` pertencem a cada navegador e podem ser apagados pelo usuário.
- As imagens vêm de sites externos e podem deixar de carregar.


## Desenvolvimento

1. **Identidade visual:** definição da paleta e das variáveis CSS para os modos claro e escuro.
2. **Estrutura HTML5 + Bootstrap:** navbar responsiva, carrossel, grid, painéis laterais (`Offcanvas`) e modais.
3. **Animação no scroll:** relógio em SVG com 5 camadas controladas por `getBoundingClientRect` e `Math.sin`.
4. **Catálogo e filtros:** array de 20 produtos, renderização dinâmica, busca em tempo real e ordenação.
5. **Estado com `localStorage`:** carrinho, favoritos, tema, pedidos e sessão.
6. **Autenticação:** tela de login/cadastro e retomada automática da compra após o login.
7. **Versionamento:** controle com Git e hospedagem no GitHub.
