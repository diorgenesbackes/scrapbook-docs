# Segurança defensiva da F11-STORY-004 em dev

A avaliação confirmou o bloqueio de novas leituras e concessões após o fechamento, a continuidade entre réplicas e o vencimento independente dos links durante a rotação local. O laboratório usou identidades, eventos e mídia sintéticos, PostgreSQL com Liquibase, S3 e MediaConvert simulados e uma borda HTTP restrita ao loopback. A verificação HTTP foi guiada pelo contrato e pela revisão de código. [Cartão](https://trello.com/c/3v8BqHGT) · [Especificação](../spec.md) · [Procedimento de rotação](../dev-infra/f11-story-004.md)

## Candidato avaliado

| Repositório | SHA |
| --- | --- |
| Serviço | `07c98de452ddb94962e17f1612f9074af7047346` |
| UI | `3382c5c421f748ef1004b24ff1aa97edd180896b` |
| Testes | `ed8ce735550f703c895a2acffdbd7b6018ac5a5f` |
| Documentação | `75401f2db399a320a7bb1f99afdc0d2438955777` |
| Infraestrutura | `84e1424ffe7db3d3d4e8b3faaab883b77c89af16` |
| Liquibase | `ac0e8517af47cdf4a61b81c715b0e8544040ecde` |

## Controles verificados

| Perspectiva | Controle | Resultado |
| --- | --- | --- |
| Grey box | Vínculo, abertura e cursores nas réplicas | Dois responsáveis vinculados acessaram o evento aberto. O cursor da primeira página foi aceito na réplica com o mesmo key ring e nome de aplicação. A continuação entregou dois itens distintos dos dez da primeira página. O cursor retornou `400` para a outra conta e para a réplica com um nome de aplicação diferente, mesmo montada no key ring de teste compartilhado. |
| Grey box | Negativas após mudar a política F03 | As duas contas, com os respectivos cursores, e a réplica que passou a assinar responderam `403 EVENT_CONTENT_LOCKED` em pedidos novos de página, continuação, detalhe e renovação. As respostas amostradas de lista e detalhe ficaram sem itens, URLs, autoria ou legenda e usaram `no-store`. |
| Grey box | Sessão, isolamento por evento e retirada de vínculo | A regressão de galeria verificou `401 IDENTITY_AUTHENTICATION_REQUIRED` sem sessão e `404 RESOURCE_NOT_FOUND` para conta sem vínculo, item de evento diferente e responsável cujo vínculo foi removido na fixture. Os erros amostrados mantiveram `no-store` e se limitaram ao contrato público de Problem Details. |
| HTTP externo guiado | Assinatura, rotação e Range | O OpenSSL da borda local verificou a assinatura RSA/SHA-256 vinculada à versão e à expiração. A autorização antiga recebeu 120 s. A réplica emitiu com o novo par 60 s depois, com vencimento 60 s após o da primeira autorização. Ambas devolveram `206` após o fechamento, dentro da validade original. Um pedido Range novo após cada vencimento devolveu `403`. O link novo continuou válido após a retirada do assinador antigo e até o próprio prazo. |
| HTTP externo guiado | Transferência autorizada em andamento | O GET do link antigo começou após o fechamento e antes da expiração. Após receber o primeiro trecho, o ensaio avançou o relógio e confirmou `403` para um Range novo. A transferência iniciada terminou com o SHA-256 esperado para o objeto do laboratório. |
| White box e amostra de logs | Sinais operacionais e privacidade | Os medidores de página, detalhe e concessão usam somente as dimensões controladas `operation` e `outcome` e duração numérica. A API usa rota normalizada e o Nginx registra rotas agrupadas. Os logs locais amostrados ficaram sem caminho e versão do objeto, assinatura, material de chave e os marcadores de texto e legenda das fixtures. A UI aceita mídia da origem configurada e o Nginx fornece `Referrer-Policy: no-referrer`. |
| White box | Privilégio mínimo da entrega privada | O template condiciona a ativação a um key group, exige HTTPS e OAC SigV4 e encaminha somente `versionId`. O bucket bloqueia acesso público e o acesso CloudFront usa `s3:GetObjectVersion` nos prefixos finais. `kms:Decrypt` fica restrito pelo ARN da distribuição e pelo contexto de criptografia desses objetos. O cache de borda vem desabilitado, as respostas incluem `no-store` e o template deixa os logs de acesso da distribuição desabilitados. |

## Execução e limites

- `DOCKER_CONTEXT=colima-scrapbook-f10-validation TMPDIR=/private/tmp python3 -B gallery_closure_stack.py` passou em 40,544 s, código 0. O teste complementar `python3 -B event_gallery_stack.py`, no mesmo contexto, passou em 25,770 s, código 0. A execução ocorreu de 23:21:38 a 23:22:45 UTC de 28/11/2026, usando Python 3.13.15 e Docker Engine 29.5.2.
- `python3 -B -m unittest discover -s tests -v` no checkout de infraestrutura passou em 31 testes, incluindo três sobre a entrega privada. O Docker confirmou a remoção dos contêineres, redes e volumes dos dois projetos de segurança, incluindo o contêiner da fixture de mídia. Os controles passaram no escopo exercitado, sem correção no candidato integrado.
- As permissões efetivas de IAM, OAC, S3 e SSE-KMS, a leitura anônima direta no S3 publicado, a sessão da F02 e o key ring protegido no ambiente real dependem do candidato publicado. A entrega real de variantes, os headers e logs efetivos do CloudFront e a coleta dos medidores também aguardam verificação em homologação com a F10 ativa, a distribuição provisionada e uma identidade autorizada. [Entrega da F10](../../F10-processamento-de-midias/delivery/f10-story-005.md)
