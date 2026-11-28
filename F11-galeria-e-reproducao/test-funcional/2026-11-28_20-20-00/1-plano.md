# Plano de aceite da F11-STORY-004

Validar o candidato integrado em `dev` com dois responsáveis, dados sintéticos, duas réplicas, relógio controlado, PostgreSQL e Chromium. Preparar versões de foto, áudio e vídeo pelo processamento local da F10 com serviços gerenciados emulados. Conferir rotas e comportamento do navegador após reagendar a abertura no formulário da F03. [Cartão](https://trello.com/c/3v8BqHGT) · [Critérios da F11](../../spec.md#7-estratégia-de-testes) · [S28](../../../design-system/screens/S28.md)

| Critério | Cenário e resultado esperado |
| --- | --- |
| CA1 · FR-018 | Com áudio em reprodução na primeira aba, reagendar na segunda. Reter a primeira resposta de status e observar a suspensão imediata do player. Liberar o status e conferir a contagem e a recusa de página, detalhe e emissão. Repetir com foco, página preservada, resposta antiga e perda de identidade ou vínculo. |
| CA2 · FR-018 e FR-020 | Emitir a concessão antes de fechar, usar Range durante a janela e mudar o relógio após começar uma transferência. A assinatura conserva o prazo original de até 120 s. Um Range novo recebe recusa após o vencimento. Registrar a transferência já iniciada e conferir que a API não renova. |
| CA3 · FR-019 e FR-020 | Continuar a paginação em outra réplica e confirmar rejeição em outra conta ou outro ambiente. Trocar o assinador e verificar o vencimento de cada emissão. Conferir dimensões fixas em métricas e ausência de conteúdo privado nos sinais do laboratório. |
| CA4 · FR-018 a FR-020 | Medir a API local de página, detalhe e concessão com p95 até 500 ms. A etapa publicada deve comprovar variantes da F10 real, leitura, reprodução, anonimato, isolamento por evento e controles efetivos de CloudFront, S3 e KMS, com transferência medida separadamente. |
