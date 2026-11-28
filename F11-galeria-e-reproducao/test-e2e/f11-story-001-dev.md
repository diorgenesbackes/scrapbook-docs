# Testes ponta a ponta da F11-STORY-001

Execução independente em 28/11/2026 sobre os merges de serviço `964ee0c`, UI `a385f92`, testes `3ff203c` e documentação `a2b9907`. O laboratório usa infraestrutura `0ec49e6`, Liquibase `ac0e851`, PostgreSQL, contas de teste e relógio controlado para a fronteira de abertura. [Integração](../delivery/f11-story-001.md)

O runner `DOCKER_CONTEXT=colima-scrapbook-f10-validation TMPDIR=/private/tmp python3 -B event_gallery_stack.py --browser` terminou em 27,821 s, exit 0. Passaram a integração HTTP/PostgreSQL e as duas execuções Playwright, desktop Chromium e Android emulado, sem skips. O JUnit ficou em `test-results/event-gallery.xml` no checkout descartável.

- O navegador abriu a rota fechada e verificou ausência de requisições e conteúdo de galeria. Na meia-noite de Brasília, exibiu a galeria após a resposta do servidor.
- A lista dividiu um conjunto de fotos entre duas páginas. O filtro Momentos reuniu as quatro fotos e preservou a legenda. Depoimentos permitiu abrir o primeiro texto pelo teclado.
- Um novo foco disparou nova verificação da F03 e nova consulta do mesmo detalhe. O retorno preservou o filtro e o foco. Ao detectar o bloqueio, a interface retirou o conteúdo e voltou à contagem.
- A integração HTTP comprovou dois responsáveis, recusa de conta sem vínculo, fechamento por atualização real da política, vínculo removido na fixture, cursor alternado entre réplicas e confirmação tardia anterior à fronteira.

Após a suíte, os filtros de rótulo Compose não encontraram contêineres, volumes ou redes do ensaio. A regressão de abertura da F03 foi exercitada pela jornada F11, e a suíte dedicada da F03 ficou fora desta rodada. O escopo é a primeira story, com estado das variantes nos dados sintéticos e sem entrega de bytes de foto, áudio ou vídeo. [Matriz de aceite](../spec.md#7-estratégia-de-testes)

## Reteste após a correção do filtro

O reteste fixou a UI no merge `3f20f50c108a7988e0f38b02a8948faf8e89a395` e repetiu `python3 -B event_gallery_stack.py --browser`. O caso HTTP/PostgreSQL passou em 28,460 s junto com as duas jornadas Chromium, em desktop de 320 px e Pixel 7 emulado, sem falhas ou skips. A jornada confirmou abertura e novo fechamento, filtro e paginação, estados de mídia e a recuperação de filtro e foco após revalidar o detalhe. O Vitest reproduziu e verificou a interação antes da primeira consulta. O runner removeu contêineres, volumes e rede do laboratório. [PR da correção](https://github.com/diorgenesbackes/scrapbook-ui/pull/13) · [Revisão](../code-review/f11-story-001.md)
