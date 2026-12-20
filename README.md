# Weather Quant Bot

**[Abrir o projeto completo](https://github.com/alexeller11/weather-quant-bot-simulador)** · [Experimentar o painel com dados fictícios e a prévia do Telegram](https://alexeller11.github.io/weather-quant-bot-simulador/) · [Baixar o ZIP](https://github.com/alexeller11/weather-quant-bot-simulador/archive/refs/heads/main.zip)

**Será que uma previsão do tempo ajuda a identificar preços vantajosos em mercados de temperatura?**

O Weather Quant Bot compara previsões meteorológicas com as cotações públicas da Polymarket. Quando encontra uma oportunidade, simula a compra pelas ofertas disponíveis e acompanha o contrato até a publicação do resultado oficial.

> **Experimento em andamento · Somente simulação**  
> A primeira avaliação vai reunir 110 operações encerradas e verificadas da mesma versão. Todas as quantias são fictícias. O bot não envia ordens nem movimenta dinheiro.

[Como funciona](docs/como-funciona.md) · [Como avaliar as 110 operações](docs/avaliacao.md)

## Uma pergunta, duas decisões

Imagine que um contrato pergunte se a máxima de amanhã em uma estação específica atingirá **30 °C ou mais**.

1. **Qual é a chance de isso acontecer?** O bot confere a estação, a data local e a regra de arredondamento. Em seguida, compara a estimativa meteorológica com o preço do mercado.
2. **Quanto custaria participar?** O bot verifica as ofertas, a quantidade disponível e as taxas. Mesmo se a previsão parecer boa, o preço pode consumir toda a vantagem estimada.

O bot pode passar um ciclo inteiro sem registrar uma compra. Se houver entrada simulada, o resultado só entra na análise após a confirmação oficial do contrato.

## O que queremos descobrir

| Pergunta | Medida |
| --- | --- |
| A simulação terminou com ganho ou perda? | Resultado líquido das 110 operações após custos. |
| Quanto o resultado representa em relação ao valor usado? | Retorno sobre o volume simulado. |
| As probabilidades foram mais precisas que o preço de mercado? | Erro de Brier nas mesmas resoluções. |
| Os resultados se repetiram em diferentes condições? | Comparação entre cidades, datas e tipos de contrato. |

Uma estratégia pode acertar a maioria das previsões e ainda perder dinheiro. O [exemplo com dez operações](docs/avaliacao.md#dez-operações-fictícias) mostra como isso acontece.

## Escopo da apresentação

Este repositório contém a apresentação e os critérios de avaliação. O projeto completo tem uma edição pública independente com código, testes, integração opcional do Telegram e painel demonstrativo. Credenciais, configurações pessoais e registros individuais de operações permanecem privados. Os exemplos são ilustrativos. O estudo não oferece garantia de retorno ou recomendação de investimento.
