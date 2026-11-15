# Proposta e requisitos


## Problema, proposta e escopo

### Problema e proposta

Investigar a degradação de uma aplicação exige comparar sinais distribuídos, como consumo de CPU, quantidade de respostas e latência. Observar cada série isoladamente pode dificultar a compreensão da sequência temporal e do contexto do problema.

O AIM propõe receber telemetria selecionada que o ambiente já disponibiliza, organizar as séries e apresentar evidências para a investigação. A pesquisa avaliará se a análise conjunta acrescenta valor em relação a baselines definidos para os mesmos cenários. A decisão e a mitigação permanecem com o operador.

**Título do TCC:** AIM: Uma análise multivariada de anomalias temporais em infraestruturas computacionais.

### Materialização da proposta na P2

| Camada | Escopo atual |
| --- | --- |
| Dados | Recorte histórico do AIOpsArena, Case-1, serviço `recommendationservice`. |
| Transporte | OTLP/HTTP Protobuf, diretamente à API no modo host ou via Collector na composição Docker. |
| Persistência | Pontos brutos, identidade das séries, lotes, transformações, cobertura, proveniência, eventos de referência e estado da demonstração. |
| Processamento | Derivação determinística de CPU, taxa de respostas bem-sucedidas e latência média em 15 s e 60 s. |
| Interface conectada | Início da demonstração, consulta de progresso, séries, cobertura, anotações e exportação. |
| Interface simulada | Demais fluxos do protótipo, mantidos como cenários navegáveis. |

### O que ainda depende de desenvolvimento ou avaliação

Coleta contínua em ambientes cliente, cadastro real de fontes, autenticação e RBAC, notificações reais, retenção de produção e métodos analíticos avaliados permanecem pendentes. PyTorch, LSTM, autoencoders e outras referências de ML não são componentes de inferência implementados nesta V1.

A direção futura é implantação on-premises e análise de métricas selecionadas. Logs, traces e topologia ficam fora do núcleo da primeira versão; as representações existentes no mock servem para discutir a experiência futura.

### Distinções necessárias

- **Detecção:** identificar um desvio já observado.
- **Previsão de valores:** estimar uma série futura.
- **Risco antecipado:** estimar a ocorrência de um evento dentro de um horizonte definido.
- **Associação temporal:** observar sinais em conjunto ou em sequência.
- **Causalidade:** exige evidência adicional; correlação e precedência não a demonstram.

A V1 valida um percurso técnico controlado. Seus números não medem precisão de detecção, redução de MTTR ou benefício operacional.

### Fontes

