# 💙 Cicatriza Vida — Plataforma de Apoio à Saúde Comunitária

**Versão:** 4.0  
**Entrega 4 – Versionamento, Acessibilidade e Deploy**

---

## 📘 Descrição do Projeto
O **Cicatriza Vida** é uma aplicação web desenvolvida para promover o acesso à informação, assistência e doações voltadas a pacientes com feridas crônicas, como o pé diabético e lesões por pressão.  
Nesta quarta entrega, o foco foi consolidar todas as funcionalidades já desenvolvidas, aplicando **boas práticas de versionamento, acessibilidade e deploy**, tornando o sistema mais profissional e alinhado às diretrizes **WCAG 2.1 Nível AA**.

---

## 🎯 Objetivos da Entrega IV

A Entrega IV teve como meta aplicar padrões técnicos que transformassem o projeto em uma aplicação acessível, otimizada e pronta para publicação. Foram implementadas as seguintes etapas:

- ✅ **Controle de Versão com Git/GitHub** utilizando a estratégia GitFlow;  
- ✅ Histórico de commits semânticos e organizados;  
- ✅ Sistema de **releases com versionamento semântico**;  
- ✅ Implementação de **acessibilidade e usabilidade aprimoradas**;  
- ✅ **Otimização de performance** para ambiente de produção;  
- ✅ Preparação completa para **deploy público**.

---

## 🧩 Principais Implementações Técnicas

### 🔁 **Versionamento e Organização**
- Aplicação do **GitFlow**, com branches dedicadas a `feature`, `develop` e `main`.  
- Histórico de commits padronizado com mensagens semânticas (ex: ✨ feature, 🐛 fix, 🎨 style, 🚀 deploy).  
- Criação da **release `v1.0.0`** com changelog documentado.  
- Uso de **issues e milestones** para controle de progresso.  

### ♿ **Acessibilidade (WCAG 2.1 Nível AA)**
- Inclusão de **navegação por teclado** em todos os botões e formulários.  
- Estrutura HTML revisada com **tags semânticas** (`header`, `main`, `section`, `article`, `footer`).  
- **Contraste aprimorado** de acordo com o padrão 4.5:1.  
- Implementação de **modo escuro e alto contraste acessível**:
  - Cabeçalho amarelo-claro com textos azul-escuro;
  - Títulos em amarelo-escuro;
  - Textos e parágrafos em branco;
  - Botões azuis com textos brancos;
  - Cards e seções ajustados para leitura confortável.  
- Suporte completo a **leitores de tela** e rótulos `aria-label`.

### ⚙️ **Otimização para Produção**
- Minificação e compactação de arquivos:
  - `styles.min.css`, `theme.css`, `main.js` e `chat.js` otimizados;
- Compressão e reestruturação de imagens (`.png`, `.jpg`);
- Organização modular dos scripts e folhas de estilo;
- Scripts revisados para garantir carregamento assíncrono e leveza.  

### 💬 **Funcionalidades Interativas**
- Sistema de **chat flutuante inteligente**, com:
  - Saudações automáticas (bom dia, boa tarde, boa noite, oi, olá);
  - Respostas interativas conforme o tema solicitado (doações, inscrição, contato, voluntariado);
  - Reinício automático das conversas a cada nova página;
  - Efeitos visuais de digitação “...” para tornar o diálogo mais natural.
- Dashboard com **gráficos interativos** e métricas atualizadas.
- Botões e cards ajustados para **feedback visual** e foco acessível.

---

## 📂 Estrutura do Projeto

CicatrizaVida4/
├── css/
│ ├── base.css
│ ├── components.css
│ ├── styles.min.css
│ ├── theme.css
│ └── variables.css
├── js/
│ ├── main.js
│ ├── chat.js
│ ├── dados.js
│ ├── dashboard.js
│ ├── favoritos.js
│ └── utils.js
├── images/
├── index.html
├── cadastro.html
├── inscricao.html
├── painel.html
├── projetos.html
├── voluntario.html
├── styleguide.html
└── README.md

---

## 🌐 Deploy e Testes

O projeto está pronto para publicação e foi testado em ambiente local utilizando **Live Server** e **GitHub Pages**.  
Todos os recursos estão responsivos e funcionais em **dispositivos móveis, tablets e desktops**.

👩‍💻 Autoria
Desenvolvido por: Nandria da Silva Brizido - Academica de Ciencia da Computação
