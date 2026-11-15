# Arquitetura e dados


## Arquitetura da PoC

A composição Docker reúne banco PostgreSQL, migration, API FastAPI, OpenTelemetry Collector e frontend React servido por Nginx. O runner CLI é opcional. No caminho híbrido, API e Vite ficam no host e PostgreSQL fica no Docker; o replayer pode enviar diretamente à API.

### Componentes e responsabilidades

| Componente | Responsabilidade | Local no código |
| --- | --- | --- |
| Adaptador AIOpsArena | Ler somente o recorte aprovado e registrar hashes/proveniência. | `system/backend/aim/dataset.py` |
| Replayer / execução progressiva | Serializar amostras OTLP e enviar grupos cronológicos. | `replay.py`, `progressive.py` |
| Collector | Encaminhar OTLP/HTTP à API sem batch, fila ou compressão. | `infra/otel-collector.yaml` |
| Receiver FastAPI | Validar perfil, persistir uma requisição atomicamente e responder após commit. | `main.py`, `otlp.py`, `repository.py` |
| PostgreSQL | Manter brutos, derivações, cobertura, eventos e estado dos jobs. | `migrations/001_init.sql`, `002_demo_runs.sql` |
| Transformação | Calcular derivadas apenas sobre pontos já persistidos. | `transform.py` |
| API de consulta | Expor replay, entidades, transformações, métricas, progresso e CSVs. | `read_api.py`, `demo_api.py` |
| Frontend | Iniciar demonstração, consultar a API e renderizar as séries. | `frontend/src/` |

### Fluxo de dados

```mermaid
flowchart TD
  CSV["CSV de métricas"] --> RUN["Replayer OTLP"]
  RUN --> COL["Collector"]
  COL --> RX["Receiver FastAPI"]
  RX --> RAW[("PostgreSQL: pontos brutos")]
  RAW --> T["Transformação versionada"]
  T --> DER[("Derivadas e cobertura")]
  JSON["JSON de ground truth"] --> IMP["Importação separada"]
  IMP --> EVT[("Eventos de referência")]
  RAW --> API["API de consulta"]
  DER --> API
  EVT --> API
  API --> UI["Interface React"]
```

No modo host direto, o replayer pode acessar o receiver sem Collector. O controle da demonstração é iniciado pela interface; o diagrama acima representa o caminho das amostras e anotações.

### Garantias e limites do recorte

- Aceitação OTLP somente após commit; falha de banco não produz confirmação de sucesso.
- Reenvio idêntico não duplica pontos; conflito de conteúdo para a mesma origem é rejeitado.
- Após iniciar transformações, novos pontos devem avançar além do watermark; backfill antigo é rejeitado.
- Transformações usam snapshots persistidos e não consultam o ground truth para calcular métricas.
- A execução da demonstração usa estado PostgreSQL e lock de concorrência. Reinício marca execução interrompida como falha, preservando seu histórico; não a retoma automaticamente.
- O desenho é local e experimental. Segurança, escala e disponibilidade de produção ainda precisam ser especificadas.

Veja [Backend e API](Arquitetura-e-Dados), [Modelo de dados](Arquitetura-e-Dados) e [Diagramas](Arquitetura-e-Dados).

## Origem, derivação e interpretação das métricas

### Origem do recorte

A demonstração usa dados externos do AIOpsArena, `Case-1/Case-1`, para `recommendationservice`, instância `recommendationservice-1`. Os CSVs e o JSON de referência não estão no Git; sua distribuição/licença ainda precisa ser confirmada pela equipe.

| Papel | Série de origem | Unidade |
| --- | --- | --- |
| CPU | `container_cpu_usage_seconds_total` | segundos acumulados de CPU |
| Respostas | `istio_requests_total.grpc.200.0` | contagem acumulada |
| Duração | `istio_request_duration_milliseconds_sum.grpc.200.0` | milissegundos acumulados |

Cada série possui **94 amostras**, em passos de 15 s: **282 pontos brutos** no total. O período bruto começa em 24/06/2024 às 09:12:45 UTC; a janela de exibição é **[09:13:00, 09:36:00) UTC**. As amostras de borda/aquecimento são preservadas para reproduzir os deltas.

### Derivação após persistência

