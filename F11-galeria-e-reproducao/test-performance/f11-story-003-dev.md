# Desempenho do playback privado em dev

A medição independente de 28/11/2026 usou serviço `d4197c9`, UI `54aef22`, testes `141ecb7`, docs `16ebf69`, infraestrutura `84e1424` e Liquibase `ac0e851`. O ambiente descartável tinha quatro CPUs virtuais ARM64, cerca de 5,8 GiB de memória e Docker 29.5.2. Um evento sintético reuniu áudio e vídeo de três segundos processados pela F10 com MediaConvert e S3 emulados. [Entrega](../delivery/f11-story-003.md)

O runner `DOCKER_CONTEXT=colima-scrapbook-f10-validation TMPDIR=/private/tmp python3 -B gallery_playback_stack.py --load-output <arquivo-novo>` executou k6 2.3.0 por 12 s com 12 usuários virtuais em janela exclusiva. As iterações alternaram detalhe e concessão da API para os dois formatos.

| Operação | Requisições | p50 | p95 | p99 | Máxima |
| --- | ---: | ---: | ---: | ---: | ---: |
| Detalhe de playback | 450 | 9,19 ms | 21,78 ms | 40,97 ms | 76,52 ms |
| Concessão de playback | 450 | 10,20 ms | 22,29 ms | 74,12 ms | 74,49 ms |

Foram 900 respostas HTTP 200, 900 verificações aprovadas, 74,06 requisições por segundo e zero erros ou timeouts. O p95 ficou abaixo de 500 ms nas duas operações. O inventário do laboratório voltou ao estado inicial. Início de reprodução e busca foram medidos no navegador, e a transferência da variante foi medida na origem de loopback. Esses tempos são observações individuais da jornada. [Medições E2E](../test-e2e/f11-story-003-dev.md)
