# Próximos passos

A evolução sugerida abaixo organiza as pendências documentadas; não representa cronograma ou compromisso aprovado pela equipe.

| Prioridade sugerida | Entrega seguinte | Critério para avançar |
| --- | --- | --- |
| 1 | Consolidar evidência final da P2. | Registrar commit, ambiente, comandos, contagens e arquivos acessíveis; revisar links. |
| 2 | Validar o percurso com participantes técnicos. | Observar tarefas, compreensão das métricas/cobertura e dificuldades; registrar feedback. |
| 3 | Especificar fontes e domínio operacional. | Definir aplicações, serviço/instância/ambiente, métricas, frequência, atrasos, duplicação e retenção. |
| 4 | Definir evento-alvo e protocolo científico. | Rótulos auditáveis, partições cronológicas e critérios por ponto/evento. |
| 5 | Implementar baselines comparáveis. | Mesmos dados, condições e métricas para regras simples e métodos estatísticos. |
| 6 | Investigar modelos multivariados quando justificado. | Ajuste no treino/validação, teste futuro reservado e comparação com baselines. |
| 7 | Evoluir segurança e integração. | Autenticação/RBAC, fronteiras de rede, cadastro de fontes e isolamento especificados. |
| 8 | Evoluir operação contínua. | Definir ingestão, falhas, custos, monitoramento da própria solução e atualização de resultados. |
| 9 | Implementar notificações e ciclo de eventos. | Regras, canais, falhas e responsabilidades validados. |

## Avaliação analítica

Separar detecção de evento iniciado, previsão de valores e risco futuro. Para antecipação, definir horizonte, marco de impacto e correspondência entre alerta e evento. Evitar vazamento entre treino, validação e teste, inclusive no ajuste de normalização e limiares.

Medidas candidatas incluem precisão, recall, F1, PR-AUC quando aplicável, métricas por evento, falsos alertas por tempo, atraso/antecedência e custo. Não afirmar redução de MTTD/MTTR sem experimento próprio.

A solução futura mantém a decisão e a mitigação humanas. Um eventual LLM poderá auxiliar na apresentação de evidências, sem assumir a decisão operacional.

[Início](Home) · [Apresentação e entrega](Apresentacao-e-Entrega)