| Nome | Fórmula por intervalo | Interpretação |
| --- | --- | --- |
| `cpu_cores` | Δ segundos de CPU / Δ segundos de tempo | Média de núcleos consumidos; não porcentagem. |
| `success_response_rate` | Δ respostas 200 / Δ segundos de tempo | Taxa amostrada da série de sucesso selecionada. |
| `success_latency_mean_ms` | Δ duração acumulada / Δ respostas 200 | Latência média das respostas observadas; não p95/p99. |

`counter-rates-v1` produz 92 janelas de 15 s e 276 registros de cobertura. A evidência documentada registra 207 valores numéricos. Nem toda célula de cobertura possui valor: a latência fica indefinida quando não há incremento observado de respostas.

`counter-rates-60s-v1` combina quatro deltas contíguos e completos de 15 s em cada bucket não sobreposto de 60 s. Produz 23 buckets e 69 células de cobertura; no recorte auditado, todas possuem valor. A latência usa a razão das somas, equivalente à média ponderada pelas respostas.

### Cobertura e qualidade

| Estado | Significado |
| --- | --- |
| `complete` | Entradas necessárias válidas para o cálculo. |
| `partial` | Há parte das entradas esperadas. |
| `missing` | Faltam entradas para a janela/série. |
| `invalid` | Identidade ambígua, contador decrescente, reset ou outra inconsistência impede cálculo. |
| `not_applicable` | O valor não é definido para a situação, como latência sem incremento de respostas. |

Não há imputação de lacunas. Contador decrescente não gera delta artificial. A ausência de valor é distinta de zero numérico válido. No recorte de API, os incrementos aparecem a cada 60 s apesar da amostragem em 15 s; zero delta não prova ausência física de requisições durante cada subintervalo.

### Ground truth separado

O evento selecionado é uma falha de CPU injetada na origem, das **09:18:00 às 09:31:00 UTC**, com duração de 780 s. O JSON é importado separadamente das métricas e não participa das fórmulas. Sua faixa no gráfico não constitui detecção feita pelo AIM nem prova de causalidade.

Somente respostas de sucesso foram selecionadas: o recorte não permite taxa geral de erros. Memória, pool, percentis, modelo de previsão e alertas não são resultados conectados desta jornada.

### Rastreabilidade

Hash SHA-256, ordinal da linha, identidade da série, timestamps originais, versão/configuração da transformação, snapshot das entradas e linhagem dos derivados permitem conferir a origem do resultado. Veja [Modelo de dados](Arquitetura-e-Dados).

## Modelo físico e dicionário resumido

O schema físico implementado deve ser distinguido dos rascunhos conceituais do produto futuro. A migration `001_init.sql` contém **14 tabelas**; `002_demo_runs.sql` acrescenta **demo_run**, totalizando **15 tabelas de domínio**. O mecanismo de migrations também cria a tabela técnica `aim_schema_migration`.

### Entidades implementadas

| Tabela | Responsabilidade |
| --- | --- |
| `replay_run` | Dataset, caso, janela temporal, manifesto e estado do replay. |
| `service_entity` | Serviço vinculado ao replay. |
| `service_instance` | Instância vinculada ao serviço e replay. |
| `ingest_batch` | Lote aceito com hash do payload. |
| `source_metric_definition` | Nome, tipo, unidade, temporalidade e monotonicidade. |
| `metric_series` | Identidade semântica da série e fingerprint. |
| `raw_metric_point` | Observação original, tipo numérico, timestamp e proveniência. |
| `ground_truth_event` | Intervalo e tipo de falha injetada de referência. |
| `transform_run` | Versão, configuração, resumo e estado do processamento. |
| `observation_window` | Intervalo observado para uma instância e transformação. |
| `derived_metric_definition` | Nome e unidade de uma métrica derivada. |
| `metric_coverage` | Estado, motivo e proveniência da cobertura. |
| `derived_metric_point` | Valor numérico derivado disponível. |
| `derived_point_source` | Associação N:M entre derivado e pontos brutos usados. |
| `demo_run` | Intenção idempotente, progresso, replay associado e estado da demonstração. |

### Relação acrescentada pela migration 002

```mermaid
erDiagram
  REPLAY_RUN o|--o{ DEMO_RUN : associado
  DEMO_RUN {
    UUID demo_run_id PK
    UUID idempotency_key UK
    UUID replay_run_id FK
    TEXT status
    JSONB progress
    TEXT error_code
    TEXT error_message
    TIMESTAMPTZ created_at
    TIMESTAMPTZ started_at
    TIMESTAMPTZ completed_at
  }
```

