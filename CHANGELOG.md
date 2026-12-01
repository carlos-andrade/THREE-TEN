# Histórico de versões

## V1.0 — Protótipo contínuo

- Linha principal: SMA(3) do fechamento menos SMA(10) do fechamento.
- Linha de sinal: SMA(16) da série do oscilador.
- Médias simples/aritméticas.
- Duas plotagens e linha zero.
- Plotagem observada pelo usuário no Profit One em 01/12/2026.
- Estado: baseline preservada; não homologada matematicamente.

## V1.1 — Protótipo com reinício por pregão

- Introduzida fronteira por mudança da data do candle (Date).
- Linha principal ocultada até haver 10 candles da mesma data.
- Linha de sinal ocultada até haver 25 candles da mesma data.
- Usa NoPlot(1) e NoPlot(2) durante o aquecimento.
- Não altera as fórmulas 3-10-16.
- Estado: fonte registrada; aguarda compilação e teste no Profit One.

## Próxima etapa

Compilar V1.1, verificar a fronteira de sessão e validar numericamente as janelas. Não sobrescrever a V1.0.
