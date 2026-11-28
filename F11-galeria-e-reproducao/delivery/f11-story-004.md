# Entrega da F11-STORY-004

Ao reagendar a abertura pela F03, a aba que observa a alteração retira o conteúdo e suspende a reprodução enquanto consulta o estado vigente. A API bloqueia novas páginas, detalhes e concessões. A entrega usa cursores compartilhados apenas entre réplicas autorizadas do mesmo ambiente e preserva a expiração original das URLs já emitidas. [Cartão](https://trello.com/c/3v8BqHGT) · [Revisão](../code-review/f11-story-004.md)

## Integração em dev

| Repositório | PR | SHA de merge |
| --- | --- | --- |
| Serviço | [#33](https://github.com/diorgenesbackes/scrapbook-service/pull/33) | `07c98de452ddb94962e17f1612f9074af7047346` |
| UI | [#18](https://github.com/diorgenesbackes/scrapbook-ui/pull/18) | `3382c5c421f748ef1004b24ff1aa97edd180896b` |
| Testes | [#35](https://github.com/diorgenesbackes/scrapbook-tests/pull/35) | `ed8ce735550f703c895a2acffdbd7b6018ac5a5f` |
| Documentação | [#49](https://github.com/diorgenesbackes/scrapbook-docs/pull/49) | `75401f2db399a320a7bb1f99afdc0d2438955777` |

Os checks passaram e as árvores dos merges no remoto correspondem às revisadas. O serviço passou na verificação de formatação, no build sem avisos e em 933 testes xUnit. A UI passou no lint, no build e em 230 testes Vitest.

## Evidências locais

- O teste integrado confirmou o fechamento no formulário da F03 em duas abas no Chromium desktop e no Android emulado, a continuidade do cursor entre réplicas e a diferença entre reiniciar um Range vencido e terminar uma transferência já iniciada. [E2E](../test-e2e/f11-story-004-dev.md) · [Aceite](../test-funcional/2026-11-28_20-20-00/2-execucao.md)
- O ensaio defensivo verificou negativas após fechar, ausência de sessão, desvinculação e isolamento. A revisão estática de infraestrutura aprovou 31 testes. [Segurança](../test-security/f11-story-004-dev.md)
- A carga obteve 899 respostas HTTP 200 com p95 de 18,31 ms em página, 20,27 ms em detalhe e 23,37 ms na concessão, sem erros. [Carga e transferência](../test-performance/f11-story-004-dev.md)

## Homologação

O aceite publicado requer ativação da F10, identidade autorizada e distribuição privada provisionada. Conferir duas abas, duas identidades e duas réplicas. Registrar variantes reais, bloqueio anônimo, isolamento, leitura pela origem privada, criptografia e permissões efetivas. Observar prazos das duas chaves, requisições Range e transferência já iniciada. Medir p95 da API excluindo a entrega de mídia. A coleta operacional das métricas requer um coletor inscrito em `ScrapBook.Gallery`. [Dependência F10](https://trello.com/c/VIdGX9ti) · [Procedimento](../dev-infra/f11-story-004.md)
