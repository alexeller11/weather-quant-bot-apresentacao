# Weather Quant Bot

**Como uma previsão de temperatura se compara ao preço de um mercado de previsão?** O Weather Quant Bot acompanha essa diferença com dados meteorológicos e cotações públicas da Polymarket. Ele registra decisões em uma carteira simulada para que seja possível conferir o que aconteceu depois.

## Um exemplo

Imagine um mercado que pergunta se a temperatura máxima em uma cidade chegará a 30 °C ou mais. O bot confere a data local e a estação indicada nas regras, estima a probabilidade do evento e consulta as ofertas disponíveis para os dois resultados.

Se o preço mudar, faltar liquidez ou o limite de exposição já tiver sido atingido, o bot pode deixar a oportunidade passar. Quando simula uma entrada, registra o preço médio e a quantidade que as ofertas disponíveis permitiriam comprar.

Depois do encerramento, o bot aguarda a confirmação oficial da Polymarket. Uma leitura de termômetro, sozinha, não determina o resultado da simulação.

## Como interpretar o painel

| Estado | O que significa |
| --- | --- |
| Sem entrada | O bot pode estar ativo e ter recusado todas as oportunidades do ciclo. |
| Aberta | A posição simulada ainda aguarda a resolução do contrato. |
| Encerrada e verificada | O resultado foi conferido com a resolução publicada para aquele mercado. |

## Limites

O projeto é experimental. A simulação não envia ordens, não movimenta dinheiro e não garante o preço de uma execução real. Resultados antigos sem confirmação oficial devem ser analisados separadamente. Não há garantia de lucro nem de operação ininterrupta.

Este repositório contém apenas a apresentação do projeto. O código, as credenciais e os registros de operações são privados.
