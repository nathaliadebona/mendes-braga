# 🏗️ Mendes & Braga Incorporações

Site institucional fictício de uma incorporadora de alto padrão com 18 anos de mercado. Desenvolvido do zero em **HTML, CSS e JavaScript puro**, sem frameworks ou bibliotecas de front-end.

> Projeto pessoal de estudo, construído como prática de fundamentos de front-end: estruturação semântica, estilização com variáveis CSS, manipulação do DOM e uso de `IntersectionObserver`.

<img width="1349" height="595" alt="image" src="https://github.com/user-attachments/assets/c47ca29d-9bd1-4c88-a82d-42313e7ea540" />

---

## 🔗 Demo

https://nathaliadebona.github.io/mendes-braga/
`[link do site publicado]`

---

## 📋 Sobre o projeto

A Mendes & Braga é uma incorporadora fictícia especializada em imóveis comerciais e residenciais de alto padrão. O site apresenta a empresa, seus diferenciais, portfólio de obras e formulário de contato — simulando um site institucional corporativo real.

O site é uma single page com 6 seções (Hero, Números, Quem Somos, Diferenciais, Portfólio e Contato), navegação por âncoras e identidade visual sóbria e refinada, contrastando com projetos de estética feminina e delicada do portfólio.

---

## ✨ Funcionalidades

- 🍔 **Hamburger menu** — menu mobile com abertura e fechamento via toggle de classe
- 🔒 **Fechar menu ao clicar fora** — detecta cliques fora do nav com `.contains()`
- 🌑 **Sombra e encolhimento no header ao rolar** — `scroll` event com adição dinâmica de classe e transição CSS
- 🔢 **Contador animado** — números da seção de destaques animados com `IntersectionObserver` e `setInterval`, com tratamento para valores não numéricos via `isNaN()`
- ✅ **Validação de formulário** — verificação de campos obrigatórios e formato de e-mail, com mensagens de erro inline e mensagem de sucesso
- 📱 **Design responsivo** — adaptado para desktop e mobile com menu hamburguer e grids reorganizados

---

## 🛠️ Tecnologias

- **HTML5** — marcação semântica
- **CSS3** — variáveis CSS, Flexbox, Grid, media queries, transições
- **JavaScript (Vanilla)** — manipulação do DOM, eventos, `IntersectionObserver`, `setInterval`
- **Font Awesome** — ícones (via CDN)
- **Google Fonts** — tipografia (Playfair Display, Inter)

---

## 📁 Estrutura do projeto

```
mendes-braga/
├── index.html        # Página única com todas as seções
├── style.css         # Estilos de todo o site
├── script.js         # Toda a lógica JavaScript
└── Imagens/          # Hero banner e fotos dos projetos do portfólio
```

---

## 🎨 Paleta de cores e tipografia

| Uso | Cor |
|---|---|
| Fundo principal | `#F4F2EF` |
| Fundo de superfícies | `#FFFFFF` |
| Texto principal | `#1A1A1A` |
| Texto secundário | `#4A4A4A` |
| Detalhes e bordas | `#9A9490` |
| Destaque (dourado) | `#B5965A` |
| Destaque hover | `#8A6F3E` |

**Tipografia:** [Playfair Display](https://fonts.google.com/specimen/Playfair+Display) (títulos), [Inter](https://fonts.google.com/specimen/Inter) (corpo e UI)

---

## 🧠 Aprendizados

Este projeto foi construído em etapas, como prática progressiva de front-end:

- **Estrutura semântica** — uso correto de `header`, `nav`, `main`, `section`, `footer`
- **Variáveis CSS** — sistema de design consistente com cores e fontes centralizadas no `:root`
- **Flexbox e Grid** — header, hero, grids de números, diferenciais, portfólio e contato
- **Media queries** — responsividade desktop-first com breakpoint em 768px
- **CSS avançado** — `position: fixed`, `object-fit: cover`, `::before` overlay, `nth-child`, `IntersectionObserver`
- **DOM** — seleção de elementos, toggle de classes, manipulação de estilos via JS
- **Eventos** — `scroll`, `click`, `submit`, detecção de clique fora de elemento com `.contains()`
- **IntersectionObserver** — detecção de seção visível para disparar animação de contadores
- **Validação de formulário** — campos obrigatórios, formato de e-mail com `.includes()`, flag `valido` para controle de envio
- **Boas práticas** — guard `if (elemento)` para evitar erros em elementos ausentes, `isNaN()` para tratamento de valores não numéricos

---

## 🚀 Como rodar o projeto

Não há dependências ou build — é só HTML, CSS e JS puro.

```bash
# Clone o repositório
git clone https://github.com/nathaliadebona/mendes-braga.git

# Entre na pasta do projeto
cd mendes-braga

# Abra o index.html no navegador
```

Ou, se preferir, use a extensão **Live Server** do VS Code para rodar com recarregamento automático.

---

## 👩‍💻 Autoria

Desenvolvido por **Nathália de Bona** como projeto de estudo em front-end.

Github https://github.com/nathaliadebona
Portfólio https://nathaliadebona.github.io/portfolio/

---

## 📄 Licença

Este é um projeto de estudo, livre para consulta e aprendizado.
