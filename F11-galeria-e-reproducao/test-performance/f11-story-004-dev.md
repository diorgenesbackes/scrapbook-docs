# Carga local de página, detalhe e concessão da galeria

Em 28/11/2026, o ensaio independente da F11-STORY-004 atingiu o p95 de até 500 ms nas três operações da T12. A rodada avaliou o conjunto integrado em `dev`, com serviço `07c98de`, UI `3382c5c`, testes `ed8ce73`, documentação `75401f2`, infraestrutura `84e1424` e Liquibase `ac0e851`. [Critério da story](https://trello.com/c/3v8BqHGT) · [Estratégia de testes](../spec.md#7-estratégia-de-testes)

O k6 2.3.0 executou em janela exclusiva, com 12 usuários virtuais constantes por 12 s, uma pausa de 150 ms entre iterações e timeout HTTP de 3 s. A taxa foi determinada pelo tempo de cada resposta. Uma identidade sintética autorizada alternou as operações num evento aberto com nove textos, uma foto, um áudio e um vídeo. A preparação ficou fora da janela medida. Os usuários entraram na janela sem rampa ou aquecimento dedicado.

```sh
DOCKER_CONTEXT=colima-scrapbook-f10-validation TMPDIR=/private/tmp \
  python3 -B gallery_closure_stack.py --load-output /private/tmp/scrapbook-gallery-closure-k6.json
```

Executado a partir de `scrapbook-tests` com os repositórios irmãos no mesmo diretório. O laboratório descartável usou loopback, Linux ARM64 com 4 vCPUs e 5,8 GiB de memória, Docker 29.5.2, Compose 5.6.0, Python 3.13.15, PostgreSQL 18.6, Moto para S3 e mensageria, e uma fixture local do contrato do MediaConvert. Registrou-se a capacidade configurada da VM.

| Operação | Requisições | p50 | p95 | p99 | Máxima |
| --- | ---: | ---: | ---: | ---: | ---: |
| Primeira página com dez itens | 299 | 9,06 ms | 18,31 ms | 77,25 ms | 84,12 ms |
| Detalhe do áudio | 300 | 9,19 ms | 20,27 ms | 78,95 ms | 79,39 ms |
| Concessão de reprodução do áudio | 300 | 10,44 ms | 23,37 ms | 98,58 ms | 98,90 ms |

O k6 registrou 899 iterações concluídas, 73,91 requisições por segundo, 899 respostas HTTP 200 e 899 verificações aprovadas. Cada verificação conferiu `Cache-Control: no-store` e a contagem de itens, o tipo de mídia ou o tipo de conteúdo conforme a operação. Houve zero falhas HTTP e timeouts. Os percentis vêm de `http_req_duration` por operação. A execução retornou código zero e os inventários de contêineres, redes e volumes do laboratório coincidiram antes e depois.

A medição termina na resposta da API. O runner funcional `gallery_playback_stack.py` mede o GET da borda de loopback em uma execução separada. Cada transferência abaixo é uma observação. Os testes de Range e de continuidade após vencimento têm suas próprias asserções de integridade. [E2E do fechamento](../test-e2e/f11-story-004-dev.md)

| Transferência | Bytes | Tempo |
| --- | ---: | ---: |
| GET integral de áudio M4A | 37.929 | 234,5 ms |
| GET integral de vídeo MP4 | 256.237 | 232,8 ms |
| GET integral de áudio M4A com concessão renovada | 37.929 | 238,3 ms |

O aceite publicado do CA4 depende da ativação da F10, de identidade autorizada e da distribuição CloudFront com origem privada em homologação. Páginas profundas e a composição da F08 em dois eventos pertencem ao perfil da estratégia geral da F11. [Aceite local](../test-funcional/2026-11-28_20-20-00/2-execucao.md)
