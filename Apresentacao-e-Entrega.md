# Apresentação e entrega

## Roteiro de cinco minutos

| Tempo | Conteúdo e ação |
| --- | --- |
| 0:00–0:35 | Apresentar o problema: investigar degradações comparando sinais de infraestrutura e aplicação. Explicar a proposta do AIM. |
| 0:35–1:15 | Explicar a materialização: replay AIOpsArena, OTLP, FastAPI, PostgreSQL, derivação e consulta React. |
| 1:15–2:30 | Demonstrar: iniciar replay, conferir serviço/período, observar séries, selecionar 15 s/60 s, mostrar cobertura e anotação de falha. |
| 2:30–3:20 | Apresentar o que deu certo: 282 pontos conferidos, persistência, transformação, consulta e exportação. |
| 3:20–4:20 | Apresentar dificuldades: destino incorreto do teste live, identidade das séries e diferença entre amostragem de 15 s e incrementos de 60 s. Informar limites atuais. |
| 4:20–5:00 | Mostrar a direção seguinte: validar com participantes, definir protocolo de detecção, baselines e evolução para fontes reais e segurança. |

A mensagem central é: **a equipe construiu uma jornada técnica funcional e rastreável; a eficácia de detecção e a utilidade operacional ainda serão avaliadas**.

### Percurso a mostrar

1. Abrir a interface em `http://127.0.0.1:8080`, com a composição Docker já iniciada.
2. Usar **Iniciar demonstração** na seção de replay histórico; acompanhar os pontos persistidos.
3. Mostrar serviço/instância, período em UTC e as três métricas.
4. Alternar as transformações de 15 s e 60 s e consultar a cobertura.
5. Apontar a faixa de **falha injetada**, como anotação da fonte; se houver tempo, mostrar exportação CSV.

O botão **Demonstração** da barra lateral serve aos cenários simulados; ele é diferente do botão conectado **Iniciar demonstração**. Se exibir essas áreas, identificar os dados como mock.

### Preparação e contingência

- Seguir o [README](https://github.com/fatecrl-ite004/aim/blob/main/README.md) e o [guia de execução](https://github.com/fatecrl-ite004/aim/blob/main/deploy.md).
- Configurar o dataset externo e conferir a prontidão da API/Collector antes da apresentação.
- Testar previamente o botão de início e manter um replay concluído disponível como contingência.
- Caso use capturas, produzir e conferir arquivos da execução real; algumas imagens citadas em documentos anteriores não estão presentes no checkout-base.
- Apresentar os resultados por sua fonte; não somar as contagens divergentes de testes.

O [roteiro detalhado existente](https://github.com/fatecrl-ite004/aim/blob/main/docs/apresentacoes/roteiro-p2-v1-5min.md) complementa este plano.

## Artefatos produzidos

| Artefato | Local |
| --- | --- |
| Backend funcional e testes | [system/backend](https://github.com/fatecrl-ite004/aim/tree/main/system/backend) |
| Frontend/protótipo e testes | [frontend](https://github.com/fatecrl-ite004/aim/tree/main/frontend) |
| Configuração de serviços, Collector e proxy | [infra](https://github.com/fatecrl-ite004/aim/tree/main/infra) |
| Preparação e verificação | [scripts](https://github.com/fatecrl-ite004/aim/tree/main/scripts) |
| Instalação e configuração inicial | [README](https://github.com/fatecrl-ite004/aim/blob/main/README.md) |
| Execução integrada e alternativas | [deploy.md](https://github.com/fatecrl-ite004/aim/blob/main/deploy.md) |
| Requisitos, personas, cenários, arquitetura e evidências originais | [docs](https://github.com/fatecrl-ite004/aim/tree/main/docs) |
| Documentação organizada para consulta | [Início da Wiki](Home) |

Diagramas e modelo de dados estão reunidos em [Arquitetura e dados](Arquitetura-e-Dados). A documentação original permanece preservada no repositório.

## Orientações da atividade

A apresentação deve explicar o protótipo como primeira materialização da proposta da P1, suas funcionalidades, acertos, dificuldades e direção futura. Slides são opcionais.

As datas **19/11/2026 e 26/11/2026** foram reservadas aos grupos sorteados; a data específica desta equipe não foi informada. O prazo de submissão informado é **29/11/2026 às 23:59**.

### Conferência final

| Exigência | Conferir antes de enviar |
| --- | --- |
| Código atualizado | Incluir eventuais alterações posteriores ao commit-base da documentação. |
| Protótipo funcional ou navegável | Confirmar execução no computador da apresentação e acesso ao dataset externo. |
| Documentações, diagramas e modelos na Wiki | Conferir as sete páginas, navegação e acesso às fontes vinculadas. |
| Recursos e configuração | Manter Compose, Dockerfiles, scripts e instruções de instalação acessíveis pelo README. |
| Resultados relatados | Consolidar uma bateria final por commit caso a equipe queira apresentar uma contagem única. |
| Registro da submissão | Enviar o link do repositório na tarefa da disciplina após concluir a revisão. |

**Link do repositório para a submissão:** https://github.com/fatecrl-ite004/aim

Esta Wiki não realiza o envio do link na plataforma da disciplina.


[Início](Home) · [Apresentação e entrega](Apresentacao-e-Entrega)
