<div align="center">

# Gustavo Osório

### Automação de Processos · Dados · Soluções Internas

Transformo processos manuais em fluxos confiáveis, integro bases **SQL Server** a aplicações **Python** e **Node.js** e construo dashboards e automações que dão visibilidade e eficiência à operação.

[![GitHub](https://img.shields.io/badge/GitHub-Guosorio-181717?logo=github&logoColor=white)](https://github.com/Guosorio)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?logo=microsoftexcel&logoColor=white)

</div>

---

## 👋 Sobre mim

Sou desenvolvedor focado em resolver problemas de operação com tecnologia. Gosto de entender o processo de ponta a ponta — da origem do dado à rotina da equipe — e entregar soluções simples de usar, documentadas e fáceis de manter.

Atuo principalmente em três frentes:

- **Automação & RPA** — robôs e integrações que eliminam tarefas repetitivas, reduzem erros e liberam tempo da equipe.
- **Dados & Dashboards** — consultas SQL, consolidação de resultados e painéis que transformam números soltos em visão de gestão.
- **Aplicações internas & APIs** — sistemas web e desktop sob medida, feitos para o uso diário da operação.

## 🛠️ Tecnologias

| Categoria | Ferramentas |
| --- | --- |
| **Linguagens** | Python · JavaScript · SQL |
| **Back-end & Dados** | Flask · Node.js · Express · SQL Server · SQLite |
| **Automação** | Playwright · xlwings · Excel · integrações com sistemas web |
| **Front-end & Visualização** | HTML · CSS · Chart.js |
| **Ferramentas** | Git · GitHub · OpenPyXL · APIs REST |

## 🚀 Projetos em destaque

### 📊 Painel de Ações Massivas — [dash-acaomassiva](https://github.com/Guosorio/dash-acaomassiva)

Dashboard web que consolida os resultados de ações massivas de cobrança por carteira, permitindo acompanhar disparos, acordos, pagamentos e volumetria em uma única interface.

- API por carteira com **cache em memória, retry e timeout** para consultas pesadas
- Cobertura de 7 carteiras: Sascar, Verisure, Linx, TIM, Sem Parar (WhatsApp e E-mail) e Vivo
- Front-end responsivo com gráficos, funil e mapa
- Custo por canal centralizado em um único ponto de configuração

`Node.js` · `Express` · `SQL Server` · `JavaScript` · `Chart.js`

### 🤖 Automação Genesys Cloud — [genesys-automacao-](https://github.com/Guosorio/genesys-automacao-)

Automação RPA que exporta o relatório diário de pausas do Genesys Cloud e atualiza automaticamente a planilha que alimenta o dashboard.

- Login e exportação do relatório via **Playwright**
- Atualização da aba `Base` com **xlwings**, validação de cabeçalho e conferência antes de salvar
- Backup rotativo do Excel antes de cada alteração
- Modo `--so-excel` para reprocessar um CSV sem abrir o navegador

`Python` · `Playwright` · `xlwings` · `Excel`

### 🧾 Gerador de Mailing Thopen — 🔒 *sistema interno (repositório privado)*

Sistema web e desktop usado pela operação para gerar mailings (Carteira, Quebras, CPC e CPCA), emitir relatórios operacionais e acompanhar os mailings importados.

- Front-end **Flask + Waitress** com login, usuários e permissões
- Histórico em SQLite, geração em segundo plano e envio automático ao OLOS
- Consultas SQL validadas, filtros de estratégia e exportação em layout fixo de 57 colunas
- Janela desktop em Tkinter usando o mesmo núcleo

`Python` · `Flask` · `SQL Server` · `SQLite` · `OpenPyXL`

## 🎯 Como eu trabalho

- **Entendo o processo antes de codar:** mapeio a dor da operação e o fluxo atual antes de propor a solução.
- **Dados com segurança:** validação antes de gravar, backup e conferência de totais para não perder informação.
- **Configuração limpa:** credenciais somente em `.env`, nunca no código ou no repositório.
- **Documentação que ajuda:** cada projeto tem README com visão geral, configuração, uso e observações técnicas.

## 📬 Vamos conversar?

Estou aberto a trocas sobre **automação de processos, dados, dashboards e desenvolvimento de soluções internas**.

- GitHub: [@Guosorio](https://github.com/Guosorio)
