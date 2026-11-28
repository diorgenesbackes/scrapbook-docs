# Segurança defensiva da F11-STORY-002 em dev

Escopo de fotos privadas da história F11-STORY-002, com foco nos critérios CA2, CA3 e CA4. Foram usados PostgreSQL com as migrations versionadas, identidade local de desenvolvimento, S3/SNS/SQS simulados e entrega de mídia em loopback. As contas, eventos e imagens da fixture são sintéticos. A observação HTTP externa ao serviço foi guiada pela especificação e pela leitura prévia do código. [Especificação](../spec.md) · [Entrega privada](../dev-infra/f11-story-002.md)

Os controles de segurança passaram no alcance local avaliado. A execução exclusiva reproduziu as condições de acesso e expiração após uma primeira execução interrompida na preparação da mídia. Houve zero ciclos de correção da aplicação.

## Candidato avaliado

| Repositório | SHA |
| --- | --- |
| Serviço | `4bc915ca063d23017bf6e3b07d953e2bb16c7519` |
| UI | `1638dbaa8f329f78c261fce51818f66ff9b07878` |
| Infraestrutura | `84e1424ffe7db3d3d4e8b3faaab883b77c89af16` |
| Testes | `97e47b2a87f1ce438d530ec636c45f4553553669` |
| Documentação | `fe50c5feaf03d842c2343df845e384689d29e650` |
| Liquibase | `ac0e8517af47cdf4a61b81c715b0e8544040ecde` |

## Controles inspecionados

| Controle | Evidência | Resultado |
| --- | --- | --- |
| Identidade, origem, vínculo e abertura | O guard do controller exige identidade antes de ler recursos privados. O POST de concessão valida a origem exata antes de processar o JSON de até 1 KiB. A Application Service valida vínculo e abertura, reconsulta a autorização após preparar a resposta e descarta concessões de uma versão de acesso alterada. | Aprovado por inspeção. |
| Isolamento e pronto para exibir | A projeção parametrizada exige que o arquivo pertença ao evento autorizado. O par JPEG fica restrito ao perfil ativo, variantes prontas, tentativa concluída, caminhos canônicos do próprio arquivo e versões persistidas. O assinador confere bucket e padrão da chave e vincula o `versionId` à assinatura RSA/SHA-256. | Aprovado por inspeção. |
| Distribuição e dados em trânsito | O template deixa a distribuição desligada por padrão. A ativação exige key group. O CloudFront aceita HTTPS, usa OAC SigV4, encaminha apenas `versionId` e usa cache de borda desabilitado. O bucket versionado mantém bloqueio de acesso público. O OAC recebe `s3:GetObjectVersion` restrito à distribuição e a prefixos finais. `kms:Decrypt` usa a chave de mídia e o contexto dos mesmos prefixos. | Aprovado na configuração e na suíte da infraestrutura. A efetividade das políticas fica para homologação. |
| CSP, origens e exposição por logs | A UI restringe a origem configurada à diretiva `img-src`, verifica a origem antes de aplicar o endereço da mídia e usa `no-referrer`. O manifesto gerado localmente para o Amplify aceita uma origem HTTPS e a deixa fora das demais diretivas. A API usa `no-store` em conteúdo privado e Problem Details, o Nginx registra rota normalizada sem consulta e o template não habilita logs de acesso da distribuição. | Aprovado na inspeção e na geração local do manifesto. |
| Chave privada e contingência | Ausência de configuração desativa o assinador. A configuração completa é lida apenas no servidor. O procedimento de ativação orienta a injeção da chave pelo `secrets` da tarefa ECS a partir do Secrets Manager. O build da UI recebe somente a origem. | Aprovado no alcance estático. A origem gerenciada do segredo, o IAM da tarefa e a rotação precisam de confirmação em homologação. |

## Verificação integrada

