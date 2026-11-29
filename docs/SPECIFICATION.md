# Especificação — THREE TEN

## 1. Identificação

- Projeto: THREE TEN — Linda Raschke
- Plataforma-alvo: Profit One
- Linguagem: NTSL
- Versão inicial: V1.0
- Situação: protótipo não compilado

## 2. Fórmulas

A série de entrada é o fechamento dos candles.

\[
O_t = SMA_3(Close)_t - SMA_{10}(Close)_t
\]

\[
Signal_t = SMA_{16}(O)_t
\]

As três médias são simples/aritméticas. A média de 16 períodos é calculada sobre a série do oscilador principal.

## 3. Componentes

- Linha principal: diferença entre SMA(3) e SMA(10).
- Linha de sinal: SMA(16) da linha principal.
- Linha zero: referência visual de equilíbrio.

## 4. Exclusões do núcleo

Não fazem parte da V1.0:

- médias exponenciais;
- RSI, MACD convencional ou filtros externos;
- filtros de volume ou volatilidade;
- regras de entrada, saída ou gestão de posição;
- envio automático de ordens.

O histograma pode ser considerado futuramente como opção visual, mas não altera as duas séries matemáticas centrais e não deve ser introduzido silenciosamente na V1.0.

## 5. Contextualização dos períodos

Em gráfico de 60K negócios, cada período corresponde a um candle de 60K negócios. Os períodos não equivalem a minutos fixos.

## 6. Inicialização

Uma SMA(10) requer 10 fechamentos para formar sua primeira janela completa. A linha de sinal requer 16 valores válidos do oscilador. Em condições normais, a primeira janela completa da linha de sinal exige 25 candles de entrada. O comportamento de inicialização efetivo deve ser confirmado na plataforma.

## 7. Critério de fidelidade

A implementação só será considerada matematicamente fiel quando os valores das duas séries forem confrontados com cálculo independente, usando os mesmos fechamentos, janelas e convenção de inicialização.
