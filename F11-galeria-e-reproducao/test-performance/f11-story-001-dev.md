# Desempenho da galeria da F11-STORY-001 em dev

Execução independente em 28/11/2026 com serviço `964ee0c`, UI `a385f92`, testes `3ff203c`, docs `a2b9907`, infraestrutura `0ec49e6` e Liquibase `ac0e851`. O k6 v2.3.0 usou 12 usuários virtuais por 12 s em dois eventos sintéticos no Colima. O runner `event_gallery_stack.py --load-output` foi executado com o laboratório reservado. Um wrapper privado acrescentou estatísticas ao resumo e consultou planos após a carga. [Critério](../spec.md#7-estratégia-de-testes) · [Integração](../delivery/f11-story-001.md)

Foram 900 requisições, 74,64 req/s, 900 checks aprovados e zero erros HTTP. As medições abrangem as consultas JSON e excluem transferência de mídia.

| Operação | Amostras | p50 (ms) | p95 (ms) | p99 (ms) | Máximo (ms) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Primeira página | 225 | 9,30 | 19,36 | 21,63 | 22,29 |
| Décima sexta página | 225 | 8,46 | 18,91 | 22,14 | 23,63 |
| Filtro Depoimentos | 225 | 7,94 | 19,78 | 22,24 | 26,56 |
| Detalhe de texto | 225 | 8,26 | 18,88 | 22,00 | 29,23 |

Todos os p95 atenderam à referência de 500 ms no perfil local.

## PostgreSQL

O `EXPLAIN (ANALYZE, BUFFERS)` foi executado após a carga com as consultas exatas do candidato, estatísticas atualizadas e a role `scrapbook_app`. A seleção incremental materializou até 11 itens antes da projeção. [Modelo de dados](../spec.md#6-modelo-de-dados)

| Busca | Índice da seleção inicial | Execução (ms) |
| --- | --- | ---: |
| Primeira página de Tudo | `ix_records_gallery` | 0,301 |
| Primeira página de Depoimentos | `ix_records_gallery_category` | 0,116 |
| Primeira página de Momentos | `ix_records_gallery_category` | 0,104 |
| Continuação após a primeira foto | `ix_records_gallery` | 0,113 |
| Décima sexta página | `ix_records_gallery` | 0,243 |

Na projeção externa, o planejador escolheu leitura sequencial dos 545 registros da fixture e ordenou apenas os itens selecionados para a página. As escolhas e os tempos foram observados na base sintética e precisam de nova medição no ambiente publicado. Encerrada a rodada, os contêineres, volumes e redes da stack foram removidos.
