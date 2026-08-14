# 📚 Plano de Aula & Guia de Desenvolvimento: Dev Planner Anual

**Disciplina:** Desenvolvimento de Sistemas / Pensamento Computacional  
**Tema:** Planejamento Estratégico Pessoal e Desenvolvimento Frontend  
**Nível:** Intermediário  
**Carga Horária Estimada:** 4 a 6 horas (divididas em módulos)  

## 🎯 Objetivos da Aula
1. **Comportamental:** Ensinar o aluno a estruturar um planejamento de longo prazo (1 ano), dividindo metas complexas em tarefas diárias, semanais e mensais.
2. **Técnico:** Construir uma aplicação web responsiva (Single Page Application) utilizando manipulação de DOM, armazenamento local (Local Storage) e integração de bibliotecas de terceiros.

## 🛠️ Tecnologias Utilizadas
* **HTML5 & CSS3:** Estruturação semântica e estilização.
* **Bootstrap 5:** Framework CSS para criação rápida de um layout responsivo (sistema de grids e componentes).
* **JavaScript (Vanilla):** Lógica de programação, manipulação do DOM e LocalStorage.
* **FullCalendar.js:** Biblioteca JavaScript para renderização do calendário interativo.
* **Git & GitHub:** Versionamento de código e hospedagem via GitHub Pages.

---

## 🗺️ Passo a Passo do Desenvolvimento (Guia Prático)

### Passo 1: Preparação do Ambiente e Repositório
1. Crie uma pasta para o projeto e inicie o repositório (`git init`).
2. Crie a estrutura básica de arquivos:
   - `index.html`
   - `style.css`
   - `script.js`
   - `README.md` (Este arquivo!)
3. Faça o primeiro commit e conecte ao seu repositório remoto no GitHub.

### Passo 2: Estrutura Base e Bootstrap (O Esqueleto)
1. No `index.html`, insira a estrutura básica do HTML5.
2. Adicione as CDNs do **Bootstrap 5** (CSS e JS) no `<head>` e antes do fechamento do `<body>`.
3. Crie o layout utilizando o sistema de Grid do Bootstrap. Divida a tela em duas colunas principais (para telas grandes):
   - **Coluna Esquerda (ex: `col-md-4`):** Painel de controle de atividades diárias (To-Do List).
   - **Coluna Direita (ex: `col-md-8`):** Área dedicada ao Calendário Interativo.

### Passo 3: Criando o Controle de Atividades (To-Do List)
*O objetivo aqui é aplicar lógicas de CRUD (Create, Read, Update, Delete) diretamente no navegador.*
1. **HTML:** Crie um formulário simples (input de texto, seletor de tipo [diária/semanal/mensal] e botão "Adicionar"). Abaixo dele, crie uma `<ul>` vazia onde as tarefas aparecerão.
2. **JavaScript:** 
   - Crie uma função para capturar o valor do input quando o botão for clicado.
   - Crie uma função que gere elementos `<li>` dinamicamente no DOM, contendo o texto da tarefa e um botão/checkbox de conclusão.
   - **Persistência:** Utilize o `localStorage.setItem()` e `localStorage.getItem()` para salvar a matriz (array) de tarefas. Assim, ao recarregar a página, as tarefas não somem.

### Passo 4: Integração do FullCalendar.js
*Aqui entra a visualização de longo prazo (dia/semana/mês/ano).*
1. Adicione a CDN do [FullCalendar](https://fullcalendar.io/) no seu `index.html`.
2. Crie uma `<div>` vazia com um `id="calendar"` na sua coluna direita do layout.
3. No `script.js`, inicialize o calendário. Você precisará configurar as visualizações (`views`) na inicialização do script para garantir os modos: `timeGridDay`, `timeGridWeek`, `dayGridMonth` e `multiMonthYear`.
4. Configure a barra de ferramentas do calendário (`headerToolbar`) para permitir a navegação entre essas quatro visualizações.

### Passo 5: Conectando as Tarefas ao Calendário
*O diferencial do projeto: fazer as duas ferramentas conversarem.*
1. Modifique a lógica do "Passo 3". Quando uma tarefa for criada e possuir uma data atribuída, além de ir para a lista lateral, ela deve gerar um objeto de evento (`{ title: '...', start: '...' }`).
2. Utilize o método nativo do FullCalendar `calendar.addEvent()` para injetar esse objeto visualmente no calendário.
3. Salve a lista de eventos também no `localStorage` para que o calendário seja repovoado ao iniciar a aplicação.

### Passo 6: Publicação (Deploy)
1. Realize os commits finais (`git add .`, `git commit -m "Finaliza aplicação do planner"`, `git push`).
2. Acesse as configurações (Settings) do seu repositório no GitHub.
3. Navegue até a seção **Pages**, selecione a branch `main` (ou `master`) e salve.
4. Em alguns minutos, seu projeto e plano de aula estarão disponíveis publicamente na web!

---

## 💡 Dicas Didáticas para a Execução
* **Foque na Lógica:** Antes de escrever o código JS do To-Do List, desenhe o fluxo (fluxograma) de como a informação sai do Input e vai para o LocalStorage.
* **Componentização mental:** Trate a Lista e o Calendário como duas "caixas" separadas no início. Só tente conectá-las (Passo 5) quando ambas estiverem funcionando perfeitamente sozinhas.
* **Estilização:** Use o `style.css` apenas para detalhes finos (cores, bordas personalizadas, efeitos de hover). Deixe o trabalho pesado de alinhamento e espaçamento para as classes do Bootstrap (ex: `mb-3`, `d-flex`, `justify-content-between`).
