# Protótipo e funcionalidades

## Jornada funcional: replay histórico

**Pré-condição:** ambiente iniciado, PostgreSQL e API prontos, dataset externo configurado e Collector disponível no modo Docker completo. Consulte [Instalação e execução](https://github.com/fatecrl-ite004/aim/blob/main/deploy.md).

1. Abra `http://127.0.0.1:8080` no modo Docker.
2. Em **Visão geral → Replay histórico AIOpsArena**, clique em **Iniciar demonstração**.
3. Acompanhe lotes e pontos persistidos. A aplicação abre o detalhe quando as primeiras séries ficam disponíveis.
4. Confira fonte, caso, serviço, instância e período histórico em UTC.
5. Observe CPU média em núcleos, respostas bem-sucedidas por segundo e latência média das respostas 200.
6. Selecione a transformação **Fiel · 15 s** ou **Agregada · 60 s**.
7. Consulte valores e cobertura por intervalo. Uma lacuna ou valor indefinido interrompe a curva.
8. Examine a **Falha de CPU injetada** como anotação da fonte, importada separadamente.
9. Exporte pontos brutos completos e métricas derivadas em CSV.
10. Volte à visão geral para consultar execuções anteriores. Nova demonstração cria outro replay sem apagar o histórico.

**Pausar acompanhamento** interrompe a atualização do detalhe para inspeção; não pausa o envio no servidor. Selecionar uma transformação manualmente também pausa o acompanhamento automático. Retome com **Acompanhar ingestão**.

## Percursos do protótipo navegável

| Área | Como demonstrar | Natureza |
| --- | --- | --- |
| Visão geral da malha | Ver cards e alternar sentinela global ou individual. | Estado simulado. |
| Serviços | Cadastrar identificador/runtime/endpoint, validar entradas e desvincular. | Cadastro local; sem chamada ao endpoint informado. |
| Detalhe de serviço | Alterar período e consultar latência, conexões, CPU e RAM. | Séries fictícias. |
| Incidente | No menu Demonstração, selecionar Incidente ativo; abrir topologia e logs/traces. | Cenário de UX; integrações simuladas. |
| Estabilização | Simular sinais normalizados e arquivar explicitamente. | Chegada de sinais simulada; mitigação permanece externa. |
| Auditoria | Filtrar e exportar CSV/JSON. | Download real de registros simulados. |
| Notificações | Gerenciar destinatários e disparar teste. | Resposta predefinida; nenhum e-mail é enviado. |

O botão **Demonstração** da barra lateral reinicia cenários locais do mock. **Iniciar demonstração**, na seção de replay, dispara o percurso conectado. São controles distintos.

## Estados de falha e contingência

API indisponível, lista vazia e transformação pendente são informadas na jornada conectada. Uma falha de conexão não é substituída por dados fictícios. Para apresentar, mantenha um replay concluído acessível e identifique qualquer uso do mock.

A jornada demonstra transporte, persistência, transformação e consulta; não demonstra alertas produzidos por ML ou antecipação de incidentes.

## Interface e decisões de implementação

O frontend usa React 19, TypeScript, CSS e Vite. Rotas por hash permitem navegação entre visão geral, serviços, detalhe, auditoria, notificações e replay. O mock usa reducer/context e `localStorage`; o replay consulta a API e mantém os dados no PostgreSQL.

A direção visual é desktop, com superfícies neutras e cores acompanhadas de texto/símbolos: azul para ações, verde para sucesso, âmbar para atenção e vermelho para criticidade. Há adaptação básica a telas menores, dialogs nativos e consulta dos gráficos por foco/setas. Essas decisões não equivalem a validação formal de acessibilidade ou usabilidade.

A jornada conectada valida os identificadores de replay, serviço, instância e transformação, preserva o período original em UTC e mantém os valores anteriores enquanto aguarda uma nova consulta. Falha da API não ativa dados simulados como substituição.

[Referência visual no Figma](https://www.figma.com/design/qnyP4YsWrH0l6ZzrqvcEjH) · [Documentação do frontend](https://github.com/fatecrl-ite004/aim/blob/main/frontend/README.md)


[Início](Home) · [Apresentação e entrega](Apresentacao-e-Entrega)
