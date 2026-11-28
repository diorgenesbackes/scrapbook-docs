# Desempenho das fotos privadas em dev

Medição independente de 28/11/2026. Candidato de serviço `4bc915c`, UI `1638dba`, infraestrutura `84e1424`, testes `97e47b2`, docs `fe50c5f` e Liquibase `ac0e851`. A fixture produziu dez pares de JPEG de 32 × 32 px no perfil ativo da F10. A carga rodou em stack descartável, em loopback, sem concorrência com outras suítes. Docker 29.5.2 em ARM64, com quatro CPUs virtuais e cerca de 5,8 GiB de memória. [Entrega](../delivery/f11-story-002.md) · [Estratégia](../spec.md#7-estratégia-de-testes)

`DOCKER_CONTEXT=colima-scrapbook-f10-validation TMPDIR=/private/tmp python3 -B gallery_photo_stack.py --load-output <arquivo-novo>` executou k6 2.3.0 por 12 s com 12 usuários virtuais. O wrapper local acrescentou p50, p99 e contagens ao resumo. A medição separa as operações da API e exclui o download das variantes.

| Operação | Requisições | p50 | p95 | p99 | Máxima |
| --- | ---: | ---: | ---: | ---: | ---: |
| Página com dez miniaturas assinadas | 428 | 26,28 ms | 42,23 ms | 90,75 ms | 93,68 ms |
| Concessão da imagem principal | 430 | 7,29 ms | 13,88 ms | 67,37 ms | 73,78 ms |

Foram 858 respostas HTTP 200 e 858 verificações aprovadas, sem falhas ou timeouts. As duas operações ficaram dentro do p95 de 500 ms. O runner removeu seus contêineres, volumes e rede. A latência de CloudFront e a transferência em AWS seguem para homologação.
