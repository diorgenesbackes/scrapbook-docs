# Plano de aceite da F11-STORY-003

Validar o candidato integrado de `dev` por HTTP e Chromium em laboratório descartável. A F10 processa registros sintéticos com a fixture de MediaConvert e persiste variantes M4A/AAC e MP4/H.264 no S3 emulado. A entrega HTTP de loopback verifica a assinatura e a versão com OpenSSL. Usar dois responsáveis, uma conta sem vínculo, relógio do servidor controlado e itens de quatro formatos em duas páginas. [Cartão](https://trello.com/c/okE8qcyB) · [Matriz de aceite](../../spec.md#7-estratégia-de-testes) · [S30](../../../design-system/screens/S30.md)

| Critério | Cenário e resultado esperado |
| --- | --- |
| CA1 · FR-019 e FR-020 | Abrir áudio e vídeo como responsável. Observar zero concessões e zero bytes de playback antes de Reproduzir. Iniciar, pausar, buscar posição e controlar o volume quando suportado. O término mantém a lembrança selecionada. |
| CA2 · FR-019 | Percorrer Anterior e Próximo em Tudo e Depoimentos, incluindo a fronteira da página, desempate e transição entre formatos. A mídia anterior é retirada enquanto a próxima página está pendente. Voltar restaura filtro, posição e foco. Revalidar a regressão de fotos da história anterior. |
| CA3 · FR-018 e FR-020 | Conferir variante pronta do perfil ativo, duração, versão, conteúdo e expiração de até 120 s. Entregar Range válido, negar Range vencido, renovar após ação de retentar e restaurar a posição quando possível. Fechar o evento durante a reprodução e retirar o vínculo do segundo responsável em uma fixture isolada para verificar recusa de novas autorizações. |
| CA4 · FR-019 e FR-020 | Exibir estados de mídia em preparação e indisponível na galeria autorizada. Verificar ações manuais, teclado e renderização em Chromium de 320 px e Android emulado. Conferir ausência de download nos controles da página e do elemento nativo. |
