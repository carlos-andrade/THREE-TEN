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
- Usa TimeExchange() como hora do candle no fuso da bolsa e Date() para distinguir fronteiras de data.
- Conta retrospectivamente os candles desde a abertura identificada.
- Calcula SMA(3) e SMA(10) com somas limitadas aos candles da sessão.
- Sinal é SMA(16) dos valores válidos do oscilador.
- Primeira linha principal prevista no 10º candle; sinal no 25º.
- **04/12/2026: usuário confirmou compilação bem-sucedida no Profit One e verificação inicial satisfatória.**
- Estado: compilada; homologação matemática independente e evidências individualizadas por ativo ainda pendentes.

## Próxima etapa
Comparação numérica independente, validação do reinício em pregões subsequentes e documentação dos ensaios em WINFUT e WDOFUT. Preservar V1.0 e V1.1.
