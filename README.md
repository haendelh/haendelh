# Olá, me chamo Haendel Hernan 👋

Gosto de trabalhar de ponta a ponta: da tela no Figma ao app, passando pela API, pelo banco
e pelos testes.

## 🌱 O que estou construindo: Kemi

O Kemi é uma plataforma de acompanhamento terapêutico que liga profissionais autônomos
aos seus pacientes, com app para celular e versão web. É um projeto próprio e a primeira
aplicação da OminTecnologia, empresa em fundação. O repositório é privado; abaixo está um
resumo da minha atuação de outubro a dezembro de 2026 (cerca de 185 commits e mais de
40 pull requests integrados).

Telas (com dados fictícios), arquitetura e decisões técnicas no
[portfólio do Kemi](https://github.com/haendelh/kemi-portfolio).

### 📱 App multiplataforma (Flutter)
- Telas de cadastro, ativação de conta, início, pacientes, agenda e perfil para Android, iOS e web
- Navegação com go_router e barra de navegação persistente entre as telas internas
- Animações, cabeçalhos retráteis, efeitos de transparência e desfoque, com alternativa para
  aparelhos Android mais antigos
- Retorno tátil (vibração) em erros e confirmações
- Acessibilidade: paleta revisada para contraste AA e rótulos acessíveis
- Versão web com layout responsivo para telas largas

### ⚙️ Back-end (Python + FastAPI)
- API REST com FastAPI, SQLAlchemy e migrações com Alembic sobre MySQL
- Chat em tempo real com WebSocket e Redis (pub/sub)
- Agenda com blocos de horários, exceções, remarcação e tratamento de fusos horários
- Tarefas agendadas com Celery Beat
- Controle de acesso por perfil de usuário, sempre validado no servidor

### 🧪 Qualidade
- Testes automatizados com pytest no servidor e testes de widget no app
- Testes de ponta a ponta com Cypress na versão web, rodando na integração contínua
- Trabalho por issues e pull requests, com revisão de código

### 🎨 Design e documentação
- Telas no Figma e documentos de handoff do design para o código
- Registros de decisões de arquitetura (ADRs) e de regras de negócio

## 🛠️ Tecnologias

**Front-end:** Flutter · Dart · go_router · provider<br>
**Back-end:** Python · FastAPI · SQLAlchemy · Alembic · MySQL · Redis · Celery · WebSocket<br>
**Testes:** pytest · Cypress<br>
**Infra e ferramentas:** Docker · Nginx · Git · GitHub · Figma

## 📫 Contato

- E-mail: [haendelh@gmail.com](mailto:haendelh@gmail.com)
- LinkedIn: [linkedin.com/in/haendel-hernan-65743a213](https://www.linkedin.com/in/haendel-hernan-65743a213/)
