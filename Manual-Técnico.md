# Manual Técnico

Este documento detalha as especificações técnicas, padrões de codificação e a arquitetura de software utilizada nos projetos da **Fundação Blockstep**. 

---

## 1. Stack Tecnológica
Para garantir a performance e a simplicidade (conforme o Padrão de Qualidade), utilizamos tecnologias de "Front-end Nativo":
* **Linguagem de Estrutura:** HTML5 Semântico.
* **Estilização:** CSS3 Moderno (Variáveis e Flexbox/Grid).
* **Interatividade:** JavaScript Vanilla (ES6+), evitando bibliotecas pesadas.
* **Hospedagem:** Vercel (Deployment Contínuo via GitHub).

## 2. Padrões de Design
Nossas interfaces seguem a diretriz visual de alta legibilidade:
* **Tipografia:** Utilização obrigatória da família de fontes **Inter**.
* **Estilo Visual:** *Glassmorphism* (efeito de vidro) com o uso de `backdrop-filter: blur()`.
* **Cores:** Paleta neutra para evitar fadiga visual em ambiente escolar.

## 3. Estrutura de Pastas
Os repositórios da fundação devem seguir esta organização hierárquica:
```text
/
├── assets/          # Imagens, ícones e logotipos
├── css/             # Arquivos de estilização
├── js/              # Scripts e lógica de programação
├── html/            # Páginas secundárias (ex: repositorio.html)
└── index.html       # Ponto de entrada principal