| Perspectiva | Controle verificado | Resultado |
| --- | --- | --- |
| Grey box | Comparação entre os dois responsáveis vinculados, conta sem vínculo, sessão ausente, evento distinto e origem rejeitada. | Os responsáveis receberam a mídia do evento ao qual tinham vínculo. O POST retornou `401` sem sessão, `404` sem vínculo ou com foto de outro evento e `403` para origem não permitida. JSON fora do contrato foi recusado com `400`, `413` ou `415`, conforme o caso. |
| Grey box | JPEG pronto, versão persistida e desativação do assinador. | Miniatura e visualizador receberam somente a chave e a versão autorizadas. Uma gravação posterior na mesma chave preservou a entrega dos bytes da versão assinada. A foto fora do perfil ativo retornou `409`. Sem o assinador, a lista manteve miniaturas nulas e o POST retornou `503`. |
| Grey box | Revogação, fechamento e renovação. | A remoção do segundo vínculo passou a retornar `404` para lista, detalhe e concessão. O fechamento por operação da F03 passou a retornar `403` nas mesmas chamadas para o responsável. As respostas limitaram-se aos campos de Problem Details. As concessões emitidas antes da mudança preservaram seu prazo original de 120 s. |
| HTTP externo guiado | CDN simulada e verificação de assinatura com OpenSSL. | O `GET` autorizado devolveu os bytes e o SHA-256 esperados. `HEAD` retornou `200` sem corpo e Range retornou `206`. O acesso sem assinatura e um novo Range no instante do vencimento devolveram `403`. A leitura direta anônima do original e do derivado no emulador foi recusada. |
| HTTP externo guiado | CSP, cache, referenciador e logs. | O documento servido limitou a origem de fotos a `img-src`, com `no-referrer` e `nosniff`. As respostas privadas conferidas da API e da mídia retornaram `no-store`. Os logs amostrados de API e UI não continham assinatura, chave privada, chave ou versão de objeto e legenda da fixture. |

## Execução e limites

- `python3 -B -m unittest discover -s tests -v` executou 31 testes de infraestrutura com código 0 no checkout integrado, incluindo três verificações do template de galeria.
- A verificação local de `package_amplify.py` usou domínios sintéticos. Confirmou a origem apenas em `img-src`, `Referrer-Policy: no-referrer`, o padrão sem origem configurada e a rejeição de origem HTTP de laboratório ou origem com caminho no manifesto publicado.
- O primeiro processo foi interrompido antes de preparar o laboratório porque o sandbox recusou a abertura de portas loopback. A nova execução recebeu autorização para usar o contexto Colima local. Esse erro de preparação não consumiu um ciclo de correção.
- A primeira execução autorizada, com uma stack distinta de E2E em paralelo, encerrou com código 1 em 82,860 s. A própria fixture excedeu 55 s esperando o par de variantes F10, antes de alcançar as verificações HTTP. Não houve causa específica confirmada. A limpeza da stack foi verificada.
- O reteste exclusivo usou o mesmo candidato. O relógio UTC de teste e a fila de preparação vazia foram conferidos, as duas fotos ficaram disponíveis na primeira tentativa e o teste encerrou com código 0 em 35,905 s. `check_private_photo_controls.py` executou o cenário de `gallery_photo_stack.py` com as verificações adicionais de CSP, perda de vínculo, fechamento e expiração após concessão, em `DOCKER_CONTEXT=colima-scrapbook-f10-validation TMPDIR=/private/tmp python3 -B`. O teste removeu os contêineres, a rede, os volumes e os arquivos temporários próprios.
- A validação autenticada da aplicação publicada depende das sessões da F02. O candidato registra somente o mecanismo de identidade de desenvolvimento, que inicia desabilitado. CloudFront, IAM, SSE-KMS, S3, rotação de chaves, entrega HTTPS e transferências já iniciadas no momento do vencimento dependem de execução em homologação. A política HTTPS foi conferida no template. O laboratório exercitou HTTP isolado e requisições Range novas.
