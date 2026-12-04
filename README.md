<h1 align="center">📚 Prof-Adm</h1>

<p align="center">
  Gestão de alunos, contratos, horas-aula e finanças para professores particulares.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-em%20produ%C3%A7%C3%A3o-brightgreen?style=flat-square" alt="Status" />
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 21" />
  <img src="https://img.shields.io/badge/Spring_Boot-4-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Thymeleaf-005F0F?style=flat-square&logo=thymeleaf&logoColor=white" alt="Thymeleaf" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
</p>

> ⚠️ O código-fonte é privado (o sistema guarda dados reais de alunos e cobranças). Este repositório apresenta o sistema, a arquitetura, as decisões técnicas e as telas. **Posso mostrar o código e o sistema rodando em uma conversa ou entrevista.**

## ⚡ Em resumo

- **Sistema real em produção**, usado todos os dias por uma professora de inglês, com cobranças reais via Asaas.
- **Back-end Java 21 + Spring Boot 4**, PostgreSQL, **33 migrações Flyway**, **225+ testes automatizados** (JUnit 5 + Testcontainers) e CI no GitHub Actions.
- **Eu fiz tudo**: levantamento de requisitos com a usuária, modelagem, código, deploy em VPS (Docker + Caddy/HTTPS), backup e suporte.
- Regras de negócio não triviais: contratos com adendos, saldo de horas, reposições, feriados e recessos, duplas e grupos, conciliação de pagamentos.

---

## 📖 Sobre o projeto

Professores particulares costumam controlar alunos, pacotes de aulas, reposições e pagamentos em planilhas, cadernos e conversas de WhatsApp. Com o tempo, fica difícil saber quantas horas cada aluno ainda tem, quem está em atraso e quanto realmente sobrou no mês.

O **ProfAdm** nasceu para resolver isso para uma professora de inglês real, que já usa o sistema no dia a dia. Ele junta matrícula, contrato, cronograma de aulas, cobrança e financeiro em um só lugar. O próximo passo é evoluir o projeto para um **SaaS** para outros professores.

## ✨ Funcionalidades

**Alunos e contratos**
- 👩‍🎓 Cadastro de alunos e responsáveis financeiros (pessoa física ou jurídica, com validação de CPF/CNPJ)
- 📦 Pacotes de aulas com opções de parcelamento e tipo de atendimento
- 📝 Matrícula que gera o **contrato** automaticamente (Google Docs e PDF), com adendos, renovação e cancelamento com multa
- 🕓 Ciclo de vida completo do contrato, com histórico de cada alteração
- 👥 **Duplas e grupos**: cronograma conjunto, alterações que valem para todos os alunos e adendo automático

**Aulas**
- 📅 Geração automática do **cronograma de aulas** a partir da agenda do contrato
- ⏱ Controle de **saldo de horas**, reposições, aulas canceladas e crédito de horas
- ⚠️ Regras de tolerância para atrasos
- 🎄 Calendário que pula feriados nacionais, Carnaval e **recessos configuráveis**

**Financeiro**
- 💳 Integração com o **Asaas**: cobranças por PIX e boleto, sincronização de pagamentos, saldo e extrato
- 📈 Entradas e despesas por categoria, forma de pagamento e taxas, incluindo **despesas recorrentes**
- 📊 Dashboard e **relatório anual do MEI**: limite de faturamento usado, taxas do Asaas, estimativa de IRPF e exportação em CSV
- 📄 Exportação de documentos em PDF

**Segurança e operação**
- 🔐 Login com **verificação em duas etapas (TOTP)**, códigos de recuperação, "confiar neste dispositivo" por 30 dias e bloqueio após tentativas erradas
- 🗑 Lixeira e histórico de cadastros
- 💾 Backup automático do banco e dos arquivos, com cópia externa no Google Drive

## 📸 Telas

| Dashboard | Matrícula |
|---|---|
| <img src="site/assets/dashboard.webp" alt="Dashboard" /> | <img src="site/assets/matricula.webp" alt="Matrícula" /> |
| **Relatório anual do MEI** | **Novo aluno** |
| <img src="site/assets/relatorio.webp" alt="Relatório anual" /> | <img src="site/assets/aluno.webp" alt="Novo aluno" /> |
| **Responsável financeiro** | **Receitas** |
| <img src="site/assets/responsavel.webp" alt="Responsável financeiro" /> | <img src="site/assets/receita.webp" alt="Receitas" /> |
| **Despesas** | |
| <img src="site/assets/despesa.webp" alt="Despesas" /> | |

## 🏗 Arquitetura

```mermaid
flowchart LR
    U[Navegador] -->|HTTPS| C[Caddy]
    C --> A[Spring Boot<br/>Thymeleaf + MVC]
    A --> DB[(PostgreSQL<br/>Flyway)]
    A -->|cobranças e baixas| AS[API Asaas]
    A -->|contratos| G[Google Docs API]
    B[Backup diário] --> DB
    B --> D[Google Drive]
```

