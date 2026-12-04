# Histórico de versões

## V1.0 — Protótipo contínuo
- Linha principal: SMA(3) menos SMA(10).
- Sinal: SMA(16) da série do oscilador.
- Plotagem observada pelo usuário no Profit One em 01/12/2026.
- Estado: baseline preservada; não homologada matematicamente.

## V1.1 — Protótipo com reinício por data
- Introduzida fronteira por mudança da data do candle.
- Ocultação da linha principal até 10 candles e do sinal até 25.
- Limitação: Media() continuava a calcular sobre a série contínua e podia incorporar candles anteriores.
- Estado: preservada como histórico; não homologada.

## V1.2 — Reinício às 09:00
- Mercado de referência: WINFUT / WDOFUT.
- Parâmetro: HoraAbertura(900).
- Usa TimeExchange() e Date() para identificar a abertura da sessão.
- Calcula SMA(3) e SMA(10) com somas limitadas aos candles da sessão.
- Sinal é SMA(16) dos valores válidos do oscilador.
- **04/12/2026: usuário confirmou compilação bem-sucedida e verificação inicial satisfatória.**
- Estado: compilada; homologação matemática independente pendente.

## V1.3 — Histograma derivado
- Preserva as fórmulas originais e a lógica de sessão da V1.2.
- Adiciona H(t) = O(t) - Signal(t).
- Plot 3 configurado como histograma por SetPlotType(3, 1).
- Histograma verde quando positivo ou zero; vermelho quando negativo.
- Exibição a partir do 25º candle da sessão, quando a linha de sinal é válida.
- **Estado: protótipo criado; compilação e teste visual no Profit One pendentes.**

## Próxima etapa
Compilar e testar V1.3 no Profit One. Confirmar o tipo histograma, as cores, a linha zero, o aquecimento no 25º candle e a preservação das linhas originais. Preservar V1.0, V1.1 e V1.2.
