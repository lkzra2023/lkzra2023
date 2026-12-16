<h1 align="center">Olá, eu sou o LKzRA 👋</h1>

<p align="center">
  <b>Construo sistemas que tiram a operação do papel e colocam para rodar no automático.</b><br>
  SaaS multi-tenant · Automação de WhatsApp · Agentes de IA · Integrações · Painéis de indicadores
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=flat&logo=nestjs&logoColor=white" alt="NestJS">
  <img src="https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white" alt="MongoDB">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white" alt="Redis">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat&logo=anthropic&logoColor=white" alt="Claude Code">
</p>

---

## 🧭 O que eu faço

Trabalho na ponte entre **a operação de uma empresa e o software**: entendo como a equipe trabalha de verdade,
desenho o fluxo, construo o sistema e acompanho até ele rodar em produção. Uso IA (Claude Code) como copiloto
de engenharia, com processo controlado: análise → mudança local → testes → revisão → deploy só com autorização.

- 🏥 Hoje conduzo a evolução de uma **plataforma SaaS de relacionamento e vendas para redes de clínicas
  odontológicas**, em produção.
- 🤖 Coloco **agentes de IA** para conversar com clientes **com travas no código**, não só no prompt.
- 🔌 Integro WhatsApp, Instagram, Messenger, telefonia e sistemas de gestão.
- 📊 Transformo dados da operação em **indicadores e alertas** que a equipe usa no dia a dia.

## 🌱 Código aberto e comunidade

### [CRM Inova Community](https://github.com/lkzra2023/crm-inova-community) · *meu primeiro projeto aberto*

<p>
  <a href="https://github.com/lkzra2023/crm-inova-community/actions/workflows/ci.yml"><img src="https://github.com/lkzra2023/crm-inova-community/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/lkzra2023/crm-inova-community/stargazers"><img src="https://img.shields.io/github/stars/lkzra2023/crm-inova-community?style=flat&color=yellow" alt="Estrelas"></a>
  <a href="https://github.com/lkzra2023/crm-inova-community/labels/good%20first%20issue"><img src="https://img.shields.io/github/issues/lkzra2023/crm-inova-community/good%20first%20issue?label=good%20first%20issues&color=7057ff" alt="good first issues"></a>
  <a href="https://github.com/lkzra2023/crm-inova-community/blob/main/LICENSE"><img src="https://img.shields.io/badge/licen%C3%A7a-AGPL--3.0-blue" alt="AGPL-3.0"></a>
</p>

CRM simples e livre para pequenos negócios que vendem e atendem pelo WhatsApp: funil com valor da negociação,
contatos com histórico, agenda, tarefas, equipe e chat com respostas rápidas. Em português e inglês, roda com
um comando e sem banco de dados para testar.

**Quer aprender ajudando?** O projeto foi organizado para quem está começando:
- 🧩 escolha uma [tarefa para iniciantes](https://github.com/lkzra2023/crm-inova-community/labels/good%20first%20issue) — cada uma diz em que arquivo mexer;
- 💬 tire dúvidas e traga ideias nas [Discussions](https://github.com/lkzra2023/crm-inova-community/discussions);
- 📖 o [guia de contribuição](https://github.com/lkzra2023/crm-inova-community/blob/main/CONTRIBUTING.md) explica tudo do zero, e a revisão é feita com paciência.

Se o projeto for útil para você, deixe uma ⭐ — é o que ajuda mais gente a encontrá-lo.

`TypeScript` `NestJS` `React` `MongoDB` `WhatsApp (WAHA)` `Docker`

## 🚀 Projetos

### Orquestra System 2.0 · CRM e relacionamento para clínicas · *em produção*

SaaS multi-tenant que acompanha o paciente do primeiro contato até o fechamento do tratamento.
- Funil automático por WhatsApp com réguas de mensagens, confirmações de consulta e recuperação de faltas.
- Régua de negociação de orçamentos com **agente de IA** que abre e conduz a conversa e passa o caso para a equipe
  quando o assunto é valor ou condição. A IA é impedida pelo código de prometer preço ou desconto.
- Chat único para WhatsApp, Instagram e Messenger; campanhas; discador; quadros kanban por equipe; painéis de metas.
- Integração com o sistema de gestão da clínica (agenda, orçamentos, cobrança).
- Engenharia por trás:
  - isolamento por empresa e por clínica;
  - fila de trabalhos com idempotência, para nunca repetir uma mensagem;
  - proteção contra banimento de número;
  - fuso horário da clínica em toda decisão;
  - testes controlados em produção.

`NestJS` `React` `MongoDB` `Redis/BullMQ` `MinIO` `WhatsApp (WAHA e Cloud API)` `Anthropic` `Docker`

### Orquestra Odonto BI · analista de indicadores · *em produção*

Conector que lê os dados do sistema de gestão de cada clínica, guarda numa base própria, calcula os indicadores de
hoje, semana e mês, classifica cada um em **abaixo / na média / acima** e gera sugestões de ação.

`Python` `Docker` `pytest`

### Orquestra Performance · gestão e processos de redes de clínicas · *meu produto*

Camada de gestão que liga processo, execução, medição, desvio, sinal, gargalo, causa, plano de ação e remedição.
Cada conclusão tem evidência, o histórico não se sobrescreve e o sistema aponta, mas quem confirma o gargalo
é uma pessoa.

**Academia de Cursos**
Plataforma de cursos em vídeo para quem atende, vende e gerencia em clínicas, organizada em módulos e aulas:
do primeiro contato ao follow-up, negociação e objeções, avaliação e procedimentos, perfil comportamental e gestão.

`Python` `Frappe` `ERPNext`

### SaaS para barbearias · *produto próprio, em desenvolvimento*
Plataforma white-label e multi-tenant para barbearias, feita para ser vendida a muitas casas com a marca de cada uma.

`Next.js` `TypeScript` `Tailwind CSS` `PostgreSQL` `Drizzle` `Vitest` `Playwright`

### Sites e landing pages para negócios locais
Sites rápidos, com o conteúdo real do negócio e o WhatsApp como botão de conversão.

- **Brião Preparações** · 🔗 [briaopreparacoes.netlify.app](https://briaopreparacoes.netlify.app)

`HTML` `CSS` `JavaScript` `Netlify` `Playwright`

## 🛠️ Como eu trabalho

- **Produção é sagrada:** nada vai ao ar sem teste e sem autorização, e todo deploy tem plano de volta.
- **Toda entrega termina em relatório:** o que foi feito, como foi conferido, o que mudou e como desfazer.
- **Dado de paciente é protegido:** isolamento por clínica, acesso por perfil e nada sensível fora do sistema.

<p align="center"><i>Boa parte do meu trabalho está em repositórios privados de empresas e clientes.<br>
O que é aberto está no <a href="https://github.com/lkzra2023/crm-inova-community">CRM Inova Community</a> — contribuições são bem-vindas.</i></p>
