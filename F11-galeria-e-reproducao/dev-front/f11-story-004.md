# Revalidação da galeria no navegador

A alteração de abertura publicada por outra aba, o retorno de foco e a volta de uma aba visível pedem o estado atual da F03. O `pageshow` de uma página preservada pelo navegador volta a consultar o estado antes de mostrar a galeria. Eventos simultâneos de foco e visibilidade compartilham a verificação vigente. Quando chega uma alteração de outra aba, a página substitui uma verificação anterior por uma consulta nova.

Durante a conferência, a reprodução para e as fontes de mídia são removidas. Uma negativa invalida também buscas, cursores, seleção e concessões em trânsito. Se o evento estiver fechado, a contagem regressiva volta a aparecer. Uma resposta atrasada não reabre a galeria. Quando o canal entre abas não está disponível, a consulta periódica enquanto a página está visível dá continuidade à verificação.

As respostas de sessão ausente e conta sem acesso descartam o conteúdo anterior. Detectar uma troca de identidade entre duas contas ainda autorizadas na mesma página depende do sinal de sessão previsto na F02. [Especificação](../spec.md)
