# Reprodução e sequência de lembranças

O visualizador abre o detalhe autorizado e apresenta `Reproduzir` antes de carregar áudio ou vídeo. Os controles próprios permitem pausar, mudar posição e ajustar volume quando o navegador oferece esse recurso. Ao terminar, a seleção permanece no item. A interface oferece nova consulta ou nova concessão conforme o estado. Quando a transferência falha, `Tentar novamente` revalida o acesso e recupera a posição que o navegador consegue carregar.

`Anterior` e `Próximo` respeitam o filtro e a fronteira da página. A troca cancela a consulta e a mídia anteriores. Ao voltar, a galeria recupera filtro, posição e foco da origem. O player usa apenas a origem já configurada da entrega privada, incluída em `media-src` tanto no Nginx quanto no Amplify. [Visualizador S30](../../design-system/screens/S30.md) · [Elementos de mídia HTML](https://html.spec.whatwg.org/dev/media.html)
