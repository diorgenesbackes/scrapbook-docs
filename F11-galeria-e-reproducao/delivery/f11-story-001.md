# Entrega da F11-STORY-001

A primeira story da F11 libera a galeria de contribuições confirmadas aos responsáveis autorizados. Entrega filtros, cursor de até dez itens, leitura de depoimento em texto e os estados das mídias da F10. [Cartão e publicação](https://trello.com/c/pg91oOJY) · [Especificação](../spec.md) · [Plano](../plan.md)

## Integração em dev

| Repositório | PR | SHA de merge |
| --- | --- | --- |
| Serviço | [#27](https://github.com/diorgenesbackes/scrapbook-service/pull/27) | `964ee0c29cee0ad51ba74a2582797b04d8bd28bf` |
| UI | [#11](https://github.com/diorgenesbackes/scrapbook-ui/pull/11) | `a385f92ceb431ff7c5df5c7b9773b8baf2e626e9` |
| Testes | [#29](https://github.com/diorgenesbackes/scrapbook-tests/pull/29) | `3ff203cddf1a231d1542070b10af7adad96de089` |
| Documentação | [#38](https://github.com/diorgenesbackes/scrapbook-docs/pull/38) | `a2b9907ffaadca1b811d028f6a911c1d6d8e77b8` |

Todos os checks dos PRs passaram. A promoção seletiva usa a mesma árvore de serviço, UI e testes, e somente a documentação desta feature. O cartão registra os merges e o resultado observado da publicação de cada componente.

## Evidências locais

- 854 testes xUnit e 200 testes Vitest passaram. [Revisão](../code-review/f11-story-001.md)
- A integração HTTP/PostgreSQL e duas jornadas Chromium passaram. [E2E](../test-e2e/f11-story-001-dev.md) · [Aceite funcional](../test-funcional/2026-11-28_18-14-00/2-execucao.md)
- A carga registrou 900 requisições sem erros, com maior p95 de 19,78 ms. [Desempenho](../test-performance/f11-story-001-dev.md) · [Segurança defensiva](../test-security/f11-story-001-dev.md)

## Verificação após publicação

Confirmar o artefato da UI e a tarefa ativa da API pelo SHA promovido. Usar uma identidade autorizada, testar um evento fechado e um aberto, consultar páginas com filtro e avançar durante alternância de réplicas. Conferir que o key ring Data Protection é persistente, protegido, compartilhado entre as tarefas da API e isolado por ambiente. A prova local usa o volume de chaves do Compose. A sessão deste ensaio ficou sem identidade AWS válida. [Revisão](../code-review/f11-story-001.md) · [Contrato e decisões](../spec.md)
