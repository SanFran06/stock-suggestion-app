# stock-suggestion-app

Projeto pessoal para identificar ações dos Estados Unidos com movimento fora do horário regular da bolsa e explicar por que podem ser candidatas a day trade, swing trade ou ambos. A aplicação apresenta sugestões para análise e não executa ordens.

## Como vai funcionar

1. **Após o fecho**, gerar uma pré-sugestão para o próximo pregão com base no movimento do pós-mercado, no volume e nas notícias disponíveis.
2. **No pré-mercado do próximo pregão**, reavaliar com os dados mais recentes. A análise pode manter a candidata provisória, substituí-la ou concluir que nenhuma ação passa pelos filtros.
3. **Apresentar o resultado por horizonte.** Pode haver uma candidata para day trade, uma para swing trade, ou a mesma marcada para ambos. Cada horizonte pode ficar sem sugestão.

### Seleção das candidatas

- **Mercado inicial:** ações dos Estados Unidos. Empresas de qualquer capitalização são elegíveis. A capitalização aparece como contexto.
- **Movimento e liquidez:** considerar a variação de preço, o volume fora do padrão para a sessão e a preferência por spread baixo. O spread vem da diferença entre o melhor preço de compra (bid) e de venda (ask). Quando faltar um dos preços ou a cotação estiver desatualizada, indicar que o spread está indisponível.
- **Catalisador:** dar preferência a uma notícia relevante que possa explicar o movimento. Mostrar a fonte e o horário quando houver notícia. Uma ação com movimento forte e volume anormal pode qualificar-se se passar pelos restantes filtros. Nesse caso, apresentar «sem catalisador identificado».
- **Explicação:** mostrar ticker, sessão, horário dos dados, variação, volume, spread quando disponível, capitalização e por que a ação foi selecionada para cada horizonte.

## Arquitetura

- **Backend em Java com Spring Boot.** Um único serviço local concentra a coleta de cotações e notícias, a execução das análises e as regras de seleção. Expõe uma API REST para os clientes consultarem os resultados.
- **Interface em Kotlin com Compose Multiplatform.** Partilhar os ecrãs de pré-sugestão, sugestão consolidada e histórico entre Windows e Android. Cada plataforma pode adaptar o layout ao espaço disponível.
- **Windows primeiro.** Desenvolver e testar a aplicação desktop com o backend a correr no PC. Em seguida, testar o cliente num emulador Android ligado ao mesmo backend. O teste num telemóvel físico fica para depois.
- **Execução local e orçamento zero.** O backend consulta dados reais pela internet enquanto o computador está ligado. A primeira versão funciona sem hospedagem paga. A cobertura disponível e a hora das cotações devem ficar visíveis nos resultados.

### Duas APIs com funções distintas

1. O **backend consulta a API externa de dados** para obter cotações, volume e notícias de mercado.
2. O **desktop e o Android consultam a API interna do Spring Boot** para obter a pré-sugestão, a sugestão consolidada e o histórico. As duas interfaces recebem o resultado da mesma análise.

## Decisões em aberto

| Tema | O que falta definir |
| --- | --- |
| Fonte de dados | Validar uma opção gratuita com dados reais de pré e pós-mercado. A Alpaca é uma candidata. Confirmar cobertura, atraso, disponibilidade de bid/ask e volume, notícias por ticker e limites de uso antes da escolha. |
| Agenda | Definir as horas de execução, o fuso da bolsa e o tratamento de feriados e sessões abreviadas. |
| Seleção | Delimitar o universo de ações e definir limiares de variação, volume relativo, spread e idade da cotação. Definir os critérios que distinguem day trade de swing trade. |
| Histórico | Definir a persistência local. A proposta é guardar as pré-sugestões, os resultados finais e os dados que explicam cada seleção. PostgreSQL é uma opção a avaliar. |

[Quadro de planeamento no GitHub](https://github.com/users/SanFran06/projects/1/views/1)
