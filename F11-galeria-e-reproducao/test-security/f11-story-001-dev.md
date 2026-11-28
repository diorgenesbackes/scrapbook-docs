# Segurança defensiva da F11-STORY-001

Verificação independente de 28/11/2026 sobre serviço `964ee0c`, UI `a385f92`, testes `3ff203c` e docs `a2b9907`, com infraestrutura `0ec49e6` e Liquibase `ac0e851`. O ensaio dirigido iniciou uma stack descartável em loopback e terminou em 24,838 s, exit 0. [Escopo e dependências](../delivery/f11-story-001.md)

| Perspectiva | Evidência |
| --- | --- |
| White box | O guard exige identidade. Application confere vínculo e abertura antes da consulta e antes da resposta. O SQL limita o escopo ao evento e o cursor protege conta, evento, filtro e fronteira. A projeção mantém originais e referências de armazenamento fora das respostas. |
| Grey box | Ambos os responsáveis receberam 200 quando o evento abriu. Conta sem vínculo e recurso inexistente usaram a mesma resposta 404. Evento fechado recusou página, detalhe e cursor anteriormente emitido. Remover o vínculo da conta sintética interrompeu seu acesso. O cursor foi aceito pela segunda réplica para a conta original e rejeitado para outro contexto. |
| Black box guiado | Leitura sem sessão retornou 401 para página e detalhe. O HTML servido antes da autenticação não trouxe dados da fixture. Cabeçalhos da interface, no-store e campos permitidos de respostas e erros foram examinados. |

Os logs amostrados omitiram conteúdo, legenda, referência de armazenamento, cursor e credencial de laboratório. O controle de autorização em trânsito e a invalidação do navegador também têm cobertura independente no [E2E](../test-e2e/f11-story-001-dev.md) e nos [unitários](../code-review/f11-story-001.md).

A execução válida usou o contexto isolado do Colima. O primeiro comando tentou o Docker Desktop, falhou antes de iniciar o PostgreSQL e ficou registrado separadamente. Após o ensaio, a consulta por identificação da stack confirmou a remoção de contêineres, volumes, redes e diretório temporário.

Nenhum achado impeditivo no recorte local. A identidade Cognito e a configuração de chaves de homologação aguardam teste no ambiente publicado. A entrega de arquivos privados é escopo das stories seguintes. [Cartão](https://trello.com/c/pg91oOJY)
