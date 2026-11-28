# Rotação e verificação da entrega privada

## Preparar o ambiente

1. Confirme a revisão publicada da API e da UI, a geração do Liquibase, a F10 ativa e uma identidade vinculada de homologação. Use um evento de teste com foto, áudio e vídeo processados no perfil ativo.
2. Associe à API e à UI a origem HTTPS da distribuição privada. Confira trusted key group, OAC, bloqueio público no S3, cache desabilitado e escopo de leitura de versões e de descriptografia nas políticas S3 e KMS. Os prefixos são os derivados finais da F10. [Configuração da entrega](f11-story-002.md) · [OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
3. Use `DataProtection__KeyPath` para montar o mesmo key ring persistente e protegido nas réplicas da API de um ambiente. Se configurado, `DataProtection__ApplicationName` deve ser estável e idêntico nas réplicas, distinto do nome dos outros ambientes. Use armazenamento separado e restrito à identidade da tarefa. Adicionar ou alterar o nome em um ambiente existente invalida os cursores já emitidos da galeria e da lista de eventos, mesmo com o mesmo key ring. Coordene a mudança simultânea nas réplicas e reinicie essas paginações. [Data Protection](https://learn.microsoft.com/en-us/aspnet/core/security/data-protection/configuration/overview?view=aspnetcore-10.0)

## Rotacionar o assinador

1. Crie um novo par para o ambiente e guarde a chave privada no segredo gerenciado. Adicione a nova chave pública ao grupo e confirme a propagação do grupo antes de mudar as réplicas.
2. Publique o novo ID de chave pública e a chave privada correspondente na mesma revisão da tarefa. Confirme que as novas emissões usam o novo ID e que as URLs antigas já emitidas continuam válidas até a expiração original.
3. Retire as réplicas que ainda emitem com a chave antiga e registre o último instante em UTC em que puderam emitir. Aguarde pelo menos 120 s a partir desse instante e confirme a recusa de um novo GET ou Range com URL antiga vencida. Remova então a chave pública antiga do grupo e retire a versão antiga do segredo conforme o procedimento de credenciais. Preserve os artefatos e suas versões.
4. Em recuperação dentro da janela de sobreposição, mantenha ambas as chaves públicas e restaure a revisão anterior somente se a chave antiga permanecer válida para uso e não houver suspeita de comprometimento. Recomece a contagem a partir da última emissão de cada chave aposentada. [Rotação de pares no CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-trusted-signers.html#rotating-key-pairs)

## Parar a entrega

Para pausar novas concessões, retire as quatro configurações `GalleryMedia__` de todas as tarefas. Confirme que a galeria responde sem miniaturas e que a concessão responde com indisponibilidade. Para desativar a distribuição privada e as permissões dela, use `EnableGalleryDelivery=false` na stack de mídia. A desativação amplia o impacto sobre links em andamento. A ação normal de fechar um evento impede novas leituras e concessões pela API, e cada URL emitida conserva somente seu prazo original. O CloudFront verifica validade no início de cada pedido. [Validade de URL assinada](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-signed-urls.html#private-content-check-expiration)

## Registrar o aceite publicado

Registre hora de emissão, fechamento e expiração em UTC, SHA da API, UI, versão do processamento, permissão efetiva da origem e resultado dos pedidos. Observe separadamente uma transferência iniciada antes do vencimento e um Range iniciado depois. Teste duas abas, duas contas e duas réplicas, bem como sessão ausente, conta sem vínculo e original direto anônimo. Guarde só códigos, tempos e evidências sanitizadas, sem URLs assinadas, paths ou conteúdo de eventos. Meça página, detalhe e concessão separadamente da transferência. [Critérios da F11](../spec.md#7-estratégia-de-testes)
