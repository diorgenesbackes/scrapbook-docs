# E2E do reagendamento da abertura em dev

A execução independente de 28/11/2026 usou serviço `07c98de`, UI `3382c5c`, testes `ed8ce73`, docs `75401f2`, infraestrutura `84e1424` e Liquibase `ac0e851`. Aplicou Liquibase em PostgreSQL descartável e processou fotos JPEG, áudio M4A/AAC e vídeo MP4/H.264 em fixture da F10 com S3 e MediaConvert emulados. A entrega assinada usou uma borda HTTP de loopback. [Entrega](../delivery/f11-story-004.md)

```sh
DOCKER_CONTEXT=colima-scrapbook-f10-validation TMPDIR=/private/tmp python3 -B gallery_closure_stack.py --browser
```

O runner concluiu em 42,659 s com dois cenários Playwright aprovados, no Chromium desktop e no Android emulado. A segunda aba confirmou pelo formulário da F03. A primeira, com reprodução em curso, entrou em verificação, pausou e removeu as fontes antes da resposta de status. Depois da resposta, voltou à contagem regressiva sem galeria nem player. Os pedidos de página, detalhe e concessão receberam HTTP 403. O teste simulou o retorno do cache de navegação com eventos de página persistida e foco.

O ensaio HTTP mudou de réplica em uma paginação de 10 + 2 itens, conferiu duas identidades e isolou outro nome de aplicação. Confirmou a coexistência de dois assinadores, o vencimento original, o bloqueio de nova concessão e a recusa de um Range novo após a expiração. A transferência iniciada antes do prazo completou e manteve o hash depois do avanço do relógio de teste.

Quatro arquivos de testes de componente passaram com 46 casos, incluindo respostas antigas, foco e retorno do cache, perda de sessão e revalidação antes de mostrar o conteúdo. O projeto descartável terminou com zero contêineres, redes ou volumes residuais. As evidências brutas ficaram no laboratório. [Plano de aceite](../test-funcional/2026-11-28_20-20-00/1-plano.md)
