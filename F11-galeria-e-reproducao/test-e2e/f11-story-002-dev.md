# Testes ponta a ponta da F11-STORY-002

O ensaio independente em 28/11/2026 usou os merges de serviço `4bc915c`, UI `1638dba`, infra `84e1424`, testes `97e47b2`, docs `fe50c5f` e Liquibase `ac0e851`. A stack descartável reuniu PostgreSQL, as variantes JPEG produzidas pela F10, armazenamento S3 emulado e uma origem de loopback que verifica assinatura e prazo com OpenSSL. [Entrega](../delivery/f11-story-002.md)

A execução do runner de fotos com navegador e as verificações complementares passaram em 49,490 s. O Chromium desktop e o Android emulado abriram a galeria, mostraram miniaturas e a foto na proporção original, renovaram após o vencimento e voltaram ao filtro e ao foco. O relógio do dispositivo estava seis horas adiantado. A foto abaixo da primeira linha recuperou foco e posição visível. Fechar o evento removeu a galeria, o visualizador e as URLs sob controle da página.

O runner `python3 -B event_gallery_stack.py --browser` passou em 26,882 s. Confirmou abertura em Brasília, consistência do cursor entre réplicas, paginação, filtros e leitura de textos da F11-STORY-001, em Chromium desktop e Android emulado. Total de quatro cenários Playwright e dois runners integrados aprovados, sem recursos descartáveis remanescentes. A validação da distribuição CloudFront e de S3/KMS reais segue para homologação. [Aceite](../test-funcional/2026-11-28_19-10-00/2-execucao.md)
