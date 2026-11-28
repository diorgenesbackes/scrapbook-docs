# Revisão técnica da F11-STORY-004

A revisão independente verificou o descarte de dados após cancelamento, a suspensão do player e a autorização da galeria no servidor. Conferiu também a continuidade entre réplicas, o isolamento de cursores, a duração das concessões e os campos de observabilidade. [Cartão](https://trello.com/c/3v8BqHGT)

| Achado corrigido | Verificação |
| --- | --- |
| A medição agrupava o limite de tempo da galeria com as demais falhas HTTP 503. | A marca interna do tratamento da exceção distingue `timeout`, conserva `failure` para falhas comuns e prioriza `client_aborted`. A cobertura passa pelo middleware e pelo tratamento HTTP. |
| O ensaio de bloqueio usava o cursor de uma conta na segunda conta. | Cada conta usa seu próprio cursor para comprovar a negativa HTTP 403 pelo fechamento. A troca de conta com o cursor alheio segue testada separadamente com HTTP 400. |

A re-revisão encerrou sem achados técnicos restantes. O frontend aprovou 230 testes e executou lint e build sem avisos. A emissão das métricas foi conferida no processo da API. A coleta operacional requer configuração e evidência do ambiente. [Preparação da homologação](../dev-infra/f11-story-004.md)
