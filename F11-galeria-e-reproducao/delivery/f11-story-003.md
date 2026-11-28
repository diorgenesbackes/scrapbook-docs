# Entrega da F11-STORY-003

A galeria reproduz áudio e vídeo privados por ação explícita. O visualizador permite pausar, buscar uma posição e pedir nova autorização após falha ou expiração. A navegação manual percorre textos, fotos e mídias sem perder o filtro ou o foco na volta. [Cartão](https://trello.com/c/okE8qcyB) · [Revisão](../code-review/f11-story-003.md)

## Integração em dev

| Repositório | PR | SHA de merge |
| --- | --- | --- |
| Serviço | [#31](https://github.com/diorgenesbackes/scrapbook-service/pull/31) | `d4197c9cb439278ae764d2a7218f54c89b76c6cf` |
| UI | [#16](https://github.com/diorgenesbackes/scrapbook-ui/pull/16) | `54aef2247ba76234152fa26990e36319ef32206a` |
| Testes | [#33](https://github.com/diorgenesbackes/scrapbook-tests/pull/33) | `141ecb7861dd8feb60520834936d2fcb7d4ec519` |
| Documentação | [#46](https://github.com/diorgenesbackes/scrapbook-docs/pull/46) | `16ebf6901189a44bfe7ab7a93a02809b6d137902` |

Os checks dos PRs passaram e os SHAs remotos contêm as árvores revisadas. A verificação final do arquivo C# apontado pelo formatador passou, assim como o build e os 916 testes do serviço.

## Evidências locais

- 226 testes Vitest passaram, além do lint e do build da UI. [Revisão](../code-review/f11-story-003.md)
- Dois runners integrados e quatro cenários Chromium passaram. O navegador confirmou reprodução explícita, navegação, renovação de Range e remoção do playback ao perder acesso. [E2E](../test-e2e/f11-story-003-dev.md) · [Aceite](../test-funcional/2026-11-28_19-46-18/2-execucao.md)
- A avaliação defensiva passou. A carga registrou 900 respostas HTTP 200, com p95 de 21,78 ms no detalhe e 22,29 ms na concessão. [Segurança](../test-security/f11-story-003-dev.md) · [Carga](../test-performance/f11-story-003-dev.md)

## Homologação

O ensaio depende da identidade publicada, da F10 ativa e dos artefatos disponíveis na distribuição privada. Em uma galeria autorizada, conferir o começo após `Reproduzir`, a busca, a renovação de Range, a navegação manual e a recusa após fechar o evento. Medir a transferência de CloudFront separadamente da concessão da API. Os endereços já emitidos conservam o prazo original. O cartão registra os SHAs de promoção e os resultados de publicação. [Configuração da entrega privada](../dev-infra/f11-story-002.md) · [Aceite da F11](../spec.md#7-estratégia-de-testes)
