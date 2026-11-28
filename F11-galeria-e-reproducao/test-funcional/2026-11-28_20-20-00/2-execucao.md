# Aceite local da F11-STORY-004

O candidato integrado em `dev` passou nos cenários executados da galeria em laboratório. O aceite publicado segue pendente. Os seis SHAs e os comandos constam dos relatos de E2E e segurança. [Plano](1-plano.md) · [E2E](../../test-e2e/f11-story-004-dev.md) · [Segurança](../../test-security/f11-story-004-dev.md)

A validação independente de aceite executou `gallery_playback_stack.py` sobre os mesmos SHAs. O cenário HTTP passou em 38,315 s. A validação mediu o GET integral das variantes, conferiu versão, Range, expiração e autorização e confirmou a remoção dos recursos descartáveis. [Carga e transferência](../../test-performance/f11-story-004-dev.md)

| Critério | Resultado observado | Status |
| --- | --- | --- |
| CA1 · FR-018 | O responsável reagendou no formulário da F03. A outra aba removeu as fontes de mídia antes de receber o status, voltou à contagem e recebeu 403 em página, detalhe e nova concessão. Testes com foco, eventos de página restaurada, mensagens tardias, 401 e retirada de vínculo completaram a cobertura local. A troca de identidade na mesma página entre duas contas autorizadas requer o sinal real de sessão da F02. | Aprovado no escopo local, com verificação de sessão real pendente |
| CA2 · FR-018 e FR-020 | A API cessou a emissão após o fechamento. No simulador da borda, o GET iniciado dentro dos 120 s completou com hash íntegro, mesmo após um Range novo devolver 403 com a mesma URL vencida. | Aprovado na borda de loopback |
| CA3 · FR-019 e FR-020 | A segunda réplica continuou a paginação de 10 para 2 itens. A troca de conta ou de nome de aplicação recusou o cursor. Dois assinadores coexistiram somente até a expiração de cada URL. A telemetria usou dimensões controladas e a amostra de logs ficou sem conteúdo, referências privadas ou assinaturas. | Aprovado no laboratório |
| CA4 · FR-018 a FR-020 | O laboratório preparou variantes de foto, áudio e vídeo, negou leitura sem sessão e isolou eventos. A API teve p95 de 18,31 ms para página, 20,27 ms para detalhe e 23,37 ms para concessão. A comprovação em homologação requer distribuição privada, F10 ativa, identidade autorizada e permissões efetivas de S3 e KMS. | Aprovado para o perfil de carga local. Aceite publicado pendente |

O Trello reserva T07 e T11 para a entrega real e T13 para a validação defensiva com permissões efetivas. Os ensaios locais que cobrem parte dessas tarefas constam dos relatórios. [Carga e transferência](../../test-performance/f11-story-004-dev.md) · [Procedimento de homologação](../../dev-infra/f11-story-004.md)
