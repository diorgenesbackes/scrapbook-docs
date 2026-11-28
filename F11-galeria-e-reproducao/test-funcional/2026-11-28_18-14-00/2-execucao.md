# Validação funcional da F11-STORY-001

Ensaio local de 28/11/2026 nos SHAs do [plano](1-plano.md). A matriz utiliza a execução independente [E2E e HTTP/PostgreSQL](../../test-e2e/f11-story-001-dev.md) e os [unitários revisados](../../code-review/f11-story-001.md).

| Critério | Observado no laboratório | Resultado |
| --- | --- | --- |
| CA1 | Antes da data, somente a contagem da F03. Ao atingir o horário do servidor, os dois responsáveis consultaram a mesma página. Anônimo e conta sem vínculo receberam 401 e 404. | Aprovado localmente. |
| CA2 | Dez itens na primeira página e três na segunda, com um conjunto dividido e estados de mídia preservados. Os filtros Tudo, Depoimentos e Momentos conservaram a ordem. A confirmação tardia apareceu na nova primeira página. A segunda réplica leu cursor da primeira para a mesma conta. | Aprovado localmente. |
| CA3 | Abertura do texto por teclado, revalidação do mesmo detalhe ao focar e retorno ao filtro e foco anteriores. A disponibilidade confirma as variantes do perfil ativo. | Aprovado localmente. |
| CA4 | Respostas privadas e erros de acesso com no-store. A mudança de política e a remoção do vínculo impediram novas leituras. Testes da UI descartaram solicitações antigas e a jornada voltou à área fechada sem conteúdo residual. | Aprovado localmente. |

Resta confirmar o candidato publicado e a configuração da identidade e do key ring em homologação. Não foi usado ambiente com dados de eventos reais. [Entrega](../../delivery/f11-story-001.md)
