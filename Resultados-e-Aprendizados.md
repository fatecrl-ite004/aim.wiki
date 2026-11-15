# Resultados e aprendizados


## Testes e evidências registradas

Esta página consolida **resultados registrados no repositório**. Nenhuma nova bateria de backend, frontend ou integração foi executada para redigir a Wiki.

### Evidência funcional da V1

| Verificação registrada | Resultado documentado | O que sustenta |
| --- | --- | --- |
| Comparação da origem com PostgreSQL | 282 pontos, três séries, sem pontos faltantes/extras ou valores divergentes. | Fidelidade do recorte transportado e persistido. |
| Transformação de 15 s | 92 janelas, 276 registros de cobertura e 207 valores numéricos. | Derivação e ausência explícita de valores quando não definidos. |
| Transformação de 60 s | 23 buckets, 69 células de cobertura com valores. | Agregação dos quatro deltas completos por bucket. |
| Demonstração pela interface | Execução concluída em 12/12 lotes e 282 pontos. | Acionamento e acompanhamento do percurso conectado. |
| Reinício | Relatos de preservação de contagens/hashes e recuperação do histórico. | Persistência no ciclo local documentado. |
| API/UI/CSV | Consulta real de dados e exportações registradas. | Acesso aos dados persistidos. |

Esses resultados validam integração controlada. Não validam eficácia de detecção, antecipação, causalidade ou benefício para equipes em produção.

### Registros de testes de 12/11/2026

Há dois relatos com contagens diferentes. Eles são preservados separadamente porque não há um recibo único versionado que permita reconciliar todas as contagens.

| Fonte | Backend | Unitários frontend | E2E | Integração live | Build |
| --- | --- | --- | --- | --- | --- |
| Testes de desenvolvimento | 36 aprovados | 27 aprovados | 11 aprovados | 1 aprovado contra Docker | Aprovado |
| Demonstração pela interface | 47 aprovados | 27 aprovados | 8 aprovados | 1 aprovado contra Docker | Aprovado |

Não somar os números: pode haver sobreposição, alteração de escopo ou momentos diferentes. A causa da divergência não está estabelecida no material disponível. Para a apresentação, usar os resultados funcionais verificáveis e indicar a necessidade de consolidar uma bateria final identificada por commit.

### Cobertura presente no código de testes

| Área | Exemplos de comportamento verificado |
| --- | --- |
| Backend | Transformações e cobertura; OTLP; identidade e tipo numérico; exports; idempotência, concorrência, falha e reconciliação de demonstrações. |
| Domínio frontend | Pausas, normalização, arquivamento, validações, filtros, persistência e serialização. |
| Replay frontend | Precisão temporal, lacunas, contadores e envelope das respostas. |
| Playwright | Navegação, seleção de versão, exportações, atualização sem perder valores/rolagem, estados de erro e comportamento móvel. |
| Integração live | Consulta do frontend/API reais e comparação de métricas/exportações do replay. |

Alguns testes exigem banco, serviços e dataset externos. Testes com respostas controladas não substituem uma execução integrada.

### Como repetir

No PowerShell, após preparar dependências e serviços:

```powershell
$env:PYTHONPATH = 'system/backend'
.\.venv\Scripts\python.exe -m pytest system/backend/tests -p no:cacheprovider -q
Push-Location frontend
npm.cmd test
npm.cmd run build
npm.cmd run test:e2e
$env:AIM_FRONTEND_BASE_URL = 'http://127.0.0.1:8080'
npm.cmd run test:live
Pop-Location
```

O teste live exige a composição pronta e dados de replay disponíveis; `AIM_LIVE_REPLAY_ID` permite fixar o replay. Para a verificação híbrida integrada, consultar `scripts/verify-v1.ps1`; a opção `-Restart` reinicia o banco Compose e não se aplica ao PostgreSQL externo instalado no host.

### Fontes