Modelo central (simplificado):

```mermaid
erDiagram
    ALUNO }o--o{ CONTRATO : "matriculado em"
    PAGADOR ||--o{ CONTRATO : "responsável financeiro"
    CONTRATO ||--o{ PARCELA : tem
    CONTRATO ||--o{ AULA_PREVISTA : "cronograma"
    CONTRATO ||--o{ ADENDO : "alterações"
    GRUPO ||--o{ CONTRATO : "aulas juntas"
    PARCELA }o--|| COBRANCA_ASAAS : "espelha"
```

Monólito modular em **Spring Boot**, organizado por domínio (pacote por funcionalidade):

```
br.com.profadm
├── aluno          cadastro de alunos
├── pagador        responsáveis financeiros (CPF/CNPJ)
├── pacote         pacotes de aulas e parcelamento
├── contrato       matrícula, parcelas, adendos, histórico e PDF
├── cronograma     geração de aulas e saldo de horas
├── asaas          cobranças, sincronização, saldo e extrato
├── entrada        receitas
├── despesa        despesas
├── relatorio      relatório anual
├── dashboard      indicadores
├── google         OAuth e geração de contratos no Google Docs
├── usuario        usuários, 2FA (TOTP) e bloqueio de login
└── seguranca      Spring Security
```

- **Back-end:** Java 21, Spring Boot 4 (Web MVC, Data JPA, Security, Validation, Mail, Actuator)
- **Front-end:** Thymeleaf renderizado no servidor, HTML/CSS/JS
- **Banco:** PostgreSQL, com **33 migrações versionadas no Flyway**
- **Integrações:** API do Asaas (pagamentos) e Google Docs API (contratos)
- **Testes:** JUnit 5 e **Testcontainers** com PostgreSQL real (225+ testes automatizados)
- **Infra:** Docker Compose em VPS Linux, **Caddy** com HTTPS automático e serviço de backup diário

## 🧠 Decisões técnicas

- **Monólito modular em vez de microsserviços:** uma professora usando hoje e deploy simples numa VPS de baixo custo. A separação por domínio deixa o caminho aberto para multi-inquilino (SaaS).
- **Thymeleaf em vez de SPA:** menos código, telas rápidas e segurança de sessão nativa do Spring.
- **Flyway:** o esquema evoluiu em 33 migrações versionadas, aplicadas automaticamente na subida da aplicação. O banco de produção nasce do zero com um único deploy.
- **2FA próprio com TOTP:** compatível com Google Authenticator e Authy, sem depender de serviço externo. Inclui códigos de recuperação e a opção de confiar no dispositivo por 30 dias (cookie assinado e invalidado quando a senha muda).
- **Asaas:** integração desenvolvida e testada no sandbox, hoje rodando com a conta real. A sincronização lê as cobranças e dá baixa nos pagamentos dentro do sistema.
- **Backup com restauração testada:** dump diário do banco e dos arquivos, com cópia externa no Google Drive.

## 🧗 Desafios e aprendizados

- **Regra de negócio que muda com o uso real.** Adendos, renovação, aulas de dupla e recessos surgiram de pedidos reais da professora. Aprendi a modelar para mudar: regras isoladas em serviços, cobertas por testes, e o histórico de cada contrato guardado como eventos.
- **Dinheiro e consistência.** Cobrança e baixa de pagamento têm que bater com o Asaas. Usei transações, operações idempotentes na sincronização e telas de pendências para o que não conciliou sozinho.
- **Operações em grupo, tudo ou nada.** Alterar o cronograma de uma dupla mexe em vários contratos; ou tudo é gravado, ou nada.
- **Entrega contínua com segurança.** Cada mudança vai por pull request, com a suíte de testes (incluindo banco real via Testcontainers) verde antes do deploy.
- **Produto de verdade:** ouvir a usuária, priorizar, errar e corrigir rápido.

## 🤖 Uso de IA

Uso o Claude como assistente de programação (revisão, geração de rascunhos de código e testes). Eu defino os requisitos, reviso cada pull request, valido o comportamento com a usuária e respondo pelas decisões de arquitetura.

## 🛣 Próximos passos

- [ ] Multi-inquilino (vários professores na mesma instância)
- [ ] Trilha de aprendizagem: material próprio do professor ou trilha pronta
- [ ] Portal do aluno para ver aulas e pagamentos
- [ ] Recuperação de senha por e-mail
- [ ] Landing page e planos de assinatura

## 👨‍💻 Autor

**Paulo Júnior**, desenvolvedor Java e Flutter.

[![GitHub](https://img.shields.io/badge/GitHub-PauloFOJr-181717?style=flat-square&logo=github)](https://github.com/PauloFOJr)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Paulo_Júnior-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/paulofojunior)
