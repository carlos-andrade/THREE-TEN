# Especificação — THREE TEN

## 1. Identificação

- Projeto: THREE TEN — Linda Raschke
- Plataforma-alvo: Profit One
- Linguagem: NTSL
- V1.0: protótipo contínuo, preservado
- V1.1: protótipo com reinício por data do pregão
- Situação da V1.1: não compilada / não homologada

## 2. Fórmulas centrais

O(t) = SMA3(Close) - SMA10(Close)

Signal(t) = SMA16(O)

As médias são simples/aritméticas. A média de 16 períodos é calculada sobre a série do oscilador principal.

## 3. Regra de reinício por pregão — V1.1

A V1.1 considera a mudança de Date do candle como fronteira para reiniciar o aquecimento. Nenhum candle com data diferente da data atual pode compor as janelas exibidas.

- A linha principal só é válida quando existem pelo menos 10 candles da mesma data.
- A linha de sinal só é válida quando existem 16 valores válidos do oscilador, cada um calculado com 10 candles da mesma data.
- Consequentemente, a primeira linha principal aparece na 10ª barra e a primeira linha de sinal na 25ª barra do pregão.
- Antes disso, o plot correspondente é removido com NoPlot.

A implementação usa as verificações Date = Date[9] e Date = Date[24]. O manual NTSL 4.4 documenta Date() como a data do candle analisado, acesso histórico por indexação e a função NoPlot.

## 4. Componentes

- Linha principal: SMA(3) menos SMA(10) do fechamento.
- Linha de sinal: SMA(16) da linha principal.
- Linha zero: referência visual de equilíbrio.

## 5. Exclusões do núcleo

Não fazem parte do núcleo: médias exponenciais; RSI ou MACD convencional; filtros externos; filtros de volume ou volatilidade; regras de entrada, saída ou gestão de posição; envio automático de ordens.

## 6. Contextualização dos períodos

Em gráfico de 60K negócios, cada período corresponde a um candle de 60K negócios. Os períodos não equivalem a minutos fixos.

## 7. Limite da regra de sessão

A regra de V1.1 utiliza a data que o Profit atribui ao candle. Antes da homologação, deve-se verificar se essa data corresponde ao pregão pretendido no ativo e no template de sessão utilizado. Se o gráfico incluir sessão estendida ou overnight com data de negociação distinta da data civil, a chave de reinício poderá exigir tratamento específico.

## 8. Critério de fidelidade

A implementação só será considerada matematicamente fiel quando os valores das duas séries forem confrontados com cálculo independente, usando os mesmos fechamentos, janelas e convenção de inicialização.
