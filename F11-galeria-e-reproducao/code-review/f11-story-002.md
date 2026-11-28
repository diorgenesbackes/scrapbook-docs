# Revisão técnica da F11-STORY-002

A revisão independente conferiu a autorização antes da leitura e depois da assinatura, o vínculo da variante com o perfil ativo, o caminho reservado ao arquivo e o envio da versão exata à origem privada. O escopo incluiu o orçamento de dois segundos, cancelamento, fallback do assinador, isolamento da distribuição e privacidade dos logs. [Cartão](https://trello.com/c/PbMBlIZQ) · [Especificação](../spec.md)

| Achado corrigido | Verificação |
| --- | --- |
| Uma foto podia aparecer disponível quando o par de objetos da tentativa ativa não estava íntegro. | A projeção deriva estado e referências do mesmo par de JPEGs verificados. A ausência de configuração do assinador preserva os metadados e deixa as miniaturas nulas. |
| O relógio do dispositivo podia fazer uma autorização recém-emitida parecer vencida. | A UI usa o horário de abertura retornado pelo servidor, avançado pelo relógio monotônico. Os testes unitários reproduziram a falha antes da correção, e o navegador passou com o dispositivo seis horas adiantado. |
| O carregamento das miniaturas podia deslocar a foto que recebia o foco na volta à galeria. | O quadro e a alternativa de miniatura ocupam a mesma altura. A revisão confirmou a posição com dez cartões e o teste integrado retornou à segunda foto com o botão em foco e dentro da área visível. |

O build do serviço e os 890 testes xUnit passaram. Lint, build e 209 testes Vitest passaram. A verificação local da infraestrutura executou 31 testes. A pré-validação com PostgreSQL e Chromium confirmou a suíte de fotos e a regressão da primeira story. CloudFront, S3 e KMS reais aguardam o ensaio no ambiente provisionado. [Infraestrutura](../dev-infra/f11-story-002.md)
