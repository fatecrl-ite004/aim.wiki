# AIM — Active Intelligent Monitoring

O AIM é um projeto acadêmico de pesquisa aplicada sobre **análise multivariada de anomalias temporais em infraestruturas computacionais**. A proposta é relacionar métricas de infraestrutura e sinais de aplicações/API para apoiar a investigação humana de degradações.

A primeira materialização é uma **PoC local de replay histórico**, com transporte OTLP/HTTP Protobuf, backend FastAPI, persistência PostgreSQL e interface React. A aplicação também preserva cenários navegáveis com dados simulados para discutir a experiência futura.

## Documentação do projeto

| Página | Conteúdo |
| --- | --- |
| [Proposta e requisitos](Proposta-e-Requisitos) | Problema, público, escopo, personas, cenários e os 11 requisitos e 10 casos de uso do protótipo. |
| [Protótipo e funcionalidades](Prototipo-e-Funcionalidades) | Jornada conectada, telas simuladas e percurso de demonstração. |
| [Arquitetura e dados](Arquitetura-e-Dados) | Componentes, fluxo, tecnologias, API, métricas, modelo de dados e diagramas. |
| [Resultados e aprendizados](Resultados-e-Aprendizados) | Evidências registradas, acertos, dificuldades e limites. |
| [Próximos passos](Proximos-Passos) | Direção de desenvolvimento e avaliação da solução completa. |
| [Apresentação e entrega](Apresentacao-e-Entrega) | Roteiro de cinco minutos, artefatos e orientações para a entrega. |

## O que existe hoje

| Parte | Estado |
| --- | --- |
| Início e acompanhamento de replay pela interface | Funcional, conectado à API/PostgreSQL. |
| CPU média, taxa de respostas de sucesso e latência média | Derivadas de dados históricos persistidos, em janelas de 15 s e 60 s. |
| Consulta de cobertura, anotações e exportação CSV | Funcional na jornada histórica. |
| Serviços, sentinela, incidentes, topologia, auditoria e e-mails | Protótipo navegável com dados e ações simulados. |
| Detector de anomalias e eventual antecipação | Pesquisa e desenvolvimento futuros; sem eficácia analítica validada. |

## Equipe

| Integrante | Responsabilidade |
| --- | --- |
| Pedro Augusto de Melo Borges | Dados e integração |
| Thiago Guerra Soares | Frontend |
| João Paulo Cruz de Almeida Lima | Arquitetura da solução |

## Execução e fontes

As instruções de instalação permanecem no [README](https://github.com/fatecrl-ite004/aim/blob/main/README.md), com o percurso completo em [deploy.md](https://github.com/fatecrl-ite004/aim/blob/main/deploy.md). O dataset AIOpsArena é externo e precisa estar disponível no ambiente da demonstração.

Documentação organizada em 15/11/2026 a partir do commit `da6c09c`. Os resultados relatados pertencem às evidências registradas pela equipe; esta organização documental não representa uma nova execução de testes.
