# Around The U.S. — Galeria Interativa

Projeto desenvolvido no curso de Desenvolvimento Web da TripleTen (repositório `web_project_around_pt`). É uma página responsiva com uma galeria de cartões de lugares dos Estados Unidos, na qual o usuário edita o perfil, adiciona e remove cartões, curte fotos e as amplia em pop-ups, com formulários validados em tempo real.

🔗 **Acesse o projeto:** https://github.com/dianamoraisn/web_project_around_pt

---

## 🚀 Tecnologias utilizadas

- **HTML5:** estrutura semântica, tag `<template>` para gerar cartões dinamicamente e atributos de validação (`required`, `minlength`, `maxlength`, `type="url"`).
- **CSS3:** estilização com a metodologia BEM, arquivos separados por bloco (`blocks/`) e `normalize.css`.
- **JavaScript:** manipulação do DOM, eventos e validação com a Constraint Validation API (`ValidityState`).
- **Git e GitHub:** controle de versão e hospedagem com GitHub Pages.

---

## 🎨 Funcionalidades

- **Edição de perfil:** atualização do nome e da descrição por meio de um pop-up com formulário.
- **Criação de cartões:** adição de novos lugares com título e link de imagem.
- **Curtir e excluir:** interação com cada cartão.
- **Visualização ampliada:** imagem aberta em pop-up com legenda.
- **Validação de formulários:** mensagens de erro exibidas abaixo de cada campo, em tempo real, usando as mensagens padrão do navegador.
- **Botão de envio inteligente:** fica inativo enquanto houver campo inválido e só é ativado quando todos estiverem corretos.
- **Reset da validação:** ao reabrir um pop-up, os erros anteriores são limpos e o botão tem o estado correto.
- **Fechamento dos pop-ups:** pelo botão de fechar, pela tecla **Esc** ou clicando na área fora da janela.
- **Layout responsivo:** adaptação a diferentes tamanhos de tela.

---

## 📂 Como visualizar o projeto localmente

1. Clone este repositório para a sua máquina.
2. Abra a pasta do projeto em um editor de código (por exemplo, o VS Code).
3. Abra o `index.html` com a extensão **Live Server** para ver a página no navegador.

---

## 👤 Autora

**Diana Morais** — desenvolvedora em formação na TripleTen.