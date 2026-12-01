# Electron 
<img src="https://img.shields.io/badge/Electron-20232A?style=for-the-badge&logo=electron&logoColor=61DAFB" />
Repositório explicativo sobre Electron, e também com projetos pessoais usando tal ferramenta


[Documentação do Electron](https://www.electronjs.org/docs/latest/)
<!--
- [ ] Introdução ao Electron
- [ ] Arquitetura do Electron
- [ ] Instalação do Electron
- [X] Como criar Janela
- [X] Projetos

```javascript
console.log("Hello Electron!");
```

```text
Electron/
│
├── README.md
├── package.json
│
├── src/
│   ├── main.js
│   ├── preload.js
│   └── renderer.js
│
└── examples/
    ├── example-01/
    └── example-02/
```
| Tecnologia | Função |
|---|---|
| Electron | Framework desktop |
| Chromium | Renderização da interface |
| Node.js | Recursos do sistema |
| JavaScript | Linguagem de programação |


🚀 Guia de Estudos: Electron.js

Bem-vindo ao meu repositório de estudos sobre Electron.js!

O objetivo deste projeto é estudar, documentar e explicar os principais conceitos do Electron, desde sua arquitetura até a criação de aplicações desktop.

📖 O que é Electron?

O Electron é um framework que permite desenvolver aplicações desktop utilizando tecnologias web, como HTML, CSS e JavaScript.

Ele combina:

Chromium: responsável pela interface gráfica.
Node.js: responsável pela comunicação com recursos do sistema operacional.
📚 Conteúdo
01 - Introdução ao Electron
02 - Arquitetura do Electron
03 - Main Process
04 - Renderer Process
05 - Comunicação IPC
06 - Preload Scripts
07 - Segurança
08 - Construindo uma aplicação
🛠️ Tecnologias
JavaScript
HTML5
CSS3
Node.js
Electron
npm
📂 Estrutura do projeto
text
electron-guide/
│
├── README.md
│
├── 01-introducao/
├── 02-arquitetura/
├── 03-main-process/
├── 04-renderer-process/
├── 05-ipc/
├── 06-preload/
├── 07-seguranca/
│
└── examples/

💻 Exemplo de código

Um exemplo simples de criação de uma janela utilizando Electron:

javascript
const { app, BrowserWindow } = require('electron');

function createWindow() {
    const window = new BrowserWindow({
        width: 800,
        height: 600
    });

    window.loadFile('index.html');
}

app.whenReady().then(createWindow);

🎯 Objetivo

Este repositório tem finalidade educacional e busca servir como material de consulta para quem deseja aprender Electron e compreender como aplicações desktop funcionam utilizando tecnologias web.

📌 Referências
Documentação oficial do Electron
Documentação do Node.js

⭐ Se este repositório te ajudou, considere deixar uma estrela!
-->