[docs/evidencias/v1/testes-desenvolvimento-2026-11-12.md](https://github.com/fatecrl-ite004/aim/blob/da6c09c475a72e16fc91ce5e7dead8dfbfa065f2/docs/evidencias/v1/testes-desenvolvimento-2026-11-12.md) · [docs/evidencias/v1/demonstracao-pela-interface-2026-11-12.md](https://github.com/fatecrl-ite004/aim/blob/da6c09c475a72e16fc91ce5e7dead8dfbfa065f2/docs/evidencias/v1/demonstracao-pela-interface-2026-11-12.md)

Os recibos locais mencionados nas evidências não estão incorporados ao Git. A existência de um caminho citado não significa que o arquivo esteja disponível ao avaliador.

## Acertos, dificuldades e aprendizado

### O que deu certo

| Acerto | Resultado concreto |
| --- | --- |
| Integração vertical | Uma jornada completa conecta origem, OTLP, banco, processamento e interface. |
| Fidelidade da ingestão | O registro de validação compara 282 pontos de origem com os persistidos sem divergência. |
| Rastreabilidade | Hashes, ordinais, snapshots, versões e linhagem permitem examinar a origem dos resultados. |
| Demonstração acionada na UI | O botão inicia uma execução nova e o detalhe acompanha marcos persistidos. |
| Separação de dado e rótulo | Ground truth entra como anotação, sem contaminar cálculo ou ser apresentado como detecção. |
| Tratamento de cobertura | Ausência, reset, zero válido e valor indefinido permanecem distintos. |
| Histórico | Replays e resultados permanecem no banco durante os reinícios documentados. |
| Protótipo navegável | Os fluxos de interface materializam a proposta e permitem discutir o uso futuro. |

### Problemas e dificuldades registrados

| Situação | Impacto ou risco | Tratamento/limite atual |
| --- | --- | --- |
| Teste live apontou para Vite/API host anteriores à reconstrução Docker. | Encontrou uma seleção padrão divergente. | O destino foi fixado em `AIM_FRONTEND_BASE_URL=http://127.0.0.1:8080`; a execução final contra Docker passou. |
| Atributos de proveniência podem fragmentar a identidade da série. | Cada amostra poderia ser tratada como uma série artificial. | Identidade semântica separa atributos técnicos, como ordinal/hash, dos dados que identificam a série. |
| Amostragem em 15 s, com incrementos de API em 60 s. | Interpretar zero delta como ausência física de tráfego seria incorreto. | Exibição fiel de 15 s, agregação de 60 s e explicação de “sem incremento observado”. |
| Recorte contém somente respostas 200. | Não permite taxa geral de erros nem percentis. | A interface apresenta taxa de sucesso selecionada e média, com limites explícitos. |
| Registros de testes divergem nas contagens. | Dificulta apresentar um resultado final único. | A Wiki preserva as fontes; é necessária consolidação final por commit. |
| Algumas imagens e referências citadas não estão no checkout. | A documentação pode levar a recursos indisponíveis. | Wiki usa os diagramas editáveis existentes e não depende das capturas ausentes. |

### O que não foi entregue nesta etapa

Detector/modelo validado, antecipação medida, RBAC, coleta contínua de clientes e envio real de notificações não fazem parte da capacidade funcional atual. A rota sem Docker é documentada, mas o guia informa que não foi executada de ponta a ponta no ambiente de origem por falta de PostgreSQL/Collector locais.

Esses itens devem ser apresentados como limites e trabalho futuro. Não há evidência para descrevê-los como tentativas concluídas que falharam.

### Aprendizado da etapa

Materializar a proposta exigiu primeiro garantir identidade, temporalidade, cobertura e persistência dos dados. A interpretação analítica depende dessa base e de um protocolo de avaliação separado da demonstração técnica.

[Início](Home) · [Apresentação e entrega](Apresentacao-e-Entrega)