Um job pode ainda não ter replay associado. A chave de idempotência é única; um índice parcial limita a uma demonstração `queued` ou `running` por vez.

### Dicionário resumido de campos relevantes

| Campo/conceito | Tipo e semântica |
| --- | --- |
| Identificadores de execução/entidade | UUID. |
| Timestamps de origem e limites de janela | `NUMERIC(20,0)` no PostgreSQL; strings decimais de nanossegundos nas respostas temporais. |
| `value_type`, `value_int`, `value_double` | Representação exclusiva de inteiro `BIGINT` ou `DOUBLE PRECISION`; mantém `int64` exato no bruto. |
| `resource_attributes`, `scope_attributes`, `datapoint_attributes` | JSONB; contexto OTLP original. |
| `source_file_sha256`, `source_row_ordinal` | Identificação verificável da origem; unicidade por replay impede duplicação. |
| `coverage_state`, `reason` | Qualidade/disponibilidade por métrica e janela. |
| `version`, `config`, `summary` | Reprodução e resultado de cada transformação. |
| `provenance` e `derived_point_source` | Fórmula, séries e pontos brutos que sustentam o derivado. |



## API e componentes de software

| Área | Contrato principal |
| --- | --- |
| Saúde | `GET /health/live` e `GET /health/ready`. |
| Ingestão | `POST /v1/metrics`, apenas OTLP/HTTP Protobuf do perfil V1. |
| Demonstração | `POST /api/v1/demo-runs`, com corpo `{}` e `Idempotency-Key`; consultas de estado, histórico e execução ativa. |
| Replay | Criação/listagem em `/api/v1/replays`; consulta de serviços, transformações, métricas, progresso e eventos. |
| Exportação | `export/raw.csv` e `export/derived.csv` para replay, serviço e instância selecionados; derivados também exigem transformação. |

O receiver aceita as três séries `Sum` cumulativas e monotônicas do recorte. Não é um receiver genérico para qualquer telemetria OpenTelemetry. O navegador não fornece comandos, caminhos locais ou URLs arbitrárias para iniciar a demonstração; a configuração vem do servidor.

O backend usa Python/FastAPI e psycopg. A composição contém PostgreSQL, migration, API, Collector e frontend Nginx; o runner CLI é opcional. O worker da demonstração roda em thread do processo, com estado no banco e apenas uma execução ativa por vez.

No frontend, `api/replays.ts` implementa as consultas e valida os envelopes; `ReplayEntry.tsx` inicia/acompanha a demonstração; `ReplayDetail.tsx` permite consultar versões, métricas, cobertura e exportações. A interface não implementa autenticação/RBAC real.

## Diagramas e modelos editáveis

| Artefato | Acesso |
| --- | --- |
| Fluxo de replay e ground truth separado | [Abrir draw.io](https://github.com/fatecrl-ite004/aim/blob/main/docs/arquitetura/fluxo-replay-v1.drawio) |
| Casos de uso da demonstração V1 | [Abrir draw.io](https://github.com/fatecrl-ite004/aim/blob/main/docs/diagramas/diagrama-caso-de-uso-v1.drawio) |
| MER físico da migration 001, com 14 tabelas | [Abrir draw.io](https://github.com/fatecrl-ite004/aim/blob/main/docs/diagramas/mer-v1.drawio) |
| Descrição e cardinalidades do MER original | [Consultar modelo](https://github.com/fatecrl-ite004/aim/blob/main/docs/diagramas/mer-v1.md) |
| Schema implementado | [Migration 001](https://github.com/fatecrl-ite004/aim/blob/main/system/backend/aim/migrations/001_init.sql) e [migration 002](https://github.com/fatecrl-ite004/aim/blob/main/system/backend/aim/migrations/002_demo_runs.sql) |

O MER editável existente cobre a migration 001; `demo_run`, acrescentada pela migration 002, está descrita nesta página. O gerador original não deve ser tratado como cobertura automática de migrations posteriores. Os papéis do diagrama de casos de uso são tarefas da demonstração, sem implicar RBAC implementado.

[Guia do backend e comandos CLI](https://github.com/fatecrl-ite004/aim/blob/main/system/backend/README.md) · [Guia de execução](https://github.com/fatecrl-ite004/aim/blob/main/deploy.md) · [Glossário](https://github.com/fatecrl-ite004/aim/blob/main/docs/projeto/glossario.md)


[Início](Home) · [Apresentação e entrega](Apresentacao-e-Entrega)
