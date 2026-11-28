# Plano de validação da F11-STORY-001

O ensaio local usa os merges `964ee0c` do serviço, `a385f92` da UI, `3ff203c` dos testes e `a2b9907` da documentação. Infraestrutura `0ec49e6` e Liquibase `ac0e851` completam a stack descartável. [Cartão](https://trello.com/c/pg91oOJY) · [Especificação](../../spec.md)

| Critério | Cenários | Resultado esperado |
| --- | --- | --- |
| CA1 · F03 e autorização temporal | Dois responsáveis do mesmo evento, conta sem vínculo, anônimo e fronteira da meia-noite de Brasília. | O servidor autoriza os vinculados após a abertura. Bloqueio e ausência de vínculo não revelam lembranças. |
| CA2 · F08 e cursor | Filtros, empates, página no meio de um momento, registro rejeitado, confirmação tardia e alternância de réplicas. | Até dez itens, sem lacunas ou duplicações na ordenação. O cursor fica restrito ao contexto. |
| CA3 · Leitura e estados de F10 | Abrir texto e retornar mantendo foco e filtro. Retomar a aba durante o detalhe. | O navegador consulta novamente após confirmar autorização e restaura a navegação. Os estados de mídia correspondem aos dados do perfil ativo. |
| CA4 · Invalidação | Alterar a política pela API, remover vínculo na fixture e enviar respostas pendentes em teste do componente. | Novas leituras são negadas, respostas privadas usam no-store e os dados visíveis são descartados quando o acesso é perdido. |

Os cenários usam dados sintéticos, Chromium desktop e Android emulado. O aceite em homologação confirma também a configuração de chaves compartilhadas entre tarefas e uma identidade de acesso válida. [Estratégia de testes](../../spec.md#7-estratégia-de-testes)
