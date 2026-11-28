# Segurança defensiva da F11-STORY-003 em dev

Escopo de reprodução privada de áudio e vídeo, com foco no CA3 e na tarefa T12. O laboratório usou duas contas responsáveis, uma conta sem vínculo, eventos e mídia sintéticos, PostgreSQL com migrations versionadas e emuladores para os componentes da F10 e a entrega da galeria. A verificação HTTP externa foi guiada pelo contrato e pela leitura prévia do código. [Cartão](https://trello.com/c/okE8qcyB) · [Especificação](../spec.md) · [Entrega privada](../dev-infra/f11-story-002.md)

## Candidato avaliado

| Repositório | SHA |
| --- | --- |
| Serviço | `d4197c9cb439278ae764d2a7218f54c89b76c6cf` |
| UI | `54aef2247ba76234152fa26990e36319ef32206a` |
| Testes | `141ecb7861dd8feb60520834936d2fcb7d4ec519` |
| Documentação | `16ebf6901189a44bfe7ab7a93a02809b6d137902` |
| Infraestrutura | `84e1424ffe7db3d3d4e8b3faaab883b77c89af16` |
| Liquibase | `ac0e8517af47cdf4a61b81c715b0e8544040ecde` |

## Controles inspecionados

| Controle | Evidência | Resultado |
| --- | --- | --- |
| Identidade, origem, vínculo e abertura | `EventGalleryController` exige conta antes da concessão e compara o `Origin` com a origem configurada. O JSON de concessão tem limite de 1 KiB. `EventGalleryService` consulta vínculo e política antes dos dados e repete a leitura após preparar a URL. `EventRepository` consulta os vínculos atuais sem rastreamento de entidades. A invalidação do vínculo ou o fechamento durante a assinatura é exercitada por `PlaybackAccessTests`. | Aprovado no código e na cobertura unitária inspecionada. |
| Variante F10 e isolamento | `EventGalleryRepository` parametriza evento e item. Exige registro confirmado, arquivo válido, perfil ativo, variante pronta, objeto derivado armazenado e versionado, job concluído e última tentativa bem-sucedida do próprio arquivo. Confere checksum registrado, caminho canônico, formato e codecs. A unicidade por arquivo, tipo e perfil está no changelog Liquibase. O signer limita o bucket e o caminho canônico e vincula a versão à assinatura RSA/SHA-256. | Aprovado na inspeção. O fluxo nunca seleciona um original. |
| Expiração, cache e origem no cliente | O prazo é calculado no servidor em UTC e arredondado para baixo ao segundo inteiro. O player aplica apenas URLs da origem configurada depois da concessão, com validação do tipo e da vigência da resposta. Ao abortar o contexto, cancela o pedido, pausa a mídia e remove `src`. A API emite `no-store` em respostas privadas e Problem Details. | Aprovado na inspeção. |
| CSP e referenciador | O Nginx e o manifesto Amplify mantêm `no-referrer` e incluem a origem da galeria em `img-src` e `media-src`. Na configuração publicada, a API e o build exigem HTTPS para a origem de mídia. O Nginx local aceita o endereço HTTP loopback com diagnóstico explicitamente habilitado. | Aprovado em nove verificações da configuração gerada. |
| Distribuição, origem e logs | O template exige HTTPS e key group, desliga cache de borda, usa OAC SigV4, encaminha apenas `versionId` e limita a leitura de versões e a descriptografia aos prefixos finais e à distribuição. O bucket bloqueia acesso público. O template deixa os logs de acesso do CloudFront desabilitados. O middleware da API e o Nginx registram rotas sem queries ou bodies. | Aprovado na inspeção e na suíte da infraestrutura. |

## Verificação integrada

| Perspectiva | Controle verificado | Resultado |
| --- | --- | --- |
| Grey box | Conta responsável, segunda pessoa responsável, conta sem vínculo, pedido anônimo, origem recusada e item fora do evento. | Os dois responsáveis receberam concessões para o evento vinculado. A API respondeu `401 IDENTITY_AUTHENTICATION_REQUIRED` sem sessão, `404 RESOURCE_NOT_FOUND` sem vínculo ou para item de outro evento e `403 REQUEST_ORIGIN_REJECTED` para origem recusada. Variantes incompatíveis com o item retornaram `400 REQUEST_VALIDATION_FAILED`. |
| Grey box | Referência ativa da F10, duração, mudança de perfil e fechamento. | As concessões apontaram para a versão que a F10 registrou. O detalhe conservou a disponibilidade quando a duração estava ausente. O perfil inativo retornou estado `unavailable` no detalhe e `409 GALLERY_MEDIA_NOT_READY` na concessão. Após o fechamento pela operação de política da F03, nova concessão retornou `403 EVENT_CONTENT_LOCKED`. |
| HTTP externo guiado | Transferência dos bytes, assinatura, prazo, Range e acesso anônimo. | A entrega no loopback retornou `200` com o tipo esperado e bytes com SHA-256 igual ao registro. `HEAD` retornou `200` sem corpo. Range retornou `206` com o trecho esperado. A concessão registrou 120 s completos no relógio de teste, o novo Range após o vencimento retornou `403` e a renovação autorizada serviu a mesma versão. A borda recusou as duas variantes sem assinatura com `403`. O S3 emulado recusou a leitura direta dos originais sem autenticação. |
| HTTP externo guiado e logs locais | Cache e exposição de referências privadas. | As respostas amostradas da API e o `GET` autorizado de mídia retornaram `no-store`. O detalhe não incluiu URL, bucket, versão ou chave de objeto. A amostra dos logs da API e da UI ficou sem chaves de objetos, versões, parâmetros de assinatura e material da chave privada. |

## Execução e limites

- `DOCKER_CONTEXT=colima-scrapbook-f10-validation TMPDIR=/private/tmp python3 -B gallery_playback_stack.py` executou o teste integrado em 55,917 s, com código 0. O Docker confirmou zero contêineres, redes ou volumes remanescentes da stack defensiva. Os controles passaram no escopo avaliado e não houve ciclo de correção.
- `python3 -B -m unittest discover -s tests -v` executou 31 testes de infraestrutura com código 0, incluindo três sobre a entrega privada. A checagem das configurações geradas para a UI usou Python 3.13.15 e Node 26.13.0. Os quatro casos do Amplify e os cinco casos do Nginx passaram, com domínios sintéticos.
- A negativa após perda do vínculo foi revisada no teste unitário de revalidação durante a assinatura. A execução HTTP desta etapa cobriu uma conta sem vínculo e a negativa após o fechamento. A execução em navegador e os demais casos de aceite pertencem à validação E2E integrada.
- O laboratório verificou o novo Range após o vencimento. A transferência já iniciada, a entrega HTTPS, o comportamento efetivo do CloudFront, IAM, OAC, S3 e SSE-KMS, a rotação da chave de assinatura e a sessão real da F02 ficam para homologação, com a ativação das variantes F10. [Entrega da F10](../../F10-processamento-de-midias/delivery/f10-story-005.md)
