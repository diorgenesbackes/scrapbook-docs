# Testes ponta a ponta da F11-STORY-003

Em 28/11/2026, a execução independente validou os seguintes commits integrados em `dev` em checkouts fixos com árvore de trabalho limpa.

| Repositório | Commit |
| --- | --- |
| `scrapbook-service` | `d4197c9cb439278ae764d2a7218f54c89b76c6cf` |
| `scrapbook-ui` | `54aef2247ba76234152fa26990e36319ef32206a` |
| `scrapbook-tests` | `141ecb7861dd8feb60520834936d2fcb7d4ec519` |
| `scrapbook-docs` | `16ebf6901189a44bfe7ab7a93a02809b6d137902` |
| `scrapbook-infrastructure` | `84e1424ffe7db3d3d4e8b3faaab883b77c89af16` |
| `scrapbook-liquibase` | `ac0e8517af47cdf4a61b81c715b0e8544040ecde` |

O laboratório usou Docker 29.5.2 no perfil Colima de validação, PostgreSQL com migrations, relógio controlado, identidade de desenvolvimento, worker e processamento de fotos da F10, fixture de MediaConvert, S3 emulado e uma origem HTTP de loopback que valida a assinatura com OpenSSL e lê a versão indicada. O navegador foi Chromium headless 158.0.8127.18 via Playwright 1.65.0, com Node 26.13.0 e npm 11.20.0. As dependências foram instaladas com `npm ci --offline --no-audit --no-fund --logs-max=0`.

| Execução | Resultado |
| --- | --- |
| `gallery_playback_stack.py --browser` via runner temporário | O runner chamou a suíte oficial e executou os checks adicionais no mesmo laboratório. HTTP, Chromium desktop de 320 px, Android emulado e aceite complementar passaram em 65,810 s. |
| `gallery_photo_stack.py --browser` | HTTP e os mesmos perfis Chromium passaram em 42,729 s. Miniatura e imagem versionadas, renovação, retorno ao foco e à posição visível, contingência do assinador e limpeza ao fechar foram confirmados. |
| `npm test -- src/features/gallery/AppRoutes.galleryPlayback.test.tsx` | 17 casos passaram em 759 ms. A suíte de componentes comprova cancelamento da concessão pendente, descarte de respostas atrasadas e recuperação da rolagem com o filtro ativo. |

Playwright registrou quatro casos aprovados, zero falhas e zero skips nos dois JUnit. Os dois runners integrados devolveram exit code `0`. A comparação Docker antes/depois mostrou zero contêineres, volumes e redes novos. Logs e JUnit sanitizados foram preservados localmente com acesso restrito. [Aceite](../test-funcional/2026-11-28_19-46-18/2-execucao.md)

## Medições de reprodução

| Perfil navegador | Início do áudio | Busca até `seeked` | Início do vídeo após renovação |
| --- | ---:| ---:| ---:|
| Chromium desktop | 895,3 ms | 30,5 ms | 387,0 ms |
| Android emulado | 392,5 ms | 6,5 ms | 387,3 ms |

| Transferência HTTP integral na origem local | Bytes | Duração |
| --- | ---:| ---:|
| M4A/AAC, concessão inicial | 37.929 | 286,9 ms |
| MP4/H.264, concessão inicial | 256.237 | 274,1 ms |
| M4A/AAC, após renovação | 37.929 | 282,0 ms |

Cada célula registra uma observação local. As operações de detalhe e concessão têm ensaio de desempenho separado. O navegador acionou reprodução, pausa, busca, renovação e navegação no candidato integrado. O complemento verificou volume por teclado, fim do áudio, fechamento durante áudio ativo, revogação de vínculo e estados de reprodução indisponível. CloudFront, S3/KMS e MediaConvert gerenciado seguem para homologação, assim como a observação de uma transferência já iniciada no momento do vencimento. [Especificação](../spec.md#7-estratégia-de-testes)