[docs/projeto/visao-e-escopo.md](https://github.com/fatecrl-ite004/aim/blob/da6c09c475a72e16fc91ce5e7dead8dfbfa065f2/docs/projeto/visao-e-escopo.md) · [docs/projeto/escopo-primeira-versao.md](https://github.com/fatecrl-ite004/aim/blob/da6c09c475a72e16fc91ce5e7dead8dfbfa065f2/docs/projeto/escopo-primeira-versao.md)

## Público e necessidades

O público técnico inicial indicado pela equipe é formado por desenvolvedores e profissionais que acompanham aplicações e investigam degradações. As personas existentes representam hipóteses para orientar o projeto; ainda não comprovam necessidades por pesquisa com usuários.

| Perfil documentado | Necessidade representada | Situação |
| --- | --- | --- |
| SRE | Comparar sinais e investigar degradações de serviços. | Próximo do uso técnico pretendido; validação direta pendente. |
| Arquiteto de soluções | Examinar confiabilidade e relações entre componentes. | Stakeholder potencial; uso direto a confirmar. |
| Liderança de suporte de produtos / SOC Lead | Triar eventos com contexto e relevância. | Hipótese de papel operacional; não representa escopo de cibersegurança. |
| Product Owner | Compreender impacto e apoiar priorização. | Stakeholder potencial; necessidade de operar a interface a confirmar. |
| Desenvolvedor | Configurar e consultar aplicações e sinais. | Público inicial indicado, ainda sem persona detalhada validada. |

### Artefatos preservados

- [Personas](https://github.com/fatecrl-ite004/aim/blob/main/docs/requisitos/personas.md): perfis, objetivos, dores e expectativas.
- [Mapas de empatia](https://github.com/fatecrl-ite004/aim/blob/main/docs/requisitos/mapas-de-empatia.md): percepção dos perfis propostos.
- [Cenários de uso](https://github.com/fatecrl-ite004/aim/blob/main/docs/requisitos/cenarios-de-uso.md): contextos de investigação e priorização.

Cenários com alertas, notificações ou antecipação expressam a proposta do produto. O comportamento disponível agora está descrito em [Protótipo e demonstração](Prototipo-e-Funcionalidades).

### Validação seguinte

Recrutar participantes técnicos, observar o percurso de consulta, verificar se compreendem fonte, entidade, tempo, cobertura e marcador de falha e registrar dificuldades. Objetivos de triagem em menos de cinco ou quinze segundos, citados no protótipo, dependem desse estudo.

## Requisitos e rastreabilidade

Esta página separa as capacidades gerais da pesquisa e os requisitos do protótipo navegável. Os identificadores `RQ` e `RF` pertencem a documentos diferentes e não devem ser renumerados ou tratados como equivalentes.

### Capacidades gerais da solução

| ID | Capacidade documentada | Situação na V1 |
| --- | --- | --- |
| RQ-01 | Receber telemetria selecionada preservando timestamps e atributos. | Replay OTLP implementado; fontes contínuas e cadastro real pendentes. |
| RQ-02 | Organizar séries para análise temporal conjunta. | Séries e derivação determinística implementadas no recorte; avaliação científica pendente. |
| RQ-03 | Exibir séries, eventos e resultados em aplicação web. | Replay conectado; demais áreas simuladas. |
| RQ-04 | Restringir acesso por perfil. | RBAC previsto; regras e implementação pendentes. |
| RQ-05 | Apoiar investigação humana sem executar remediação. | Limite do projeto preservado. |

### Os 11 requisitos e os 10 casos de uso do protótipo

| Requisito                                                            | Caso de uso                      | Implementação                                        | Condição/limite                                                                            |
| -------------------------------------------------------------------- | -------------------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| RF-01: cadastrar identificador, runtime e endpoint OTel              | UC-01: Cadastrar Serviço         | `Services.tsx`, drawer Novo serviço                  | Validação sintática real; healthcheck predefinido de 1,2 s, sem requisição externa         |
| RF-02: suspender ou desvincular serviço                              | UC-02: Desvincular Serviço       | Menu de cada linha e confirmação                     | Histórico retido no estado; aplicação real não é acessada                                  |
| RF-03: alternar sentinela global e por serviço                       | UC-03: Alternar Estado Sentinela | `Toggle`, reducer, topbar e cards                    | Pausas independentes; global não sobrescreve a individual                                  |
| RF-04: status consolidado e supervisão silenciosa                    | UC-04: Visão Geral da Malha      | `Dashboard.tsx`, `ServiceCard.tsx`                   | Conectividade, monitoramento e risco separados; objetivo <5 s requer estudo com operadores |
| RF-05: séries temporais de latência, conexões, CPU e RAM             | UC-05: Inspecionar Métricas      | `ServiceDetail.tsx`, `MetricPanel.tsx`               | Média e P99 em ms, pool, CPU %, RAM GB; períodos 5 min, 15 min, 1 hora e 24 horas          |
| RF-06: card de apontamento com origem, métrica e taxa de divergência | UC-06: Triagem de Anomalia       | `Incident.tsx`                                       | Card persistente com quatro atributos; objetivo <15 s requer estudo com operadores         |
| RF-07: janela estimada de ação                                       | UC-06: Triagem de Anomalia       | Card e atualização temporizada no Store              | Projeção simulada em dois momentos; pausa/telemetria inválida suspende avaliação           |
| RF-08: serviços dependentes afetados em cascata                      | UC-07: Visualizar Cascata        | Modal Topologia, nó selecionável e painel de sintoma | Grafo direcional, origem e reflexos; correlação não comprova causa raiz                    |
| RF-09: sinalizar normalização com timestamp                          | UC-08: Acompanhar Estabilização  | Modo simulado de normalização, banner e arquivamento | Normalização guardada por monitoramento e dados válidos; arquivar é explícito              |
| RF-10: consultar e exportar cronologia experimental                  | UC-09: Exportar Histórico Artigo | `Audit.tsx`, `domain/audit.ts`                       | Filtros reais, CSV/JSON locais e oito campos; MTTA e MTTR sem fórmula inferida             |
| RF-11: gerenciar destinatários de alertas                            | UC-10: Gerenciar E-mails Alerta  | `Notifications.tsx`                                  | Cadastro, listagem, remoção, ativação, duplicado, validação sintática e teste simulado     |

Esses UCs identificam os fluxos do protótipo. O diretório geral `docs/requisitos/casos-de-uso/` permanece reservado para especificações formais futuras da solução completa.

### Jornada conectada acrescentada na V1

| Ação | Evidência de implementação |
| --- | --- |
| Iniciar uma demonstração pela interface | `POST /api/v1/demo-runs`, com chave de idempotência e uma execução ativa por vez. |
| Acompanhar o replay | Consulta do estado da demonstração e progresso persistido. |
| Selecionar replay, serviço e instância | Listagens REST; identificadores distintos dos serviços mockados. |
| Consultar transformação de 15 s ou 60 s | Execuções completas, versionadas e selecionadas explicitamente. |
| Inspecionar cobertura e evento de referência | Tabelas, gráficos e ground truth separado. |
| Exportar brutos e derivados | CSV consultado da API/PostgreSQL, limitado ao replay e à entidade. |

Essas ações são documentação do comportamento implementado, sem criar novos IDs de requisitos aprovados.

### Decisões de design e implementação

Rotas por hash, reducer/context, persistência local do mock, dialogs nativos, estados de erro e distinção visual entre mock e conexão são decisões de implementação. Não alteram o teor dos RFs. A jornada conectada mantém timestamps históricos em UTC; o mock preserva seus exemplos em BRT.

### Fontes

[frontend/docs/REQUISITOS.md](https://github.com/fatecrl-ite004/aim/blob/da6c09c475a72e16fc91ce5e7dead8dfbfa065f2/frontend/docs/REQUISITOS.md) · [docs/requisitos/requisitos.md](https://github.com/fatecrl-ite004/aim/blob/da6c09c475a72e16fc91ce5e7dead8dfbfa065f2/docs/requisitos/requisitos.md)

## Personas, mapas de empatia e cenários

| Artefato preservado | Conteúdo |
| --- | --- |
| [Personas](https://github.com/fatecrl-ite004/aim/blob/main/docs/requisitos/personas.md) | Perfis de SRE, arquitetura de soluções, suporte operacional e produto; situação de validação. |
| [Mapas de empatia](https://github.com/fatecrl-ite004/aim/blob/main/docs/requisitos/mapas-de-empatia.md) | Dores, expectativas e percepções dos perfis propostos. |
| [Cenários de uso](https://github.com/fatecrl-ite004/aim/blob/main/docs/requisitos/cenarios-de-uso.md) | Contextos de acompanhamento, investigação e priorização. |

Esses artefatos foram produzidos como hipóteses de design. Cenários com alerta ou antecipação não comprovam que essas funcionalidades estejam implementadas. Os textos completos ficam preservados nas fontes acima; a situação atual dos fluxos está na página do protótipo.


[Início](Home) · [Apresentação e entrega](Apresentacao-e-Entrega)
