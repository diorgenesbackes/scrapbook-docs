# Proteção da galeria ao reagendar a abertura

A API usa a política vigente para autorizar página, detalhe e concessão. O laboratório abre duas réplicas no mesmo banco, compartilha o key ring e troca a instância que recebe a continuação. O cursor segue vinculado ao evento e à conta. Uma réplica com outro nome de aplicação recusa a continuação mesmo com acesso ao mesmo key ring de teste. [Configuração do ambiente](../dev-infra/f11-story-004.md)

O medidor `ScrapBook.Gallery` publica `scrapbook.gallery.requests` e `scrapbook.gallery.duration`, em segundos, com uma divisão em 0,5 s. Os instrumentos usam somente `operation` (página, detalhe, concessão) e `outcome` (sucesso, emissão, recusa, rejeição, falha, timeout, cancelamento do cliente). O prazo interno da galeria e outras falhas da dependência conservam o contrato HTTP 503. A coleta e a consulta em homologação dependem de um coletor inscrito nesse medidor.

O laboratório troca o assinador durante a emissão e observa cada prazo independente. A política da F03 impede novas concessões e o simulador da borda conserva a janela anterior. [Procedimento de rotação](../dev-infra/f11-story-004.md)
