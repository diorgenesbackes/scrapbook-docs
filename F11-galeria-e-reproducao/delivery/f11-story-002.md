# Entrega da F11-STORY-002

A galeria exibe miniaturas e abre imagens privadas do perfil ativo da F10. A interface mantém a proporção da foto e recupera filtro e foco na volta. A API concede a versão exata por até 120 segundos, com nova autorização na renovação. [Cartão](https://trello.com/c/PbMBlIZQ) · [Revisão](../code-review/f11-story-002.md)

## Integração em dev

| Repositório | PR | SHA de merge |
| --- | --- | --- |
| Serviço | [#29](https://github.com/diorgenesbackes/scrapbook-service/pull/29) | `4bc915ca063d23017bf6e3b07d953e2bb16c7519` |
| UI | [#14](https://github.com/diorgenesbackes/scrapbook-ui/pull/14) | `1638dbaa8f329f78c261fce51818f66ff9b07878` |
| Infraestrutura | [#24](https://github.com/diorgenesbackes/scrapbook-infrastructure/pull/24) | `84e1424ffe7db3d3d4e8b3faaab883b77c89af16` |
| Testes | [#31](https://github.com/diorgenesbackes/scrapbook-tests/pull/31) | `97e47b2a87f1ce438d530ec636c45f4553553669` |
| Documentação | [#43](https://github.com/diorgenesbackes/scrapbook-docs/pull/43) | `fe50c5feaf03d842c2343df845e384689d29e650` |

Todos os checks dos PRs passaram. A verificação do remoto confirmou as mesmas árvores dos candidatos revisados.

O template de fotos passou `cfn-lint` 1.61.0 para `us-east-1` e os 31 testes estáticos de infraestrutura.

## Evidências locais

- 890 testes xUnit e 209 Vitest passaram. [Revisão técnica](../code-review/f11-story-002.md)
- Dois runners integrados e quatro cenários Chromium passaram. A página de onze fotos colocou dez miniaturas na primeira página e uma na segunda. [E2E](../test-e2e/f11-story-002-dev.md) · [Aceite](../test-funcional/2026-11-28_19-10-00/2-execucao.md)
- Segurança defensiva confirmou isolamento, recusa de concessões após perda de acesso e expiração dos links antigos. Carga com 858 requisições sem erros e p95 de 42,23 ms na página com dez miniaturas e 13,88 ms na concessão da imagem. [Segurança](../test-security/f11-story-002-dev.md) · [Desempenho](../test-performance/f11-story-002-dev.md)

## Ensaio em homologação

O ensaio depende de identidade válida, F10 ativa e distribuição privada provisionada. Após confirmação de publicação, conferir as origens da interface e do CloudFront, a ativação do OAC e as permissões sobre as versões finais. Validar as duas variantes, o vencimento com renovação, os pedidos Range e a recusa de concessões novas após fechar o evento. Os endereços já emitidos conservam a validade original. O cartão registra merges e resultados da publicação observada. [Configuração](../dev-infra/f11-story-002.md) · [Aceite da F11](../spec.md#7-estratégia-de-testes)
