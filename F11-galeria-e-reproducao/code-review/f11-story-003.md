# Revisão técnica da F11-STORY-003

A revisão independente conferiu o vínculo da variante ao arquivo, perfil ativo, tentativa concluída e versão, a autorização final e os headers da API e do player. As configurações geradas pelo Nginx e pelo Amplify mantiveram as origens de imagem e de upload e adicionaram a origem de entrega privada somente onde o player precisa. [Cartão](https://trello.com/c/okE8qcyB) · [Especificação](../spec.md)

| Achado corrigido | Verificação |
| --- | --- |
| O EF Core interpretava um quantificador da expressão de provedor como parâmetro SQL. | O SQL gerado confirmou a substituição. Separar a validação de tamanho restaurou a disponibilidade das variantes F10 no PostgreSQL. |
| O repositório excluía variantes com duração desconhecida. | O detalhe conserva `null` quando a referência foi verificada e não há duração registrada. A concessão segue autorizada. |
| O item anterior podia continuar carregando durante uma consulta lenta da página adjacente. | A ação de navegação cancela pedidos e remove as fontes do item anterior. A regressão segura a resposta da página e observa a limpeza antes de liberar a consulta. |
| Uma confirmação tardia podia deslocar a posição anterior, e uma resposta `409` podia deixar a UI sem opção de reconsulta. | A sessão de navegação conserva apenas os identificadores das páginas visitadas e revalida cada detalhe. `Consultar novamente` atualiza o detalhe com ação explícita. |

Passaram 916 testes xUnit e 226 testes Vitest. O build .NET e lint/build da interface ficaram sem erros ou avisos. O restore local da segunda execução usou pacotes em cache e auditoria offline desabilitada. A verificação de formatação .NET no sandbox do revisor falhou na abertura do socket. A integração local anterior ao PR validou os formatos reais do laboratório, Range, expiração, renovação e Chromium desktop e Android emulado.
