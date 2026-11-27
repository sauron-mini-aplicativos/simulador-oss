# SAURON TECH — Simulador de Sistemas Operacionais

> Protótipo funcional de um simulador de troca de sistemas operacionais para dispositivos móveis, desenvolvido com foco educacional, design system vetorial próprio e utilidades reais para o dia a dia.

---

## Sobre o Projeto e Propósito

Este projeto nasceu de uma ideia genuína do **Sauron**, um garoto de **6 anos** que sonha em ter sua própria empresa de tecnologia — a **SAURON TECH**.

Tudo começou quando ele enviou por mensagem o seu primeiro código HTML junto com áudios explicando o objetivo do seu aplicativo: **permitir que qualquer pessoa instale e teste um novo sistema operacional no celular sem precisar de computador e sem estragar o aparelho**.

Este repositório foi estruturado para:
1. **Preservar o protótipo original** criado por ele como marco inicial da sua jornada;
2. **Evoluir a ideia para um simulador funcional e útil**, servindo como ferramenta de estímulo e aprendizado para que ele explore lógica, interfaces, sistemas operacionais e criação de software na prática.

---

## Estrutura do Repositório

```text
sauron/
├── index.html                    # Entrada do GitHub Pages (redireciona para o simulador)
├── sauron.html                 # Aplicação principal (Simulador SAURON TECH completo)
├── legacy/
│   └── sauro-legado.html       # Protótipo original enviado pelo Sauron (preservado)
├── assets/
│   └── audio/                  # Registros de voz originais idealizando o projeto
├── .gitignore                  # Regras de arquivos ignorados pelo Git
└── README.md                   # Documentação do projeto
```

---

## Funcionalidades do Simulador

O [sauron.html](sauron.html) é uma aplicação autocontida (zero dependências externas, funciona 100% offline em qualquer navegador desktop ou mobile) construída com um **Design System baseado em tokens CSS** e ícones exclusivamente em **SVG inline**.

### 1. Simulador de Troca de Sistemas (OS Switcher)
Ao selecionar um sistema, o simulador executa um fluxo de instalação com barra de progresso e log de terminal, adaptando dinamicamente a interface do aparelho:

- **Android 15 (Material You)**: câmera circular centralizada (*punch-hole*), barra de pesquisa integrada, ícones circulares em grade 3x2 e barra de navegação clássica de 3 botões (*Voltar*, *Início*, *Recentes*).
- **iPhone (iOS 18)**: *Dynamic Island* no topo, ícones *squircle* com gradientes individuais em grade 3x2, *Dock* inferior translúcido e barra inicial estilo iOS.
- **SAURON OS**: sistema conceitual da **SAURON TECH** com identidade visual própria.
- **Tela Inicial**: modo launcher padrão do simulador.

### 2. Aplicativos Utilitários Funcionais
Dentro da tela do aparelho simulado, todos os 6 aplicativos são funcionais:

| Aplicativo | Funcionalidade |
| :--- | :--- |
| **Tarefas** | Lista de tarefas com salvamento automático (`localStorage`), contador de progresso e limpeza de itens concluídos. |
| **Relógio** | **Timer** regressivo (atalhos de 2m, 5m, 10m e +1m com alerta sonoro) e **Cronômetro** com precisão de centésimos e registro de voltas. |
| **Calculadora** | Operações aritméticas completas, histórico da expressão, *backspace* e suporte a decimais. |
| **Notas Rápidas** | Bloco de notas persistente salvo localmente no navegador (`localStorage`). |
| **Estúdio de Desenho** | Quadro interativo em `<canvas>` com seletor de cores, limpeza e download da arte em **PNG**. |
| **Ajustes** | Diagnóstico do sistema simulado, resolução da tela, controle de áudio (Web Audio API) e reset de dados locais. |

---

## Como Executar

Por ser uma aplicação web estática e autocontida:

1. Clone ou baixe este repositório.
2. Abra o arquivo `sauron.html` diretamente em qualquer navegador (Chrome, Edge, Safari, Firefox) no computador ou no celular.
3. Para testar a versão original histórica, abra `legacy/sauro-legado.html`.

---

## Tecnologias Utilizadas

- **HTML5** (estrutura semântica e `<canvas>`)
- **CSS3** (Design Tokens via Custom Properties, Flexbox, CSS Grid, temas dinâmicos via `[data-os]`)
- **JavaScript (ES6+)** (máquina de estados do simulador, `localStorage`, Web Audio API para feedback sonoro)
- **SVG Inline** (iconografia vetorial nítida sem dependência de bibliotecas externas)
